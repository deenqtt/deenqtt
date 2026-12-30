<!--
  GitHub Profile (deenqtt/deenqtt) — Visual System synced with dedenportofolio.my.id
  Monochrome editorial hierarchy · Signal Gateway brand mark · Adaptive Dark & Light SVGs
-->

<p align="center">
  <a href="https://dedenportofolio.my.id">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Deden Hidayat — IoT Developer" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=13&duration=3200&pause=1200&color=A1A1AA&center=true&vCenter=true&width=760&height=26&lines=Building+multi-protocol+Industrial+IoT+platforms;Shipping+GitOps+OTA+for+ARM64+edge+fleets;Crafting+native+Rust+%26+real-time+developer+tools" />
    <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=13&duration=3200&pause=1200&color=52525B&center=true&vCenter=true&width=760&height=26&lines=Building+multi-protocol+Industrial+IoT+platforms;Shipping+GitOps+OTA+for+ARM64+edge+fleets;Crafting+native+Rust+%26+real-time+developer+tools" />
    <img alt="IoT Developer — Industrial IoT Platforms, GitOps OTA & Native Tools" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=13&duration=3200&pause=1200&color=A1A1AA&center=true&vCenter=true&width=760&height=26&lines=Building+multi-protocol+Industrial+IoT+platforms;Shipping+GitOps+OTA+for+ARM64+edge+fleets;Crafting+native+Rust+%26+real-time+developer+tools" />
  </picture>
</p>

<p align="center">
  <a href="https://dedenportofolio.my.id"><img alt="Portfolio" src="https://img.shields.io/badge/dedenportofolio.my.id-09090B?style=for-the-badge" /></a>
  <a href="https://smartrack-software.vercel.app/"><img alt="Live SMARTRACK Demo" src="https://img.shields.io/badge/Live_Demo-18181B?style=for-the-badge" /></a>
  <a href="https://www.linkedin.com/in/deden-hidayat-a0b08524a/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-18181B?style=for-the-badge" /></a>
  <a href="mailto:dedenh842@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-18181B?style=for-the-badge" /></a>
</p>

<br />

**IoT Developer** building industrial telemetry platforms, multi-protocol edge middleware, and GitOps OTA fleets across ARM64 Linux, Rust, and modern web stacks. Shipping production DCIM, 11-protocol gateways, and real-time operator consoles at **PT GSPE** — including on-site BMS Protocol OUT integration.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
    <img alt="Field Layer to Operator UI — Industrial IoT Software Architecture" src="./assets/architecture-dark.svg" width="100%" />
  </picture>
</p>

<br />

---

<sub><code>01 / PRODUCTION SYSTEMS</code></sub>

### Industrial IoT & Platforms

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>SMARTRACK — DCIM Platform</strong><br />
      <sub>Core Contributor · <a href="https://smartrack-software.vercel.app/">Live Demo ↗</a> · <a href="https://github.com/deenqtt/smartrack-software">GitHub ↗</a></sub><br /><br />
      Real-time data-center monitoring, 3D rack HMI, rPDU metering, and on-site BMS Protocol OUT integration.<br /><br />
      <code>Next.js</code> <code>TypeScript</code> <code>MQTT</code> <code>Modbus / BACnet</code> <code>Docker ARM64</code>
    </td>
    <td width="50%" valign="top">
      <strong>NexaBrick-Node — 11-Protocol Edge Gateway</strong><br />
      <sub>Primary Contributor · Production · Private</sub><br /><br />
      ARM64 Linux gateway serving 11 concurrent industrial protocols from one unified MQTT bus with WireGuard VPN.<br /><br />
      <code>Python</code> <code>C</code> <code>MQTT</code> <code>systemd</code> <code>OPC-UA / PROFINET</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>NexaBrick OTA Central — Fleet Control Plane</strong><br />
      <sub>Solo Author · Production · Private</sub><br /><br />
      Pull-based GitOps OTA platform with immutable GHCR digests, <code>10→50→100%</code> canary waves, and auto-rollback.<br /><br />
      <code>Next.js</code> <code>PostgreSQL</code> <code>Prisma</code> <code>Docker</code> <code>GHCR</code>
    </td>
    <td width="50%" valign="top">
      <strong>IOTBomlist-v2 — Hardware PLM &amp; 2D/3D CAD</strong><br />
      <sub>Primary Contributor · Production · Private</sub><br /><br />
      Manufacturing PLM unifying BOM shortage analytics, interactive 2D Gerber/iBOM, and 3D STEP inspection.<br /><br />
      <code>Hono</code> <code>Next.js</code> <code>Three.js</code> <code>PostgreSQL</code> <code>occt-import-js</code>
    </td>
  </tr>
</table>

<br />

---

<sub><code>02 / OPEN SOURCE &amp; DEVELOPER TOOLS</code></sub>

