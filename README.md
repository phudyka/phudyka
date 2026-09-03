<div align="center">

# Paul Hudyka

**Web & mobile developer — AI automation**

<p align="center">
  <a href="https://phudyka.github.io">
    <img src="https://img.shields.io/badge/Site-phudyka.github.io-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://poolcenter.app">
    <img src="https://img.shields.io/badge/PoolCenter-poolcenter.app-0ea5e9?style=for-the-badge&logo=flutter&logoColor=white"/>
  </a>
  <a href="mailto:phudyka.dev@gmail.com">
    <img src="https://img.shields.io/badge/Hiring-phudyka.dev@gmail.com-1f6feb?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="mailto:contact.halfred@gmail.com">
    <img src="https://img.shields.io/badge/Halfred-contact.halfred@gmail.com-d1442f?style=for-the-badge&logo=maildotru&logoColor=white"/>
  </a>
</p>

<p align="center">
  <sub>
    Based in France (CET) · working 09:00–18:00 Paris time ·
    that is <b>00:00–09:00 US Pacific</b>, <b>03:00–12:00 US Eastern</b>,
    <b>17:00–02:00 Japan</b>, <b>18:00–03:00 Sydney</b><br/>
    If your team needs someone awake while it sleeps, that is the overlap.
  </sub>
</p>

---

# About

<table>
<tr>
<td width="50%" valign="top">

### 🤖 Halfred — local AI agents

Bespoke AI agents designed and deployed as close to the customer as possible:
assisted writing, business-process automation, use of the company's own data.

The install is deliberately local. The model runs on the customer's machines
under Ollama, with no outbound network path — a property of the installation,
demonstrable in the room. Where a remote API is still called for test
inference, network access is an allowlist of one domain, ahead of the move to
fully local inference. Pricing is computed by a deterministic script and never
by the model, which is what neutralises prompt injection.

First prospect: **ETS Maria**, a pool company trading since 1937. Quote issued,
agent built; the conversation is still going on.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,docker,linux,postgres&theme=dark" />
</p>

<p align="center">
  <a href="https://phudyka.github.io/halfred/">
    <img src="https://img.shields.io/badge/Offers_and_pricing-181717?style=for-the-badge&logo=readme&logoColor=white"/>
  </a>
</p>

</td>
<td width="50%" valign="top">

### 🏊 PoolCenter — B2B SaaS for pool professionals

Field-service application for professional pool maintenance: scheduling,
on-site data entry, water-quality alerts, PDF compliance reports, customer
portal, offline mode.

Phone, tablet and browser from a single Flutter codebase. **v0.2.0 — closed
beta on TestFlight and the Play Store closed track, 2026 season**, in
real-world use by pool professionals.

Continuous integration runs static analysis, Flutter and Deno test suites, SQL
tests, OSV software composition analysis, DAST and automated PostgreSQL backups
with restore testing.

Bug intake is automated end to end: the in-app report becomes a Jira ticket
with its screenshot, through a PostgreSQL trigger calling an Edge Function —
one channel for all three platforms, since Google Play has no TestFlight
equivalent.

<p align="center">
  <img src="https://skillicons.dev/icons?i=flutter,dart,supabase,postgres,vercel&theme=dark" />
</p>

<p align="center">
  <a href="https://phudyka.github.io/poolcenter/">
    <img src="https://img.shields.io/badge/The_product-181717?style=for-the-badge&logo=readme&logoColor=white"/>
  </a>
</p>

</td>
</tr>
</table>

---

# 💻 Tech stack

### Languages

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=c,cpp,js,ts,python,dart,php,swift,kotlin,html,css,bash&theme=dark" />
  </a>
</p>

### Frontend

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=react,nextjs,angular,flutter,react,redux,threejs,vite,webpack,tailwind&theme=dark" />
  </a>
</p>

### Backend & database

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=nodejs,express,django,deno,supabase,postgres,prisma&theme=dark" />
  </a>
</p>

### DevOps & cloud

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=docker,githubactions,nginx,prometheus,grafana,cloudflare,vercel,git&theme=dark" />
  </a>
</p>

### Tools

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=linux,ubuntu,vscode,vim&theme=dark" />
  </a>
