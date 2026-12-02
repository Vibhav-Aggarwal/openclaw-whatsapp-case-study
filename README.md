# OpenClaw Deployment Case Study: WhatsApp-Native Agentic LLM Operations

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24738563.svg)](https://doi.org/10.5281/zenodo.24738563)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--7686--7119-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-7686-7119)

Companion repository for the paper:

> Aggarwal, V. (2026). *WhatsApp-Native Agentic LLM Operations for Small Businesses: A Three-Instance Production Case Study of the Open-Source OpenClaw Gateway* (v2). Zenodo. https://doi.org/10.5281/zenodo.24738563

> **Attribution:** OpenClaw is an open-source (MIT) agent gateway created by Peter Steinberger and its contributors: https://github.com/openclaw/openclaw. I did not write OpenClaw. This repository and the paper document how I deployed, configured and operated it in production, and the integration built around it. (Version 1 of the paper, doi:10.5281/zenodo.19679449, could be read as presenting OpenClaw as my own system; version 2 corrects that.)

---

## What this repository covers

A production deployment of [OpenClaw](https://github.com/openclaw/openclaw) that uses WhatsApp as the primary interface, treating it as the operating system for Indian small-business operations rather than a secondary notification channel.

**Three production instances for two businesses, as documented in the paper:**
- Herbilé (D2C Ayurvedic brand operations)
- Genauto Gasket (AI-assisted manufacturing operations, office and factory)

**Deployment architecture around the gateway:**
- WhatsApp (via wwebjs/Baileys) as the primary UI
- Mem0 for persistent cross-session memory
- Qdrant for semantic vector search
- Ollama for local inference (privacy-first)
- Pluggable cloud LLM fallback (Claude/GPT-4)

---

## Paper

**Full title**: WhatsApp-Native Agentic LLM Operations for Small Businesses: A Three-Instance Production Case Study of the Open-Source OpenClaw Gateway

**DOI**: v2 [10.5281/zenodo.24738563](https://doi.org/10.5281/zenodo.24738563) (current) · v1 [10.5281/zenodo.19679449](https://doi.org/10.5281/zenodo.19679449) · all versions [10.5281/zenodo.19679448](https://doi.org/10.5281/zenodo.19679448)

**Published**: v1 21 April 2026, v2 2 December 2026 (attribution correction) on Zenodo (CC BY 4.0)

**Cite this work:**
```bibtex
@misc{aggarwal2026openclaw,
  title     = {{WhatsApp}-Native Agentic {LLM} Operations for Small Businesses:
               A Three-Instance Production Case Study of the
               Open-Source {OpenClaw} Gateway},
  author    = {Aggarwal, Vibhav},
  year      = {2026},
  month     = {12},
  version   = {v2},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24738563},
  url       = {https://doi.org/10.5281/zenodo.24738563}
}
```

---

## Repository Contents

This is a **companion repository** containing:
- `architecture/` — System topology diagrams (Mermaid)
- `docs/` — Deployment patterns and configuration templates
- `examples/` — Sanitized example prompts and agent configurations

> Note: OpenClaw's own source code is open source and maintained upstream at https://github.com/openclaw/openclaw (MIT licence). Client-specific production configuration is private. This repo contains the reference architecture and non-sensitive configuration patterns described in the paper.

---

## Related Projects

- [Lala Net](https://github.com/Vibhav-Aggarwal/lala-net-public) — Sovereign compute infrastructure (see *Zero-Cost Sovereign Computing* paper)
- [ARES](https://github.com/Vibhav-Aggarwal/ARES) — Distributed WiFi security assessment (see *Signal-Optimized Device Selection* paper)
- [Athena](https://github.com/Vibhav-Aggarwal/Athena) — Drug intelligence knowledge graph

---

## Author

**Vibhav Aggarwal**
Independent Researcher & Health-Tech Entrepreneur, Gurugram, India
ORCID: [0009-0000-7686-7119](https://orcid.org/0009-0000-7686-7119)
