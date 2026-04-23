# CertGate POC — architecture

**Status:** Week 1 in progress
**Last updated:** April 2026
**Purpose:** Prove end-to-end that a cert issued by our own CA can authenticate a device onto Wi-Fi via our own RADIUS, and that we can revoke that cert and kick the device off the network within seconds.

---

## What this document is

This is the architecture reference for the CertGate proof-of-concept build — a local-only, hackable prototype that proves the core technical bet works before we invest in the full MVP.

This document is deliberately scoped to the POC only. It does not describe the eventual multi-tenant cloud architecture, the policy engine, the enrollment portal UX, MDM integration, or any of the V2+ features. Those are captured separately.

---

## The single goal

A 90-second demo video showing:

1. A user self-enrols their iPhone on a web page (logs in, taps install on the profile)
2. The iPhone joins a test Wi-Fi network using a certificate it just received
3. An admin clicks "revoke" in a dashboard
4. The iPhone loses Wi-Fi within 5 seconds and cannot reconnect

If we can produce that video, the hard technical risk on the entire business is de-risked. Everything else is product work on top.

---

## Scope boundaries

### In scope for the POC

- Local Docker Compose stack on the founder's laptop
- One self-signed CA (step-ca)
- One RADIUS server (FreeRADIUS 3) configured for EAP-TLS
- One access point (Ubiquiti UniFi) on the local network
- One test iPhone
- A minimal Next.js web app with:
  - Enrollment endpoint that issues a cert and returns a signed `.mobileconfig`
  - Admin page showing enrolled devices with a revoke button
- Single hardcoded "tenant" — no multi-tenancy logic
- Single hardcoded policy — everyone goes to the same SSID, no VLAN logic
- iOS / macOS only for device support

### Explicitly out of scope for the POC

- Multi-tenancy (row-level security, tenant routing)
- Windows, Android support
- MDM integration (Intune SCEP, Jamf, etc.)
- Identity provider integration (Azure AD, Okta) — bolted on in week 4 only
- Policy engine UI
- Custom CA templates
- HSM-backed key storage
- Cloud deployment (we stay local through week 3)
- Audit logging beyond what step-ca and FreeRADIUS write to their own logs
- Billing, user management, tenant lifecycle
- Automated tests beyond manual verification
- CI/CD
- High availability, redundancy, backup

---

## System overview

The POC consists of three locally running services plus external dependencies.

### Services (Docker Compose)

| Service | Image | Role | Port |
|---|---|---|---|
| `step-ca` | `smallstep/step-ca:latest` | Certificate authority — issues, signs, and revokes certs. Serves OCSP. | 9000/tcp |
| `freeradius` | `freeradius/freeradius-server:3.2.3` | RADIUS server handling EAP-TLS authentication | 1812/udp, 1813/udp |
| `enrollment-app` *(week 2+)* | Next.js (local) | Web-facing enrollment portal + admin UI | 3000/tcp |

### External dependencies

| Dependency | Role |
|---|---|
| Ubiquiti UniFi AP | Network access point that forwards 802.1x auth requests to FreeRADIUS |
| Test iPhone | Real device to verify end-to-end enrollment and auth |
| Founder's laptop | Runs the Docker stack, acts as test client, runs the enrollment web app |
| Apple Developer account | Provides signing cert so the generated `.mobileconfig` installs cleanly on iOS |

### What talks to what

```
iPhone ─(Wi-Fi)─> UniFi AP ─(RADIUS UDP)─> FreeRADIUS ─(OCSP HTTPS)─> step-ca
                                              │
                                              │ (cert validation)
                                              │
iPhone ─(HTTPS)─> enrollment-app ─(HTTPS API)─> step-ca
                        │
                        └─(Postgres / SQLite in-container)─> device records
```

---

## Key technology choices

Each choice below is a deliberate trade-off. Captured here so we remember why we picked what we picked.

### step-ca as the CA engine

**Why:** Battle-tested, open source, supports SCEP / EST / OCSP out of the box, single binary, runs cleanly in Docker. Saves 4-6 weeks of PKI code we'd get wrong on the first attempt.

**Trade-off:** Committing to step-ca's provisioner model early. If we ever want to swap to a custom CA engine later, migration is non-trivial.

**Alternative considered:** Building a CA ourselves using Go's `crypto/x509`. Rejected — too much undifferentiated heavy lifting for a POC.

### FreeRADIUS 3 as the RADIUS engine

**Why:** The reference implementation for EAP-TLS. Handles the complex state machine correctly. Runs in Docker. Well-documented.

**Trade-off:** FreeRADIUS config is notoriously obscure. Learning curve eats 2-3 days of week 1. `unlang` policy language is niche.

**Alternative considered:** radiusd (BSD licensed), custom Go RADIUS implementation. Rejected — FreeRADIUS is the industry standard and we'd have to re-implement every EAP-TLS edge case otherwise.

### Local Docker Compose (not cloud)

