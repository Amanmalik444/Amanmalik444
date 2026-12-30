<!--
  VISA-READY TOGGLE (uncomment once notice/dues settle AND spouse visa is issued):
  Swap banner-dark.svg / banner-light.svg to banner-dark-uae-ready.svg / banner-light-uae-ready.svg
  and switch the commented Mode B badge + summary line below to live.
-->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg?v=3">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg?v=3">
  <img alt="Aman Malik - Full-Stack Systems &amp; Mobile Engineer" src="./assets/banner-dark.svg?v=3" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/amanmalik444/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-amanmalik444-0F172A?style=flat-square&logo=linkedin&logoColor=38BDF8"></a>
  <a href="https://mobile-web-party.mercer-party.workers.dev"><img alt="Live App Hunch" src="https://img.shields.io/badge/Live_App-Hunch-0F172A?style=flat-square&logo=cloudflare&logoColor=F59E0B"></a>
  <img alt="Target Locations" src="https://img.shields.io/badge/Target-Abu_Dhabi_%26_Dubai-0F172A?style=flat-square&logoColor=white">
  <!-- <img alt="UAE Work Ready" src="https://img.shields.io/badge/UAE_Work_Ready-Spouse_Visa_%2F_MoHRE-0F172A?style=flat-square&logoColor=34D399"> -->
  <!-- <img alt="UAE Status" src="https://img.shields.io/badge/UAE_Status-Relocating_to_Abu_Dhabi_(No_Sponsorship_Needed)-0F172A?style=flat-square&logoColor=34D399"> -->
</p>

3+ years building production HealthTech SaaS end to end: multi-tenant hospital platforms across 26 clinics, bare React Native white-label apps across 5 hospital brands, idempotent payment infrastructure, and real-time edge apps. Relocating from Bangalore to Abu Dhabi / Dubai (30-day notice).
<!-- Mode B swap (uncomment once spouse visa is issued):
3+ years building production HealthTech SaaS end to end: multi-tenant hospital platforms across 26 clinics, bare React Native white-label apps across 5 hospital brands, idempotent payment infrastructure, and real-time edge apps. Relocating directly to Abu Dhabi (zero employer visa sponsorship required).
-->

---

### Production Systems Built (Private Repos)

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>MetaImmune + HIRO</strong><br>
      <sub>React &middot; React Native &middot; TypeScript &middot; Node.js &middot; MongoDB</sub>
      <p><strong>Zero validation drift across web, Android, and iOS monitoring.</strong> Shared one TypeScript core (Zod schemas, design tokens, typed API client) powering web, live Google Play app, and Express/MongoDB API with rotating refresh tokens, RBAC, and tenant-scoped Mongoose guards.</p>
    </td>
    <td width="50%" valign="top">
      <strong>Super Admin Portal</strong><br>
      <sub>React &middot; TypeScript &middot; React Query &middot; Redis &middot; Razorpay</sub>
      <p><strong>26 clinics stay online during central control-plane outages.</strong> Pull-based local sync caches billing and entitlements per hospital; Razorpay webhooks execute exactly once via unique constraints and conditional updates. Built a 42-component TS design system to live billing in one week.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>TeleOPD (MetaHOS)</strong><br>
      <sub>React &middot; Redux &middot; Express &middot; MongoDB &middot; BullMQ</sub>
      <p><strong>Prevented duplicate clinical orders and cashier shift drift.</strong> Multi-module hospital platform (OPD queues, billing, labs, HR) using Idempotency-Key middleware (unique + TTL indexes), MFA and RSA-encrypted sign-in hardening, lockout/session controls, and append-only cashier shift reconciliation.</p>
    </td>
    <td width="50%" valign="top">
      <strong>MyCare &amp; Clinical Apps</strong><br>
      <sub>React Native (bare) &middot; TypeScript &middot; Redux Toolkit</sub>
      <p><strong>5 hospital brands from one React Native codebase (5K+ downloads).</strong> Migrated MyCare from Expo to bare React Native, rebuilt slot booking and payment flows, added per-tenant admin/ERP mode, and led Screening and Doctor app delivery with reviews and releases.</p>
    </td>
  </tr>
</table>

---

### Featured Public Engineering

