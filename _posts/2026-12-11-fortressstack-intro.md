---
title: "FortressStack: Rebuilding a Failed PCI-DSS Infrastructure in Seven Layers"
date: 2026-12-11 00:00:00 +0100
project: "FortressStack"
permalink: /posts/fortressstack-intro/
categories: [Cybersecurity, Infrastructure]
tags: [defense-in-depth, pci-dss, kubernetes, pki, waf, modsecurity, crowdsec]
description: "An e-commerce company processing 50,000 card transactions a day has just failed its PCI-DSS audit. A look at the seven-layer defense-in-depth rebuild architecture and the core design constraints shaping the series."
pageviews: true
---

An e-commerce company processing 50,000 card transactions a day has just failed its PCI-DSS audit. Cardholder data is not encrypted at rest, there is no WAF in front of the application, TLS runs on default settings, containers run as root, and nobody watches file integrity. FortressStack starts from that failure and rebuilds the platform layer by layer.

This project builds on a hands-on scenario proposed by network and cybersecurity engineer Khalid Amatoch. The company is fictional (I call it Med-Atlas Commerce), but I treat the audit findings as real requirements. The design rule I follow is that each layer must still protect the data if the layer above it has been compromised. A WAF will eventually miss something, so the container has to limit what an attacker can do next, and the database has to stay unreadable if the container falls.

The stack has seven layers:

| Layer | Scope |
|---|---|
| 7 | Application: ModSecurity WAF with the OWASP Core Rule Set, CrowdSec, Content Security Policy |
| 6 | Transport: TLS 1.3, private PKI, mTLS between services |
| 5 | Container runtime: distroless images, seccomp, Falco, image signing |
| 4 | Network: default-deny policies, mTLS service mesh, eBPF visibility |
| 3 | Host: CIS Level 2 hardening, file integrity, auditing, immutable deployments |
| 2 | Data: LUKS, column-level encryption, Vault, encrypted backups |
| 1 | Hypervisor: hardened Proxmox, IOMMU isolation, encrypted VM storage |

I do not build them in numerical order. The order follows dependencies: the PKI first, because everything else needs certificates, then the WAF, the containers and network policies, host hardening, and finally encryption and secrets. Each post covers one phase and ends with a check that shows it works, followed by what went wrong along the way, since most of what I learned came from there.

Two decisions shape the whole series. I only attack the platform once everything is built, with five scenarios: a WAF bypass with encoding tricks, a container escape through CVE-2024-21626 in runc, tampering with `/etc/passwd`, a rogue certificate presented to an internal service, and an attempt to dump the database. And I do not build the hypervisor layer. IOMMU isolation and Secure Boot cannot be tested inside nested virtualization, so I document that layer and keep the hands-on work for the six others.

The next posts will walk through the build phases in dependency order: starting with the private PKI, then the WAF layer, container runtime and network policies, host hardening, and finally data encryption and secrets management
