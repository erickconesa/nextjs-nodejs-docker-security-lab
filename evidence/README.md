
# Technical Evidence — Week 07

This section presents the technical evidence collected during the secure Next.js and Node.js backend deployment laboratory.

## CT-01 — Optimized Backend Architecture

### EV-01.1 — Multi-Stage Dockerfile

Three-stage Docker build using an optimized Alpine Linux runtime and non-root execution.

![Multi-Stage Dockerfile](01-dockerfile.png)

### EV-01.2 — Production Build

Successful Next.js production compilation using Turbopack.

- Compilation completed in 8.1 seconds.
- Static pages generated successfully.
- Dynamic monitoring endpoint available.

![Production Build](02-production-build.png)

### EV-01.3 — Docker Image Optimization

Validation of the container image optimization process.

| Version | Image Size |
|---|---:|
| V1 | 253.39 MB |
| V2 | 162.40 MB |
| V3 | 134.10 MB |
| V4 | 134.11 MB |

**Final image size reduction: 47.07%.**

![Docker Image Optimization](03-image-optimization.png)

---

## CT-02 — Private Deployment and Security

### EV-02.1 — Network Isolation and Security

Validation of nftables filtering, restricted backend access, automated security recovery and container isolation.

- 22 unauthorized packets dropped.
- No published backend ports.
- Security automation active.
- Existing services preserved.

![Network Security](04-network-security.png)

### EV-02.2 — Encrypted PostgreSQL Connectivity

Successful backend startup and encrypted database connectivity.

- PostgreSQL 17.
- TLS 1.3.
- Certificate verification.
- HTTP 200 response.
- Controlled resource consumption.

![PostgreSQL TLS](05-postgresql-tls.png)

### EV-02.3 — HTTPS Functional Validation

Functional validation of the Next.js monitoring dashboard through the Nginx reverse proxy.

- HTTPS access.
- HTTP 200 response.
- Periodic monitoring requests.
- Application-specific Content Security Policy.
- Real database connectivity status.

![HTTPS Validation](06-https-validation.png)

---

## Validation Summary

| Technical Control | Evidence | Status |
|---|---:|---|
| CT-01 — Backend Optimization | 3 | PASS |
| CT-02 — Deployment and Security | 3 | PASS |
| Total | 6 | VALIDATED |

All evidence was collected during the actual laboratory implementation.

## Author

**Erick Conesa Pérez**

ASIR Technical Laboratory — Week 07

November 30, 2026

[Back to project overview](../README.md)
