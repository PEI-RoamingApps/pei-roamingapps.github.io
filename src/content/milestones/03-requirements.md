---
number: 3
title: Compliance, Licensing & Accessibility
status: done
summary: Definition of GDPR, licensing, sector-regulation and terms requirements, together with an accessibility review of the prototype.
deliverables:
  - title: "Apresentação da Milestone 3 (PDF)"
    status: done
  - title: Requisitos de privacidade e direito ao esquecimento
    status: done
  - title: Modelo de licenciamento e contribuições open source
    status: done
  - title: Avaliação das regulamentações NIS2 e Data Act
    status: done
  - title: Termos, responsabilidades e jurisdição
    status: done
  - title: Matriz de acessibilidade WCAG 2.2
    status: done
  - title: Revisão de usabilidade e demonstração do frontend estático
    status: done
presentations:
  - title: "Apresentação da Milestone 3"
    href: /documents/ms3-presentation.pdf
---

## Entregáveis

### Proteção de dados

The prototype distinguishes local developer identity data from information shared with federation partners. Full name, email and password remain in the home operator's private database, while partner operators receive only federation and session context, workload artefacts, compute quotas, quality-of-service targets and placement criteria.

The account-deletion flow includes permanent database deletion and operator token revocation. Sensitive credentials are handled through separate developer and operator access interfaces, workload namespace isolation, bcrypt password hashing and Kubernetes Secrets.

### Licensing

The project is planned as open source under Apache 2.0. Reused libraries may use permissive or weak-copyleft licences, and ETSI OpenOP is identified as the expected contribution target.

### Sector regulations

The prototype plans encrypted communication between operators, authentication across the EWBI interfaces and audit logging. Remaining work for a real operator includes incident reporting to authorities and security checks on federation partners.

For the Data Act, the prototype documents interfaces and application termination that propagates to a partner. A complete real-service implementation would additionally provide user data export.

### Terms and conditions

Developers contract with their home operator, while a federation agreement governs relations between operators. The contractual framework covers accurate placement information, lawful use, resource limits, best-effort latency, liability boundaries, cancellation and the propagation of workload removal to partner platforms.

Personal data remains protected across borders under GDPR. Developers may restrict deployment regions, and workloads must only be handed over to partners within the permitted jurisdictions. Federation and interface changes require explicit agreement and versioning.

### Accessibility

A WCAG 2.2 matrix identifies barriers for blind and motor-limited users. The review prioritises label binding and input relationships for authentication fields, keyboard-operable provider selection, and non-dragging controls for latency preferences, together with the proposed mitigations and severity levels.