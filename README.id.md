<p align="right">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <strong>Bahasa Indonesia</strong>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-id-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-id-light.svg" />
  <img src="./assets/header-id-dark.svg" alt="M. Maulana Hikam — Backend Systems Engineer" width="100%" />
</picture>

<br />

Saya merancang dan membangun sistem backend untuk kebutuhan enterprise dan instansi di Indonesia, mulai dari arsitektur database multi-tenant hingga layanan komputasi berat. Sebagian besar pekerjaan saya berada di repositori privat GitLab; berikut ringkasan anonim dari beberapa sistem yang saya kerjakan.

### Proyek & Arsitektur

**Platform ERP & WMS Holding Multi-Company**<br />
Sistem holding single-deployment untuk banyak entitas operasional dengan isolasi tenant tiga lapis: fail-closed application scope, composite foreign key, dan PostgreSQL `FORCE ROW LEVEL SECURITY` melalui role runtime non-bypass, dilengkapi guard reset state pada Octane serta laporan keuangan konsolidasi.<br />
*Laravel · Octane (FrankenPHP) · PostgreSQL · Vue 3 · Docker*

**AI Paint Visualizer & Pipeline Intrinsic Shading**<br />
Sistem visualisasi cat ruangan untuk klien Web (WebGL2 GLSL) dan Android Flutter (`ui.FragmentProgram`) melalui REST API terpadu serta worker asinkron Python FastAPI + Redis (Mask2Former, Depth-Anything-V2, Marigold intrinsic shading), dikemas dalam profil Docker GPU dan CPU.<br />
*Laravel · Python (FastAPI) · WebGL2 / GLSL · Vue 3 · PostgreSQL · Redis*

**Core Akademik & Auto-Scheduler Rust**<br />
Sistem manajemen operasional sekolah yang memadukan Laravel (Livewire, FrankenPHP, deploy Docker on-premise di balik Cloudflare Tunnel) dengan microservice Rust khusus untuk penjadwalan otomatis berbasis backtracking paralel dan optimasi bulk insert.<br />
*Laravel · Rust · Livewire · FrankenPHP · MySQL · Docker*

**Sistem Antrean Real-Time & Mobilitas Spasial**<br />
Platform antrean layanan publik dengan broadcast WebSocket dan orkestrasi background job, serta layanan pemetaan rute perkotaan berbasis engine OSRM dan GIS self-hosted.<br />
*Laravel Octane · Reverb · Horizon · OSRM / GIS · PostgreSQL*

### Tech Stack

| Area | Teknologi |
| :--- | :--- |
| **Backend** | PHP (Laravel, Octane / FrankenPHP, Livewire, Reverb) · Rust · Go · Python (FastAPI) |
| **Data & AI** | PostgreSQL (RLS, JSONB) · Redis · MySQL · AI Vision Pipelines · WebGL2 / GLSL |
| **Frontend** | TypeScript · Vue 3 · Tailwind CSS |
| **Infrastruktur** | Docker · Linux · Cloudflare Tunnel · Nginx · GitLab CI |

---

<sub>Kontak: <a href="mailto:maulanahikam363@gmail.com">maulanahikam363@gmail.com</a></sub>
