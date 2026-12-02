
# Backend Configuration and Security Reference

## Overview

This document describes the technical configurations used during Week 07 of my ASIR laboratory.

Configuration excerpts have been sanitized to protect private infrastructure details. They are provided for educational and documentation purposes.

## 1. Next.js Configuration

The application uses standalone output to minimize the production runtime.

Key configuration parameters:

```javascript
output: 'standalone',
basePath: '/nextjs',
reactStrictMode: true,
poweredByHeader: false,
images: {
    unoptimized: true
}
```

The production build also excludes unnecessary Sharp and @img dependencies through output file tracing configuration.

## 2. Docker Build Commands

Install locked dependencies:

```bash
npm ci --include=dev --no-fund --no-audit
```

Compile the application:

```bash
npm run build
```

Build the optimized production image:

```bash
docker build --progress=plain \
  -t asir-nextjs:s07-v4 .
```

Inspect the resulting image:

```bash
docker images asir-nextjs
docker image inspect asir-nextjs:s07-v4
```

Final image size: 134.11 MB.

## 3. Docker Runtime Security

The final container configuration implements:

| Parameter | Value |
|---|---|
| Runtime user | UID 1001 |
| Memory limit | 256 MiB |
| CPU limit | 1 CPU |
| Linux capabilities | ALL dropped |
| No-new-privileges | Enabled |
| Application port | 3000 |
| Published ports | None |

## 4. Docker Compose Deployment

Validate the Compose configuration:

```bash
docker compose -f compose.yaml config --quiet
```

Deploy the previously built image:

```bash
docker compose -f compose.yaml up -d --no-build
```

Inspect the running containers:

```bash
docker ps
```

The application is connected to separate frontend and backend networks.

## 5. PostgreSQL TLS Configuration

PostgreSQL 17 provides encrypted database connectivity.

Enable SSL:

```sql
ALTER SYSTEM SET ssl = on;
SELECT pg_reload_conf();
```

Authentication policy:

- Dedicated database account.
- SCRAM-SHA-256 authentication.
- TLS required.
- Access restricted to the application database.
- Maximum of five connections.
- Private certificate authority.
- Server certificate verification.

### Sanitized pg_hba.conf Example

```conf
local   all       app_user                 reject
hostssl app_db    app_user  BACKEND_CIDR   scram-sha-256
host    all       app_user  all            reject
```

BACKEND_CIDR represents the authorized private network.

Database and account names have been replaced with generic identifiers.

### TLS Validation

| Parameter | Validated Result |
|---|---|
| TLS protocol | TLSv1.3 |
| Cipher | TLS_AES_256_GCM_SHA384 |
| Encryption strength | 256 bits |
| CA verification | Successful |
| Server identity verification | Successful |
| Non-TLS connections | Rejected |

## 6. Nginx Reverse Proxy

The application is served through the following base path:

```text
/nextjs
```

Monitoring endpoint:

```text
/nextjs/api/status
```

The deployment uses two reverse proxy layers:

1. Host Nginx with HTTPS termination.
2. Docker Nginx forwarding authorized requests to Next.js.

Configuration validation:

```bash
nginx -t
```

Reload the host configuration:

```bash
sudo systemctl reload nginx
```

The application-specific Content Security Policy uses SHA-256 script hashes without unsafe-inline or unsafe-eval.

Existing Flask routes and security policies were preserved.

## 7. nftables Network Protection

Docker network segmentation was reinforced using independent nftables tables.

The firewall implements:

- Bridge-level filtering.
- Inet-level filtering.
- Authorized reverse proxy identification.
- Unauthorized lateral access prevention.
- Direct host access restrictions.
- Atomic rule replacement.
- Preservation of existing firewall rules.

Configuration syntax validation:

```bash
sudo nft -c -f security/nextjs-replace.nft
```

Inspect the active security tables:

```bash
sudo nft list table bridge corgon_s07
sudo nft list table inet corgon_s07
```

The final validation registered 22 dropped packets and 14 authorized packets at bridge level.

## 8. systemd Security Automation

Firewall persistence and recovery are managed through systemd.

The implementation includes:

- Preventive firewall bootstrap.
- Docker startup dependency.
- Restrictive initial security mode.
- Dynamic reverse proxy authorization.
- Identity verification every 15 seconds.

Service activation:

```bash
sudo systemctl enable corgon-s07-bootstrap.service
sudo systemctl enable --now corgon-s07-refresh.timer
```

Automatic recovery from the restrictive security mode was successfully validated.

A complete host reboot was not performed.

## 9. Final Security Validation

| Security Control | Result |
|---|---|
| Non-root execution | PASS |
| Container resource limits | PASS |
| Encrypted database connection | PASS |
| Certificate verification | PASS |
| Non-TLS connection rejection | PASS |
| Unauthorized database access rejection | PASS |
| Direct application access blocked | PASS |
| Authorized HTTPS access | PASS |
| Firewall recovery | PASS |
| Existing services preserved | PASS |

## Security Notice

This directory contains documented configuration excerpts, not a complete deployable infrastructure.

Private addresses, domain names, credentials, certificates, private keys and sensitive firewall identifiers have been intentionally excluded.

---

ASIR Technical Laboratory — Week 07

Author: Erick Conesa Pérez