**Why:** Fastest path to working demo. Zero cloud networking concerns. Easy to teardown and rebuild. Debugging happens with `docker logs`, not CloudWatch.

**Trade-off:** Need to migrate to cloud for anything beyond a single-demo setup. But migration is mostly config changes; the architecture stays the same.

**Alternative considered:** AWS ECS / EC2 from day 1. Rejected for the POC — compounds difficulty during the hardest debugging week.

### Next.js for the web app

**Why:** Full-stack framework covers both the enrollment portal (employee-facing) and admin UI in one codebase. Built-in API routes handle the cert-issuance backend. Claude Code is highly productive against it.

**Trade-off:** Couples frontend and backend. When the platform grows, we may want to split them. For a POC, the simplicity wins.

**Alternative considered:** Separate Go backend + React frontend. Rejected as over-engineering for a POC.

### SQLite (or Postgres in dev) for data

**Why:** A single `devices` table is enough for the POC. SQLite removes another container from the stack. If we hit a limitation, switching to Postgres is a one-line change in whatever ORM we pick.

**Trade-off:** Won't match production — the MVP will need Postgres for RLS. We accept the small port.

---

## Component detail

### step-ca configuration

- **Root CA** — long-lived (10 years), self-signed, private key kept in container volume at `/home/step/secrets/root_ca_key`, protected by the password in `step-ca/password.txt`
- **Intermediate CA** — signs all client and server certs, 5-year validity
- **Provisioner `admin`** — JWK-type provisioner used for POC cert issuance. Password-protected. Will be replaced with an OIDC provisioner in week 4 to tie enrollment to Azure AD identity
- **OCSP responder** — runs on the same port (9000), same URL, handles revocation checks

### FreeRADIUS configuration

The POC uses a lightly modified default FreeRADIUS 3 config:

- **EAP module (`mods-enabled/eap`):** `default_eap_type = tls`. TLS config points at `/etc/raddb/certs-local/radius.crt`, `radius.key`, and `ca.crt` — mapped in from the host's `certs/` folder
- **Default site (`sites-enabled/default`):** EAP enabled in both `authorize` and `authenticate` blocks
- **Clients (`clients.conf`):** Hardcoded shared secret `testing123` for the UniFi AP and for loopback testing
- **OCSP validation:** Configured to call step-ca's OCSP responder on every auth request

### Web app (week 2+)

Three routes matter for the POC:

- `GET /enroll` — landing page with SSO login (week 4) or simple form (weeks 2-3)
- `POST /enroll/issue` — calls step-ca API to generate a client cert, bundles it with CA root and Wi-Fi config into a signed `.mobileconfig` XML, returns with MIME type `application/x-apple-aspen-config`
- `GET /admin` — simple table of enrolled devices with serial, expiry, and a revoke button. Revoke calls step-ca's revoke API and issues a RADIUS CoA Disconnect-Request to the UniFi controller

### Apple profile signing

- One-time setup: enrol in Apple Developer Program, generate a signing certificate, store in `.p12` format
- `.mobileconfig` XML is generated dynamically per enrollment, then signed using that `.p12` before serving
- Without signing, iOS shows a prominent "Unsigned Profile" warning that breaks the demo

---

## Security posture

This is a POC, not a production system. Specifically:

- The CA's root key is protected by a password in a local file. Fine for a laptop, unacceptable for production (should be in an HSM)
- No rate limiting on the enrollment endpoint
- No authentication on the admin UI initially (added as a hardcoded password in week 3, real auth comes with V2)
- The RADIUS shared secret `testing123` is hardcoded and publicly visible in this document
- TLS certs are self-signed by our own CA — browsers will warn on the enrollment page
- No audit logging beyond what the individual components write to their own logs
- No backup of the CA's signing keys — if the laptop dies, the CA is gone

All of these are deliberate POC-level trade-offs and must not carry into the MVP.

---

## File and directory layout

```
certgate-poc/
├── docker-compose.yml        # Defines step-ca + freeradius services
├── .gitignore                # Keeps secrets and keys out of git
├── README.md                 # Day-1 getting-started instructions
├── ARCHITECTURE.md           # This document
├── step-ca/                  # Mounted into the step-ca container
│   ├── password.txt          # CA password (never commit)
│   ├── certs/                # Generated root and intermediate CAs
│   ├── secrets/              # Encrypted signing keys
│   ├── config/               # ca.json configuration
│   └── db/                   # Cert issuance database
├── freeradius/
│   └── config/               # Mounted into the freeradius container as /etc/raddb
│       ├── mods-enabled/eap  # EAP-TLS configuration
│       ├── sites-enabled/default  # Authentication site
│       └── clients.conf      # Allowed RADIUS clients (APs)
├── certs/                    # Shared cert directory, mounted into freeradius
│   ├── ca.crt                # Copy of step-ca root for RADIUS to trust
│   ├── radius.crt            # RADIUS server's own cert
│   └── radius.key            # RADIUS server's private key
└── app/                      # (Week 2+) Next.js web app
    ├── pages/                # Enrollment + admin pages
    ├── api/                  # Cert issuance + revocation endpoints
    └── lib/                  # .mobileconfig generation helpers
```

