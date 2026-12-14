<p align="right">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.id.md">Bahasa Indonesia</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-en-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-en-light.svg" />
  <img src="./assets/header-en-dark.svg" alt="M. Maulana Hikam — Backend Systems Engineer" width="100%" />
</picture>

<br />

I design and build backend systems for enterprise and institutional teams in Indonesia, from multi-tenant databases to compute-heavy services. Most of my work lives in private GitLab repositories; below are anonymized notes on a few systems I've built.

### Selected Work

**Multi-Company Holding ERP & Warehouse Platform**<br />
Single-deployment holding platform serving multiple operating entities with three-layer tenant isolation: fail-closed application scopes, composite foreign keys, and PostgreSQL `FORCE ROW LEVEL SECURITY` enforced via a dedicated non-bypass runtime role, paired with Octane state-reset guards and consolidated financial reporting.<br />
*Laravel · Octane (FrankenPHP) · PostgreSQL · Vue 3 · Docker*

**AI Paint Visualizer & Intrinsic Shading Pipeline**<br />
Room recoloring system serving Web (WebGL2 GLSL) and Android Flutter (`ui.FragmentProgram`) clients through a unified REST API and an asynchronous Python FastAPI + Redis worker (Mask2Former, Depth-Anything-V2, Marigold intrinsic shading), packaged with dual GPU and CPU Docker profiles.<br />
*Laravel · Python (FastAPI) · WebGL2 / GLSL · Vue 3 · PostgreSQL · Redis*

**Academic Operations Core & Rust Auto-Scheduler**<br />
School management platforms combining Laravel (Livewire, FrankenPHP, on-premise Docker behind Cloudflare Tunnel) with a dedicated Rust microservice for parallel backtracking timetable generation and bulk-insert persistence.<br />
*Laravel · Rust · Livewire · FrankenPHP · MySQL · Docker*

**Real-Time Queue & Spatial Mobility Systems**<br />
Public-service queue platforms with WebSocket broadcasting and background job orchestration, alongside urban routing services running on self-hosted OSRM and GIS engines.<br />
*Laravel Octane · Reverb · Horizon · OSRM / GIS · PostgreSQL*

### Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Backend** | PHP (Laravel, Octane / FrankenPHP, Livewire, Reverb) · Rust · Go · Python (FastAPI) |
| **Data & AI** | PostgreSQL (RLS, JSONB) · Redis · MySQL · AI Vision Pipelines · WebGL2 / GLSL |
| **Frontend** | TypeScript · Vue 3 · Tailwind CSS |
| **Infrastructure** | Docker · Linux · Cloudflare Tunnel · Nginx · GitLab CI |

---

<sub>Contact: <a href="mailto:maulanahikam363@gmail.com">maulanahikam363@gmail.com</a></sub>