<a href="https://github.com/Amanmalik444/hunch">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hunch-card-dark.svg?v=2">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hunch-card-light.svg?v=2">
    <img alt="Hunch - Multiplayer party game hub on Cloudflare Durable Objects" src="./assets/hunch-card-dark.svg?v=2" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://mobile-web-party.mercer-party.workers.dev"><b>Open Live App</b></a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/Amanmalik444/hunch"><b>Source Code</b></a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/Amanmalik444/hunch/blob/main/MASTER_BLUEPRINT.md"><b>Architecture &amp; Blueprint</b></a>
</p>

<!--
### Public Reference Implementations

Uncomment each row as the repository is published:

| Repository | Scope |
| :--- | :--- |
| **[healthtech-systems-patterns](https://github.com/Amanmalik444/healthtech-systems-patterns)** | Sanitized TypeScript implementations of idempotent API middleware, multi-tenant RBAC guards, and offline clinic sync specs. |
| **[clinical-triage-agent](https://github.com/Amanmalik444/clinical-triage-agent)** | Streaming TypeScript + MCP / tool-calling clinical intake and scheduling workflow with Zod guardrails and automated evals. |
-->

---

### Core Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Mobile** | ![React](https://img.shields.io/badge/React-1E293B?style=flat-square&logo=react&logoColor=38BDF8) ![TypeScript](https://img.shields.io/badge/TypeScript-1E293B?style=flat-square&logo=typescript&logoColor=38BDF8) ![Redux](https://img.shields.io/badge/Redux-1E293B?style=flat-square&logo=redux&logoColor=A78BFA) ![React Query](https://img.shields.io/badge/React_Query-1E293B?style=flat-square&logo=reactquery&logoColor=FB7185) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1E293B?style=flat-square&logo=tailwindcss&logoColor=38BDF8) ![React Native](https://img.shields.io/badge/React_Native-1E293B?style=flat-square&logo=react&logoColor=38BDF8) |
| **Backend & Edge** | ![Node.js](https://img.shields.io/badge/Node.js-1E293B?style=flat-square&logo=nodedotjs&logoColor=34D399) ![Express](https://img.shields.io/badge/Express-1E293B?style=flat-square&logo=express&logoColor=CBD5E1) ![Zod](https://img.shields.io/badge/Zod-1E293B?style=flat-square&logo=zod&logoColor=60A5FA) ![BullMQ](https://img.shields.io/badge/BullMQ-1E293B?style=flat-square&logo=redis&logoColor=F87171) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-1E293B?style=flat-square&logo=cloudflare&logoColor=F59E0B) ![WebSockets](https://img.shields.io/badge/WebSockets-1E293B?style=flat-square&logo=socketdotio&logoColor=CBD5E1) |
| **Data, Cloud & QA** | ![MongoDB](https://img.shields.io/badge/MongoDB-1E293B?style=flat-square&logo=mongodb&logoColor=34D399) ![Redis](https://img.shields.io/badge/Redis-1E293B?style=flat-square&logo=redis&logoColor=F87171) ![AWS S3](https://img.shields.io/badge/AWS_S3-1E293B?style=flat-square&logo=amazons3&logoColor=F59E0B) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1E293B?style=flat-square&logo=githubactions&logoColor=38BDF8) ![Vitest](https://img.shields.io/badge/Vitest-1E293B?style=flat-square&logo=vitest&logoColor=A3E635) ![Playwright](https://img.shields.io/badge/Playwright-1E293B?style=flat-square&logo=playwright&logoColor=34D399) |

---

<p align="center">
  <sub>Bangalore, India (Relocating to Abu Dhabi / Dubai) &nbsp;&middot;&nbsp; <a href="https://www.linkedin.com/in/amanmalik444/">LinkedIn</a><!-- &nbsp;&middot;&nbsp; <a href="mailto:amanmaliknhr@gmail.com">Email</a> --></sub>
</p>
<!-- Mode B footer (uncomment once spouse visa is issued):
<p align="center">
  <sub>Abu Dhabi / Dubai (No Visa Sponsorship Needed) &nbsp;&middot;&nbsp; <a href="https://www.linkedin.com/in/amanmalik444/">LinkedIn</a> &nbsp;&middot;&nbsp; <a href="mailto:amanmaliknhr@gmail.com">Email</a></sub>
</p>
-->
