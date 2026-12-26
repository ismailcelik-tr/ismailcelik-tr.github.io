# İsmail Çelik — CV

Senior Software & AI Engineer

Ankara, Türkiye · Remote-ready (GMT+3) · ismailceliktr00@gmail.com
[LinkedIn](https://www.linkedin.com/in/ismailcelik) · [GitHub](https://github.com/ismailcelik-tr) · [Portfolio](https://ismailcelik-tr.github.io/) · [PDF version](https://ismailcelik-tr.github.io/generated-cv/001-ismailcelik-en.pdf)

## Summary

I build AI-powered systems, backend services and the infrastructure that keeps them reliable in production. My experience spans both sides of the stack: designing and building services with Node.js, Python, Go and Java, while operating the systems underneath them — Linux environments, cloud, containers and orchestration platforms. I combine computer engineering foundations with hands-on experience in LLM-based applications, agentic workflows and agent orchestration, and focus on building production-grade AI platforms that are scalable, reliable, observable, secure and maintainable.

## Core skills

- **Languages:** Python, Node.js/TypeScript, JavaScript, Go, Java, C#, SQL
- **AI / LLM:** Claude & OpenAI APIs, Ollama, llama.cpp, RAG, AI agents, agentic workflows, tool calling/function calling, MCP, model routing, retrieval evaluation, Claude Code
- **Backend:** FastAPI, Spring Boot, Express, REST API design, PostgreSQL, MySQL, MongoDB, Redis, pgvector, Qdrant, Chroma
- **Infrastructure:** Docker, Kubernetes, Terraform, AWS, GCP, CI/CD, Linux administration, network and firewall operations
- **Observability:** Prometheus, Grafana, structured logging, request-level tracing

## Experience

### Senior Software Engineer | Netelsan

Dec 2025 – Present · Ankara, Türkiye · Full-time

AI, backend and platform engineering for IP-intercom, burglar alarm and smart-home products.

- Built a RAG-based technical support assistant for Netelsan's intercom, alarm and smart-home products — indexes product manuals, installation guides and past support cases, answers technician and customer queries with source citations on local LLMs, and is tracked against a retrieval evaluation set.
- Designed an AI-powered ERP with an LLM agent layer over the core modules — users query and act on business data in natural language through tool calling over the ERP's own APIs, with role-based permissions enforced on every tool call. A model router sends each request to an LLM by task type, and lightweight decision models handle well-defined classification tasks that don't need a full LLM.
- Built Vectrax, an AI-powered image recognition application — object/person detection on camera streams served through a FastAPI inference service.
- Build and operate the Android/iOS/WebRTC service infrastructure on AWS — a horizontally scalable, Docker-based architecture serving the deployed device fleet and load-tested well beyond current production volume.
- Instrumented the production Node.js services with structured logging (pino), Prometheus metrics and Grafana dashboards — incidents now surface through alerting instead of user reports, with request-level traces available for diagnosis.
- Designed and shipped an automated versioning and distribution system that wires R&D CI/CD output into the production line, eliminating manual software installation errors on the line.
- Own database operations and monitoring for the web and mobile backends.

Stack: Python, FastAPI, Node.js/TypeScript, Ollama, llama.cpp, Claude & OpenAI APIs, tool calling/function calling, MCP, agent loop, model router, pgvector, Qdrant, Chroma, WebRTC, PostgreSQL, MongoDB, Redis, AWS, Docker, Prometheus, Grafana

### Software Engineer (Contract) | Al Samah Est. for General Contracting

Feb 2022 – Dec 2025 · Remote · Saudi Arabia

A custom ERP platform for a Saudi general contracting company, delivered end to end and rolled out company-wide across site operations, HR and finance.

- Designed and built the backend in Java and Spring Boot over MySQL, covering human resources, project management, inventory, equipment, and purchasing and supplier management.
- Built the web application in React for site managers, HR and finance users.
- Developed a companion Flutter mobile app providing map-based field personnel tracking for site supervisors.
- Delivered the reporting layer as the final phase, closing out the project.

Stack: Java, Spring Boot, MySQL, React, JavaScript, Flutter, Dart

### Software Engineer | Netelsan

Jan 2021 – Jan 2022 · Ankara, Türkiye · Full-time

- Built backend and mobile applications for smart-home and remote-monitoring products.
- Operated the company Linux and Windows server estate — Active Directory, DNS, DHCP, RDP — across internal and external servers.
- Managed network and security infrastructure: Sophos/WatchGuard firewalls, switching, and camera systems.
- Delivered Uyumsoft ERP and Synology backup integrations.

Stack: Node.js, React Native, MongoDB, Linux, Windows Server, Sophos

## Earlier experience

### Mobile Application Developer | Bitcraft

2019 – 2021 · Ankara, Türkiye

Delivered Android, iOS and web applications for enterprise clients, including private-distribution apps outside public stores. Built a Flutter platform for cloud file, email and message sharing with role-based authorization, and a fleet-tracking system with a Flutter client, React frontend and Java/Spring backend.

### IT Specialist | Alfa E-Ticaret Danışmanlık

2016 – 2019 · Ankara, Türkiye

Hardened Windows/Linux servers, rebuilt the company network infrastructure, led the infrastructure migration to the national e-invoice system, and shipped a suite of .NET e-commerce tracking applications.

### System & Network Engineer | Turkish Naval Forces

2013 – 2016 · Ankara, Türkiye

Operated Windows Server (Active Directory, Exchange, Hyper-V) and Linux estates (LDAP, DHCP, Postfix, file and cloud services), and designed Cisco switching/routing architecture and Linux firewall configurations. Built internal .NET tooling for network operations, including an authorization application that cut per-user network configuration changes from 15 minutes to under 1 minute.

## Education

- **BSc Computer Engineering | Karadeniz Technical University** — 2008 – 2013 · English-medium programme
- **BSc Business Administration | Anadolu University** — 2022 – 2025 · GPA 3.75 / 4.00
- **BSc Management Information Systems | Istanbul University** — 2024 – Present

## Certifications

- Building with the Claude API — Anthropic, 2026
- Introduction to Model Context Protocol — Anthropic, 2026
- Insider One AI Weekend Certification — Insider One, 2026
- AWS Cloud Quest: Cloud Practitioner — Amazon Web Services, 2026

## Languages

Turkish (native) · English (professional) · French (basic) · Arabic (basic)
