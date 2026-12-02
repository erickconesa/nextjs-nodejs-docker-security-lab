
# Next.js & Node.js — Secure Backend Deployment Lab

![Next.js](https://img.shields.io/badge/Next.js-16.4.6-000000?style=for-the-badge&logo=nextdotjs)
![Node.js](https://img.shields.io/badge/Node.js-24.22.3-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse_Proxy-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Alpine Linux](https://img.shields.io/badge/Alpine_Linux-3.23-0D597F?style=for-the-badge&logo=alpinelinux&logoColor=white)
![TLS](https://img.shields.io/badge/TLS-1.3-success?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-Hardening-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Validated-success?style=for-the-badge)


## Project Documentation

| Section | Description |
|---|---|
| [Technical Implementation](docs/implementation.md) | Detailed architecture, deployment and technical validation |
| [Configuration Reference](configs/README.md) | Backend configuration, Docker, PostgreSQL, Nginx and security controls |
| [Technical Evidence](evidence/README.md) | Six original laboratory validation screenshots |

---

## Project Overview

This project documents the design, optimization, deployment and security hardening of a containerized Next.js backend within a private laboratory infrastructure.

Developed as part of my Higher National Diploma in Networked Computer Systems Administration (ASIR), Week 07 focuses on production-oriented backend provisioning, lightweight container images, encrypted database connectivity and network access control.

The implementation builds upon the infrastructure developed during previous laboratory projects while preserving existing services.

## Key Achievements

| Metric | Result |
|---|---:|
| Initial Docker image | 253.39 MB |
| Final Docker image | 134.11 MB |
| Image size reduction | 47.07% |
| Maximum image size requirement | 150 MB |
| Margin below requirement | 15.89 MB |
| Container memory limit | 256 MiB |
| Container CPU limit | 1 CPU |
| Database encryption | TLS 1.3 |
| Database authentication | SCRAM-SHA-256 |
| Published backend ports | 0 |
| Technical controls validated | 2/2 |
| Technical evidence collected | 6 |

## Project Objectives

- Build an optimized production-ready Next.js container.
- Implement a multi-stage Docker build.
- Reduce the runtime image size below 150 MB.
- Remove unnecessary development dependencies.
- Run the application as a non-root user.
- Deploy the backend using Docker Compose.
- Implement encrypted PostgreSQL connectivity.
- Restrict direct access to the application runtime.
- Provide controlled HTTPS access through Nginx.
- Automate firewall configuration and recovery.
- Preserve previously deployed laboratory services.

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu Server | Host operating system |
| Docker | Container runtime |
| Docker Compose | Reproducible service deployment |
| Next.js 16.4.6 | Backend and web application framework |
| Node.js 24.22.3 | JavaScript runtime |
| React 19.3.1 | Web interface |
| Alpine Linux 3.23 | Lightweight production runtime |
| PostgreSQL 17 | Relational database |
| Nginx | Reverse proxy and HTTPS access |
| OpenSSL | Private certificate infrastructure |
| nftables | Network filtering and access control |
| systemd | Security automation and persistence |
| UFW | Host firewall |

## Infrastructure Architecture

```mermaid
flowchart TD
    CLIENT["Authorized Client"]

    subgraph HOST["Private Ubuntu Infrastructure"]
        EDGE["Host Nginx<br/>HTTPS 443"]

        subgraph FRONTEND["Docker Frontend Network"]
            PROXY["Nginx Reverse Proxy"]
            APP["Next.js Backend<br/>Non-root Runtime"]
            FLASK["Existing Flask Service"]
        end

        subgraph BACKEND["Internal Docker Backend Network"]
            DB["PostgreSQL 17"]
        end

        FIREWALL["nftables<br/>Bridge and Inet Filtering"]
        SYSTEMD["systemd<br/>Bootstrap and Refresh Timer"]
    end

    CLIENT -->|HTTPS| EDGE
    EDGE --> PROXY
    PROXY -->|Authorized HTTP| APP
    PROXY --> FLASK
    APP -->|TLS 1.3 - Verified CA| DB
    SYSTEMD --> FIREWALL
    FIREWALL -.-> APP
```

The application is connected to two separate Docker networks. The reverse proxy operates on the frontend network, while PostgreSQL remains on an internal backend network.

Additional nftables rules restrict direct connections to the Next.js runtime.

Neither the application port nor the PostgreSQL port is published to the host network.

## Docker Image Optimization

The application was built using a three-stage Dockerfile.

```mermaid
flowchart LR
    A["Stage 1<br/>Dependencies"] --> B["Stage 2<br/>Application Build"]
    B --> C["Stage 3<br/>Minimal Runtime"]
```

### Stage 1 — Dependencies

- Installation of locked npm dependencies.
- Reproducible dependency management using package-lock.json.
- Development dependencies available during compilation.

### Stage 2 — Build

- Next.js production compilation.
- Standalone output generation.
- Controlled build resource usage.
- Exclusion of unnecessary image optimization dependencies.

### Stage 3 — Runtime

- Alpine Linux 3.23.
- Native Node.js runtime.
- Standalone application files.
- No npm development environment.
- Non-root execution using UID 1001.

### Optimization Results

| Image version | Size |
|---|---:|
| V1 — Initial build | 253.39 MB |
| V2 — Optimized runtime | 162.40 MB |
| V3 — Standalone optimization | 134.10 MB |
| V4 — Final deployment | 134.11 MB |

The final image achieves a reduction of approximately **47.07%**, meeting the required size limit of 150 MB without removing cryptographic libraries.

## Security Hardening

### Container Security

- Non-root runtime user.
- All Linux capabilities dropped.
- No-new-privileges enabled.
- CPU and memory resource limits.
- No direct application port publishing.
- Sensitive files excluded from the build context.

### Database Security

- PostgreSQL 17.
- TLS 1.3 encrypted connections.
- Private certificate authority.
- Server certificate identity verification.
- SCRAM-SHA-256 authentication.
- Dedicated application database account.
- Restricted database privileges.
- Rejection of non-encrypted connections.
- Protection of credentials and private keys.

### Network Security

Network segmentation was combined with additional access control after testing demonstrated that Docker network membership alone did not prevent lateral access.

The implemented security controls include:

- Separate frontend and backend networks.
- Internal PostgreSQL network.
- nftables bridge-level filtering.
- nftables inet-level filtering.
- Restricted application access from unauthorized containers.
- Restricted direct access from the Ubuntu host.
- Reverse proxy identification by IP address and virtual interface.
- Atomic firewall rule replacement.

### Automated Security Persistence

Security rules are managed through systemd automation:

- Preventive firewall bootstrap before Docker startup.
- Default restrictive configuration.
- Dynamic reverse proxy authorization.
- Periodic identity verification every 15 seconds.
- Automatic recovery from the restrictive mode.
- Preservation of unrelated firewall tables.

## Reverse Proxy and HTTPS

The application is accessed through an authorized Nginx reverse proxy.

The deployment includes:

- HTTPS termination.
- Application-specific Content Security Policy.
- SHA-256 script hashes.
- No unsafe-inline or unsafe-eval script directives.
- Preservation of existing Flask routes and security policies.
- Private network access.

The Next.js and PostgreSQL services are not directly exposed to the Internet.

## Backend Monitoring

The application includes a dynamic monitoring endpoint:

```text
/nextjs/api/status
```

The endpoint provides real-time information about application and database connectivity, including:

- Backend availability.
- PostgreSQL connection status.
- Database encryption status.
- TLS protocol version.
- Connection monitoring.

The frontend periodically requests the endpoint every 30 seconds.

## Technical Validation

| Validation | Result |
|---|---|
| Multi-stage Docker build | PASS |
| Image size below 150 MB | PASS |
| Non-root container execution | PASS |
| Application startup | PASS |
| HTTP application response | PASS |
| PostgreSQL encrypted connectivity | PASS |
| TLS 1.3 negotiation | PASS |
| Certificate identity verification | PASS |
| Rejection of non-TLS connections | PASS |
| Unauthorized database access rejection | PASS |
| Unauthorized frontend access blocked | PASS |
| Unauthorized backend access blocked | PASS |
| Direct host access blocked | PASS |
| HTTPS reverse proxy access | PASS |
| Docker Compose deployment | PASS |
| Firewall automatic recovery | PASS |
| Existing Flask service availability | PASS |

During the final controlled network validation, 22 unauthorized packets were dropped and authorized reverse proxy communication remained operational.

A complete host reboot and reverse proxy recreation were not performed. Firewall startup persistence was configured, while recovery from the restrictive configuration was successfully tested.

## Technical Controls

### CT-01 — Optimized Backend Architecture

- Multi-stage Dockerfile.
- Next.js standalone compilation.
- Runtime optimization.
- Image size analysis.
- Non-root execution.
- Resource validation.

### CT-02 — Private Deployment and Encrypted Connectivity

- Docker Compose deployment.
- PostgreSQL TLS configuration.
- Private certificate infrastructure.
- Nginx reverse proxy.
- HTTPS validation.
- Network isolation and lateral access testing.
- Persistent firewall automation.

## Technical Evidence

Six original screenshots documenting the implementation and technical validation of the project.

### CT-01 — Optimized Backend Architecture

#### EV-01.1 — Multi-Stage Dockerfile

![Multi-Stage Dockerfile](evidence/01-dockerfile.png)

#### EV-01.2 — Successful Production Build

![Production Build](evidence/02-production-build.png)

#### EV-01.3 — Docker Image Optimization

![Docker Image Optimization](evidence/03-image-optimization.png)

**Final image size: 134.11 MB — 47.07% reduction.**

---

### CT-02 — Private Deployment and Security

#### EV-02.1 — Network Isolation and Security

![Network Security](evidence/04-network-security.png)

#### EV-02.2 — Encrypted PostgreSQL Connectivity

![PostgreSQL TLS](evidence/05-postgresql-tls.png)

#### EV-02.3 — HTTPS Functional Validation

![HTTPS Validation](evidence/06-https-validation.png)

---

[View detailed technical evidence](evidence/README.md)

[View technical implementation](docs/implementation.md)

[View configuration reference](configs/README.md)


## Skills Demonstrated

- Linux System Administration
- Docker and Containerization
- Docker Compose
- Multi-Stage Container Builds
- Container Image Optimization
- Next.js Backend Deployment
- Node.js Runtime Management
- PostgreSQL Administration
- TLS and Certificate Management
- Network Segmentation
- Firewall Administration
- nftables
- Nginx Reverse Proxy
- Infrastructure Hardening
- systemd Automation
- Technical Documentation
- Troubleshooting and Security Validation

## Security and Privacy Notice

This repository documents an educational laboratory implementation.

Production credentials, private keys, internal network identifiers, original confidential documentation and infrastructure access details are intentionally excluded.

The project demonstrates practical security controls within a controlled environment and does not constitute a production security certification.

## About the Author

**Erick Conesa Pérez**

Higher National Diploma in Networked Computer Systems Administration (ASIR).

Focused on Linux system administration, networking, cybersecurity, containerization, infrastructure automation and DevOps technologies.

- GitHub: [erickconesa](https://github.com/erickconesa)
- Project: ASIR Technical Laboratory — Week 07
- Completed: November 30, 2026

---

*Part of my continuous hands-on infrastructure and cybersecurity learning portfolio.*

