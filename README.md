# PQC Scanner – Post-Quantum Cryptography Migration Assessment Tool

```text
██████╗  ██████╗  ██████╗      ███████╗ ██████╗ █████╗ ███╗   ██╗███╗   ██╗███████╗██████╗
██╔══██╗██╔═══██╗██╔════╝      ██╔════╝██╔════╝██╔══██╗████╗  ██║████╗  ██║██╔════╝██╔══██╗
██████╔╝██║   ██║██║           ███████╗██║     ███████║██╔██╗ ██║██╔██╗ ██║█████╗  ██████╔╝
██╔═══╝ ██║▄▄ ██║██║           ╚════██║██║     ██╔══██║██║╚██╗██║██║╚██╗██║██╔══╝  ██╔══██╗
██║     ╚██████╔╝╚██████╗      ███████║╚██████╗██║  ██║██║ ╚████║██║ ╚████║███████╗██║  ██║
╚═╝      ╚══▀▀═╝  ╚═════╝      ╚══════╝ ╚═════╝╚═╝  ╚═╝╚═╝  ╚═══╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝

                Post-Quantum Cryptography Migration Assessment Tool
```

@Author: Norberto Martinez {nbitmtz[at]gmail[dot]com}
## Overview

**PQC Scanner** is a lightweight security assessment tool designed to help organizations identify cryptographic assets that may become vulnerable in the era of **quantum computing**.

The scanner evaluates both **source code** and **live TLS services** to detect the use of classical cryptographic algorithms whose security is expected to be broken or significantly weakened by quantum algorithms such as **Shor's Algorithm** and **Grover's Algorithm**.

The goal is to provide security engineers, penetration testers, compliance teams, and developers with a quick inventory of systems requiring migration toward **Post-Quantum Cryptography (PQC)**.

Unlike large security frameworks, PQC Scanner is designed to be:

- Lightweight
- Fast
- Dependency-minimal
- Easy to integrate into CI/CD pipelines
- Suitable for security audits and migration assessments

---

# Features

## Source Code Analysis

Scans source code repositories using multi-language regular expressions to identify the use of classical cryptographic primitives.

Supported languages include:

- Python
- Java
- JavaScript / TypeScript
- PHP
- C
- C++
- C#
- Go
- Rust
- Kotlin
- Swift
- and many others

The scanner detects usage patterns such as:

- RSA
- DSA
- Diffie-Hellman (DH)
- Elliptic Curve Cryptography (ECC)
- ECDSA
- ECDH
- SHA-1
- MD5
- Weak RSA key sizes
- Legacy cryptographic APIs

Each finding includes contextual information to help prioritize migration efforts.

---

## Live TLS Certificate Inspection

The scanner can connect directly to remote TLS services and inspect their certificates.

It extracts information including:

- Public key algorithm
- Signature algorithm
- Key size
- Certificate issuer
- Certificate subject
- Expiration date

The tool highlights certificates relying on quantum-vulnerable public key cryptography such as:

- RSA
- DSA
- ECDSA
- ECC

This enables organizations to quickly inventory Internet-facing services that will require future certificate replacement.

---

## Risk Classification

Every detected algorithm is mapped to its expected quantum resistance.

Example categories include:

| Algorithm | Quantum Risk |
|------------|--------------|
| RSA | High |
| DSA | High |
| Diffie-Hellman | High |
| ECC | High |
| ECDSA | High |
| SHA-1 | Deprecated |
| MD5 | Broken |
| AES-128 | Reduced security (Grover) |
| AES-256 | Recommended |
| SHA-256 | Acceptable |

---

## JSON Reporting

Results can be exported as structured JSON for:

- SIEM ingestion
- Vulnerability management
- Compliance reports
- Dashboards
- CI/CD pipelines
- Automation workflows

---

# Usage

## Scan a source code repository

```bash
python3 pqc_scanner.py code /path/to/repository
```

---

## Scan one or more TLS servers

```bash
python3 pqc_scanner.py tls example.com:443 github.com:443
```

---

## Perform both scans simultaneously

```bash
python3 pqc_scanner.py both /path/to/repository example.com:443
```

---

## Export results to JSON

```bash
python3 pqc_scanner.py both /path/to/repository example.com:443 --json report.json
```

---

# Output Example

```
[HIGH] RSA detected
File:
    auth.py

Line:
    142

Context:
    RSA.generate(2048)

Recommendation:
    Consider migrating to a NIST-approved Post-Quantum Cryptographic algorithm.
```

---

# Why Post-Quantum Cryptography?

Quantum computers capable of executing **Shor's Algorithm** could efficiently break widely deployed public-key cryptographic systems, including:

- RSA
- DSA
- Diffie-Hellman
- Elliptic Curve Cryptography (ECC)

Additionally, **Grover's Algorithm** reduces the effective security of symmetric algorithms by approximately half, making stronger key sizes advisable.

As organizations begin preparing for the transition to quantum-resistant standards, identifying legacy cryptographic implementations is a critical first step.

PQC Scanner assists this migration by providing a fast, automated inventory of cryptographic assets across source code and deployed TLS infrastructure.

---

# Dependencies

The tool intentionally keeps external dependencies to a minimum.

Required:

- Python 3.9+
- `cryptography`

Install if necessary:

```bash
pip install cryptography
```

---

# Typical Use Cases

- Security assessments
- Post-Quantum Cryptography readiness evaluations
- Secure code reviews
- DevSecOps pipelines
- Internal audits
- Certificate inventories
- Compliance reporting
- Infrastructure modernization
- Software Bill of Materials (SBOM) enrichment

---

# License

This project is intended for educational, research, and defensive security purposes.
```