</p>

<p align="center">
  <sub>
    No icon, and yet central:
    <b>n8n</b> · <b>Ollama</b> · <b>Supabase Edge Functions</b> ·
    <b>Codemagic</b> · <b>PostHog</b> · <b>socket.io</b> ·
    <b>Riverpod</b> · <b>Prisma</b> · <b>x86-64 assembly</b> ·
    <b>ECDSA</b> · <b>openEHR</b> · <b>FHIR</b>
  </sub>
</p>

---

# 🛠️ Work

**GPI France** — May to November 2025 · medical software vendor, blood supply
chain, customers include university hospitals and the armed forces.
On-premises deployments with no internet access.

- **KeyMaster** — software licence management: issuing, revoking and
  administering the whole customer catalogue, replacing a costly third-party
  product. **ECDSA over SHA-256** chosen to allow **offline authentication** —
  a hospital validates its licence with no network at all. `Django` `Angular`
  `PostgreSQL`
- **Remote Monitoring** — medical telemonitoring proof of concept: in-ear
  sensor, real-time multi-patient supervision, JSON streams translated into the
  openEHR and FHIR standards. Delivered in under a month. `n8n` `Python` `RAG`
  `openEHR` `FHIR` `IoT`
- **Two internal workshops delivered**: pipeline automation with n8n, and
  licence generation with KeyMaster, October 2025.

Django, Angular and n8n were all new to me on arrival. All three shipped.

---

# 🚀 Projects — École 42

<table>
<tr>
<td width="50%">

### 🎮 ft_transcendence

<a href="https://github.com/phudyka/ft_transcendence">
  <img src="https://github.com/phudyka/ft_transcendence/blob/main/ft_transcendence.png" width="100%" alt="Transcendence"/>
</a>

**Multiplayer Pong on a microservice architecture** • Django + Node services
behind Nginx • socket.io • Three.js • Prometheus, Grafana, Alertmanager

<p align="center">
  <img src="https://skillicons.dev/icons?i=django,nodejs,threejs,nginx,grafana,postgres&theme=dark" />
</p>

<p align="center">
  <a href="https://github.com/phudyka/ft_transcendence">
    <img src="https://img.shields.io/badge/View_code-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

</td>
<td width="50%">

### 💬 ft_irc

<a href="https://github.com/phudyka/ft_irc">
  <img src="https://github.com/phudyka/ft_irc/blob/main/ft_irc.png" width="100%" alt="IRC Server"/>
</a>

**IRC server, RFC 1459** • Channel management • Real-time messaging

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp&theme=dark" />
</p>

<p align="center">
  <a href="https://github.com/phudyka/ft_irc">
    <img src="https://img.shields.io/badge/View_code-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

</td>
</tr>

<tr>
<td width="50%">

### 🎯 cub3D

<a href="https://github.com/phudyka/cub3d">
  <img src="https://github.com/phudyka/cub3d/blob/main/cub3d.png" width="100%" alt="Cub3D"/>
</a>

**Raycasting engine** • Wolfenstein-inspired • Weapons & doors

<p align="center">
  <img src="https://skillicons.dev/icons?i=c&theme=dark" />
</p>

<p align="center">
  <a href="https://github.com/phudyka/cub3d">
    <img src="https://img.shields.io/badge/View_code-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

</td>
<td width="50%">

### 🐚 minishell

<a href="https://github.com/phudyka/minishell">
  <img src="https://github.com/phudyka/minishell/blob/main/minishell.png" width="100%" alt="Minishell"/>
</a>

**Unix shell in C** • Pipes & redirections • Environment variables

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,bash&theme=dark" />
</p>

<p align="center">
  <a href="https://github.com/phudyka/minishell">
    <img src="https://img.shields.io/badge/View_code-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

</td>
</tr>
</table>

<p align="center">
  <sub>
    Common core completed · level 14.25 · 49 of 66 projects validated ·
    Exam Rank 04, 05 and 06 all passed at 100/100
  </sub>
</p>

---

**Open to fully remote roles, worldwide.**
[phudyka.github.io](https://phudyka.github.io) ·
[phudyka.dev@gmail.com](mailto:phudyka.dev@gmail.com)

</div>
