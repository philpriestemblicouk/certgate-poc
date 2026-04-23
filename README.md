# CertGate POC — local dev setup

## What this is

A local-only Docker Compose stack with step-ca (your CA) and FreeRADIUS (your RADIUS server) — the two halves of the 802.1x auth system. Everything runs on your laptop. No cloud, no AWS, no external dependencies.

## Prerequisites

- Docker Desktop (macOS / Windows) or Docker Engine (Linux)
- A Ubiquiti UniFi AP on your home network (for testing against a real device)
- Your laptop on the same network as the AP
- Basic comfort with the terminal

## Week 1 goal

By end of week 1, this stack should authenticate your laptop onto a test Wi-Fi network using a certificate issued by step-ca, validated by FreeRADIUS.

## Day 1 — bring up step-ca

### 1. Initialise step-ca

step-ca needs an initial password file before it can start. Create one:

```bash
cd certgate-poc
echo "choose-a-strong-password-here" > step-ca/password.txt
chmod 600 step-ca/password.txt
```

### 2. First run

```bash
docker compose up step-ca
```

First run takes ~30 seconds — it generates a root CA, an intermediate CA, and sets up the provisioner. You'll see lines like:

```
Your CA is now initialized. Root fingerprint: abc123...
```

**Copy that fingerprint** — you'll need it later to bootstrap clients against the CA.

### 3. Verify it's up

In a second terminal:

```bash
curl -k https://localhost:9000/health
# Expect: {"status":"ok"}
```

You now have a running CA with an API. It can issue certs, revoke certs, and serve OCSP.

### 4. Install the `step` CLI on your host machine

This is the client you'll use to talk to step-ca from your laptop:

```bash
# macOS
brew install step

# Linux
wget https://dl.smallstep.com/cli/docs-cli-install/latest/step-cli_amd64.deb
sudo dpkg -i step-cli_amd64.deb
```

### 5. Bootstrap your local step CLI against your CA

```bash
step ca bootstrap --ca-url https://localhost:9000 \
  --fingerprint <fingerprint-from-step-3>
```

### 6. Issue your first test cert

```bash
step ca certificate "test@certgate.local" test.crt test.key \
  --provisioner admin
```

Enter the provisioner password. You should get `test.crt` and `test.key` files. Open `test.crt`:

```bash
step certificate inspect test.crt
```

You'll see the full cert details — issuer, validity, subject, etc. **If you see this, your CA works.** That's day 1 done.

## Day 2-5 — FreeRADIUS

The FreeRADIUS config in this repo is a starting point but will need customisation for EAP-TLS. That's what days 2-5 are for. The main files you'll edit live in `freeradius/config/`:

- `mods-enabled/eap` — EAP-TLS configuration
- `sites-enabled/default` — what authentication logic to run
- `clients.conf` — which RADIUS clients (your AP) are allowed to connect

I'll walk through each of these when you're past day 1.

## Commands cheat sheet

```bash
# Start everything
docker compose up

# Start in background
docker compose up -d

# Watch FreeRADIUS logs (most useful debug view)
docker compose logs -f freeradius

# Restart FreeRADIUS after config change
docker compose restart freeradius

# Stop everything
docker compose down

    # Full reset (wipes the CA — careful!)
docker compose down -v && rm -rf step-ca/* certs/*
```
Root fingerprint: eb5a233daa1534b623a59746eddfdd15a90e60c1ed34cc4cfad5205bfd405d31

## When something goes wrong

FreeRADIUS runs with `-X` (full debug mode) by default in this setup. Every EAP message is logged. If something fails:

1. Look at the FreeRADIUS log first
2. Find the line that says "Reject" or "error"
3. Read 20 lines before it — the cause is usually there

The single most common week 1 problem: client doesn't trust the RADIUS server cert. Symptom: EAP-TLS handshake starts but client disconnects before finishing. Fix: install the CA root on the client (laptop) and make sure the RADIUS server cert has `serverAuth` EKU.