---

## Authentication flow (end state)

The happy path the POC is building toward:

1. **User visits `/enroll`** on the enrollment web app from their iPhone
2. **User logs in** via SSO (Azure AD, week 4) — or via hardcoded form in weeks 2–3
3. **App calls step-ca** to issue a client cert with the user's UPN as the CN
4. **App builds `.mobileconfig`** containing the new cert, the CA root, and the Wi-Fi SSID configuration
5. **App signs the `.mobileconfig`** with the Apple-issued signing certificate
6. **iPhone downloads and installs** the profile through Safari's native handler
7. **iPhone sees the Wi-Fi SSID** and attempts to connect
8. **UniFi AP forwards the EAP-TLS request** to FreeRADIUS
9. **FreeRADIUS validates the client cert** against the CA root, optionally checks OCSP
10. **FreeRADIUS returns Access-Accept**, iPhone connects to the network

### Revocation path

1. **Admin clicks revoke** in the admin UI for a specific device
2. **App calls step-ca** to revoke the cert by serial number
3. **App sends RADIUS CoA Disconnect-Request** to the UniFi controller for that device's MAC address
4. **UniFi kicks the device** off the network
5. **Device tries to reconnect** → EAP-TLS handshake starts → FreeRADIUS queries OCSP → OCSP reports revoked → FreeRADIUS returns Access-Reject

This combination of CoA (instant disconnect) and OCSP (prevents reconnect) is what makes revocation genuinely "under 5 seconds" rather than "at the next session timeout."

---

## What working looks like, week by week

| Week | Done when |
|---|---|
| 1 | A laptop connects to a test SSID using a cert manually issued from step-ca, validated by FreeRADIUS |
| 2 | An iPhone browsing to `/enroll` gets a cert, installs a profile, and joins the SSID without any manual config |
| 3 | Clicking "revoke" in an admin page disconnects the iPhone within 5 seconds; reconnect is denied |
| 4 | Deployed to Fly.io / Render, SSO login via Azure AD working, demo video recorded |

---

## Known risks and debugging landmines

Captured so we know where to look when (not if) something breaks.

### EAP-TLS cert chain issues

**Symptom:** iPhone tries to join Wi-Fi, connection fails silently or asks for password.
**Likely cause:** Client doesn't trust RADIUS server cert, or RADIUS server cert missing `serverAuth` EKU.
**Debug path:** FreeRADIUS log in `-X` mode shows the full EAP exchange. Look for "alert" messages from the client.

### `.mobileconfig` UUID mismatch

**Symptom:** Profile installs cleanly but iPhone falls back to prompting for a password on the SSID.
**Likely cause:** The cert payload's UUID doesn't match the reference in the Wi-Fi payload.
**Debug path:** Open the generated `.mobileconfig` XML, verify `PayloadCertificateUUID` in the Wi-Fi block exactly matches `PayloadUUID` in the cert block.

### UniFi CoA support quirks

**Symptom:** Revocation revokes the cert but the device stays connected until its session times out.
**Likely cause:** UniFi requires specific RADIUS attributes in the CoA request (User-Name, Acct-Session-Id).
**Fallback:** If CoA proves unreliable, configure short RADIUS session timeouts (60s) and rely on OCSP rejection at re-auth time. Less magical demo but still valid.

### Apple Developer signing failures

**Symptom:** iPhone shows "Unsigned Profile" warning.
**Likely cause:** Signing cert expired, or wrong cert type used (must be "Apple Development" or "Developer ID", not distribution).
**Fix:** Regenerate signing cert via Apple Developer portal.

---

## Glossary

| Term | Meaning |
|---|---|
| **802.1x** | IEEE standard for port-based network access control. Wi-Fi access points use it to require authentication before granting access. |
| **EAP-TLS** | Extensible Authentication Protocol using TLS. The certificate-based authentication method inside 802.1x. |
| **RADIUS** | Remote Authentication Dial-In User Service — the protocol access points use to talk to authentication servers. |
| **RadSec** | RADIUS over TLS — secures RADIUS traffic over the internet. Not used in POC, used in MVP. |
| **CA** | Certificate Authority — the server that issues and signs certificates. |
| **OCSP** | Online Certificate Status Protocol — lets clients check whether a cert has been revoked in real time. |
| **CoA** | Change of Authorization — RADIUS extension that lets a server tell an access point to disconnect a connected device. |
| **SCEP** | Simple Certificate Enrolment Protocol — standard for devices to request certs. MDMs use it. |
| **Mobileconfig** | Apple's configuration profile format (XML). Bundles certs, Wi-Fi config, and more into a single installable file. |
| **Provisioner** | step-ca concept — a named credential that's allowed to request cert issuance. |