### Public Releases &amp; Side Lab

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/deenqtt/mote">Mote</a> — Native MQTT Workbench</strong><br />
      <sub>Open Source · <a href="https://github.com/deenqtt/mote/releases/latest">v0.2.1 Releases ↗</a> · SLSA v1</sub><br /><br />
      Ultra-lightweight desktop MQTT client replacing Electron bloat — <code>3.9 MB</code> .deb, <code>166 ms</code> startup, <code>10k msg/s</code> sustained, live topic tree, JSON diff, sparklines &amp; <code>0 B</code> default disk bloat.<br /><br />
      <code>Rust</code> <code>Tauri v2</code> <code>Svelte 5</code> <code>MQTT v5</code> <code>SQLite WAL</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/deenqtt/edgenote">EdgeNote</a> — Floating Edge Scratchpad</strong><br />
      <sub>Open Source · <a href="https://github.com/deenqtt/edgenote/releases/latest">Releases ↗</a> · Linux / Win / macOS</sub><br /><br />
      Minimalist edge-docked multi-note scratchpad with protruding binder tabs &amp; atomic auto-save — native GNOME Shell 46–48 extension + <code>5.4 MB</code> Rust <code>iced</code> desktop app (<code>11 MB</code> idle RAM, 100% offline).<br /><br />
      <code>Rust</code> <code>iced</code> <code>GNOME GJS</code> <code>Wayland</code> <code>SLSA v1</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/deenqtt/ros2-software-amr">ROS 2 AMR Fleet Control</a></strong><br />
      <sub>Open Source · Multi-Arch Docker</sub><br /><br />
      Multi-robot ROS 2 Jazzy fleet console with Nav2 costmap zone editor, FIFO station locking, RBAC rosbridge relay, and GPU-accelerated PySide6 touchscreen kiosk.<br /><br />
      <code>ROS 2 Jazzy</code> <code>Vue 3</code> <code>FastAPI</code> <code>TypeScript</code> <code>PySide6</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/deenqtt/hardware-pcb-design">hardware-pcb-design</a> — KiCad 10 Agent Skill</strong><br />
      <sub>Open Source · AI Coding Agent Skill</sub><br /><br />
      Structured 7-phase KiCad 10 PCB design workflow &amp; Python <code>pcbnew</code> automation toolkit for AI agents — physics calculator, pin-map verifier, automated A–E placement variants &amp; board diffing.<br /><br />
      <code>Python</code> <code>KiCad 10</code> <code>pcbnew</code> <code>Shapely</code> <code>Agent Skill</code>
    </td>
  </tr>
</table>

<sub>Personal hardware builds: <a href="https://github.com/deenqtt/usbc-pd-smart-psu"><strong>usbc-pd-smart-psu</strong></a> (60W USB-C PD smart bench supply · CERN-OHL-S-2.0) · <a href="https://github.com/deenqtt/esp32-industrial-edge-node"><strong>esp32-industrial-edge-node</strong></a> (2.5 kVrms isolated RS-485/DI/DO controller)</sub>

<br />

---

<sub><code>03 / TECHNICAL STACK</code></sub>

### Core Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,nextjs,react,vue,svelte,tailwind,nodejs,py,rust,tauri,fastapi,postgres,prisma,docker,linux,threejs&perline=8&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts,nextjs,react,vue,svelte,tailwind,nodejs,py,rust,tauri,fastapi,postgres,prisma,docker,linux,threejs&perline=8&theme=light" />
    <img alt="TypeScript, Next.js, React, Vue, Svelte, Tailwind, Node.js, Python, Rust, Tauri, FastAPI, PostgreSQL, Prisma, Docker, Linux, Three.js" src="https://skillicons.dev/icons?i=ts,nextjs,react,vue,svelte,tailwind,nodejs,py,rust,tauri,fastapi,postgres,prisma,docker,linux,threejs&perline=8&theme=dark" />
  </picture>
</p>

<p align="center">
  <code>MQTT · Modbus RTU/TCP · BACnet · SNMPv3 · OPC-UA · PROFINET · GOOSE · IEC-104 · OCPP · Sparkplug B</code>
</p>

<br />

---

<sub><code>04 / NOW &amp; ACTIVITY</code></sub>

### Currently

- **Work (PT GSPE):** Shipping Industrial IoT gateways, SMARTRACK DCIM platforms, GitOps OTA fleet tooling, and on-site BMS Protocol OUT integrations.
- **Open Source:** Maintaining **Mote** (Rust/Tauri MQTT workbench), **EdgeNote** (GNOME/Rust scratchpad), and **hardware-pcb-design** (KiCad 10 agent skill).
- **Education:** B.Sc. Informatics Engineering at **Universitas Dian Nusantara (UNDIRA)** (Sept 2026 – Expected 2030) · Industrial Electronics, **SMK Negeri Jawa Tengah** (2020–2023).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/deenqtt/deenqtt/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/deenqtt/deenqtt/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/deenqtt/deenqtt/output/github-contribution-grid-snake-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=deenqtt&show_icons=true&hide_border=true&bg_color=00000000&title_color=F5F5F7&text_color=A1A1AA&icon_color=22C55E&count_private=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=deenqtt&show_icons=true&hide_border=true&bg_color=00000000&title_color=09090B&text_color=52525B&icon_color=16A34A&count_private=true" />
    <img alt="Deden Hidayat's GitHub Stats" height="148" src="https://github-readme-stats.vercel.app/api?username=deenqtt&show_icons=true&hide_border=true&bg_color=00000000&title_color=F5F5F7&text_color=A1A1AA&icon_color=22C55E&count_private=true" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=deenqtt&layout=compact&hide_border=true&bg_color=00000000&title_color=F5F5F7&text_color=A1A1AA&langs_count=6" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=deenqtt&layout=compact&hide_border=true&bg_color=00000000&title_color=09090B&text_color=52525B&langs_count=6" />
    <img alt="Top Languages" height="148" src="https://github-readme-stats.vercel.app/api/top-langs/?username=deenqtt&layout=compact&hide_border=true&bg_color=00000000&title_color=F5F5F7&text_color=A1A1AA&langs_count=6" />
  </picture>
</p>

<br />

<p align="center">
  <a href="https://dedenportofolio.my.id">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/logo-light.svg" />
      <img alt="Signal Gateway Mark" src="./assets/logo-dark.svg" width="22" height="22" />
    </picture>
  </a><br />
  <sub>Open to Industrial IoT, Edge Platform &amp; Full-Stack Web engineering roles — <a href="https://dedenportofolio.my.id">dedenportofolio.my.id</a> · <a href="mailto:dedenh842@gmail.com">dedenh842@gmail.com</a></sub>
</p>
