
# Technical Implementation — Week 07

## 1. Project Scope

Deployment of an optimized Next.js and Node.js backend within a private Docker infrastructure, including encrypted PostgreSQL connectivity, reverse proxy integration and automated network security.

## 2. Initial Environment

- Ubuntu Server 26.04.1 LTS
- 2 virtual CPUs
- 2.5 GiB RAM
- Docker 29.9.3
- Existing containerized services preserved

## 3. Multi-Stage Docker Build

The production image was developed using three independent stages:

- Dependencies: reproducible installation using npm ci.
- Builder: Next.js standalone compilation.
- Runner: minimal Alpine Linux runtime with Node.js.

Unnecessary image optimization dependencies were excluded because the application uses CSS and SVG assets.

### Optimization Results

| Version | Image Size |
|---|---:|
| V1 | 253.39 MB |
| V2 | 162.40 MB |
| V3 | 134.10 MB |
| V4 | 134.11 MB |

Final reduction: 47.07%.

The final image meets the maximum size requirement of 150 MB.

## 4. Container Hardening

- Non-root user with UID 1001.
- All Linux capabilities removed.
- No-new-privileges enabled.
- Memory limited to 256 MiB.
- CPU limited to one core.
- No published backend ports.
- Credentials excluded from the Docker image.

## 5. Database Security

PostgreSQL 17 was configured to provide encrypted connectivity using a private certificate authority.

Security controls:

- TLS 1.3.
- SCRAM-SHA-256 authentication.
- Dedicated application account.
- Maximum of five database connections.
- Certificate authority verification.
- Server identity verification.
- Rejection of non-encrypted connections.
- Rejection of unauthorized database access.

### Validated Encryption

| Parameter | Result |
|---|---|
| Protocol | TLS 1.3 |
| Cipher | TLS_AES_256_GCM_SHA384 |
| Encryption strength | 256 bits |
| Certificate verification | Passed |
| Unencrypted connection | Rejected |

## 6. Network Architecture

The infrastructure uses separate Docker frontend and backend networks.

The PostgreSQL network is configured as internal.

Next.js communicates with both networks, while Nginx provides authorized access through the frontend network.

```mermaid
flowchart TD
    CLIENT[Authorized Client]
    EDGE[Host Nginx - HTTPS 443]
    PROXY[Docker Nginx]
    APP[Next.js - TCP 3000]
    DB[PostgreSQL 17 - TCP 5432]
    FLASK[Existing Flask Service]
    FW[nftables Security Layer]
    SD[systemd Automation]

    CLIENT --> EDGE
    EDGE --> PROXY
    PROXY --> APP
    PROXY --> FLASK
    APP -->|TLS 1.3| DB
    SD --> FW
    FW -.-> APP
```

## 7. Network Access Control

Initial testing demonstrated that Docker network segmentation alone did not prevent lateral access.

Additional nftables security controls were implemented:

- Bridge-level traffic filtering.
- Inet-level traffic filtering.
- Reverse proxy authorization.
- Direct host access restrictions.
- Unauthorized container access restrictions.
- Atomic firewall rule replacement.
- Preservation of existing firewall tables.

## 8. Security Automation

Firewall persistence was configured using systemd.

The implementation includes:

- Preventive firewall initialization before Docker.
- Default restrictive security mode.
- Dynamic identification of the authorized reverse proxy.
- Automatic identity verification every 15 seconds.
- Recovery from the restrictive security configuration.

## 9. Reverse Proxy Integration

The Next.js application was deployed under the following base path:

    /nextjs

The Nginx configuration preserves previously deployed Flask services.

Security features include:

- HTTPS termination.
- Application-specific Content Security Policy.
- SHA-256 script hashes.
- No unsafe-inline or unsafe-eval script directives.

## 10. Backend Monitoring

The monitoring endpoint is available through the authorized reverse proxy:

    /nextjs/api/status

The application monitors:

- Backend availability.
- PostgreSQL connection status.
- Encryption status.
- TLS protocol version.

The frontend requests updated information every 30 seconds.

## 11. Final Validation

| Test | Result |
|---|---|
| Optimized Docker image | PASS |
| Image below 150 MB | PASS |
| Non-root execution | PASS |
| PostgreSQL TLS 1.3 | PASS |
| Certificate verification | PASS |
| Unencrypted database access rejection | PASS |
| Unauthorized container access blocked | PASS |
| Direct host access blocked | PASS |
| HTTPS application access | PASS |
| Firewall recovery | PASS |
| Existing Flask availability | PASS |

Final network validation registered 22 dropped unauthorized packets.

## 12. Validation Limitations

A complete host reboot and reverse proxy recreation were not performed.

Firewall persistence was configured, and automatic recovery from the restrictive configuration was successfully validated.

Future application builds may require updating Content Security Policy hashes.

## 13. Conclusion

This laboratory demonstrates practical experience in container optimization, Linux administration, encrypted database connectivity, network segmentation, infrastructure hardening and automated security management.

The implementation was completed and validated on November 30, 2026.

---

Author: Erick Conesa Pérez

ASIR Technical Laboratory — Week 07
