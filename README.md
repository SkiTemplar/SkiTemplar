<h1 align="center">Rodrigo Fernández Carnicer</h1>

<p align="center">
  <b>Software Engineering · Game Development · Real-time Graphics · AI tooling</b><br>
  Everything below is built end to end and shown running.
</p>

<p align="center">
  <a href="https://rodrigofernandezcarnicer.com/"><img src="https://img.shields.io/badge/Portfolio-rodrigofernandezcarnicer.com-111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/rodrigo-fern%C3%A1ndez-carnicer-671b02274/"><img src="https://img.shields.io/badge/LinkedIn-Rodrigo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

<p align="center">
  <img src="assets/sessions.webp" width="24%" alt="ULTRON Sessions">
  <img src="assets/control-center.webp" width="24%" alt="ULTRON Control Center">
  <img src="assets/terrain.webp" width="24%" alt="Procedural terrain">
  <img src="assets/fractals.webp" width="24%" alt="Real-time fractals">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,opengl,unreal,unity,cs,rust,tauri,react,ts,nextjs,python,kotlin,androidstudio,supabase&perline=14" alt="Stack">
</p>

---

## 🤖 ULTRON Sessions

<table>
<tr>
<td width="58%"><img src="assets/sessions.webp" alt="ULTRON Sessions handing work over"></td>
<td>

Several Claude Code sessions in one window. When Claude hits its usage limit, **the work is handed to Codex or Gemini and comes back at reset**.

`Tauri 2` `React 19` `Rust`

[▶ Watch it on the portfolio](https://rodrigofernandezcarnicer.com/sessions/)

</td>
</tr>
</table>

<p align="center">
  <img src="assets/shots/sessions-workflow.webp" width="40%" alt="Workflow view">
  <img src="assets/shots/sessions-permiso.webp" width="40%" alt="Permission card">
</p>

## 🧠 ULTRON Control Center

<table>
<tr>
<td>

A desktop cockpit around Claude Code: dashboard, **per-project kanban and session log**, a library of skills and agents, **delegation to other engines** and **local memory on SQLite + FTS5**.

`Tauri 2` `React 19` `Rust` `SQLite`

[📦 Repository](https://github.com/SkiTemplar/ultron-control-center) · [▶ Demo](https://rodrigofernandezcarnicer.com/control-center/)

</td>
<td width="58%"><img src="assets/control-center.webp" alt="ULTRON Control Center dashboard"></td>
</tr>
</table>

<p align="center">
  <img src="assets/shots/cc-tablero.webp" width="40%" alt="Kanban board">
  <img src="assets/shots/cc-delegacion.webp" width="40%" alt="Delegation chain">
</p>

## 📱 PupusPhone

Hands-free voice assistant that lets **Claude control an Android phone** like a phone call: open apps, queue songs, read and reply to messages, navigate. An `AccessibilityService` exposes the screen, an **MCP server** turns it into tools, and a voice bridge keeps one Claude Code process talking to you — from a PC over Tailscale or entirely on the phone with Termux.

`Kotlin` `Android` `MCP` `Node.js` `Claude Code`

<p align="center"><img src="assets/pupusphone.webp" alt="PupusPhone: conversation, floating bubble and car mode"></p>
<p align="center"><sub>Illustrative mockups of the app in use.</sub> · <a href="https://github.com/SkiTemplar/PupusPhone">📦 Repository</a> · <a href="https://rodrigofernandezcarnicer.com/pupusphone/">▶ Watch it on the portfolio</a></p>

## 🏝️ Procedural Terrain

<table>
<tr>
<td width="58%"><img src="assets/terrain.webp" alt="Orbit around the procedural island"></td>
<td>

A **10 × 10 km island grown from a single seed**: tectonic uplift, stream-power erosion and D8 rivers carve the landscape, then you walk or fly it in real time.

`C++20` `OpenGL 4.6` `GLSL`

[▶ Watch it on the portfolio](https://rodrigofernandezcarnicer.com/procedural-terrain/)

</td>
</tr>
</table>

<p align="center">
  <img src="assets/shots/terrain-isla.webp" width="32%" alt="South island">
  <img src="assets/shots/terrain-pico.webp" width="32%" alt="East peak">
  <img src="assets/shots/terrain-orilla.webp" width="32%" alt="Turquoise shore">
</p>

## 🌀 Real-time Fractals

<table>
<tr>
<td>

Raymarched **fractal worlds you fly through** — Mandelbulb, Romanescu, crystal cathedrals, void temples — plus an **endless Menger sponge in Unreal Engine 5.6**.

`GLSL` `OpenGL` `Unreal Engine 5.6`

[▶ Watch it on the portfolio](https://rodrigofernandezcarnicer.com/#fractals)

</td>
<td width="58%"><img src="assets/menger-ue5.webp" alt="Infinite Menger sponge in UE5"></td>
</tr>
</table>

<p align="center">
  <img src="assets/shots/fr-crystal.webp" width="24%" alt="Crystal cathedral">
  <img src="assets/shots/fr-cosmic.webp" width="24%" alt="Cosmic fractal">
  <img src="assets/shots/fr-romanescu.webp" width="24%" alt="Romanescu">
  <img src="assets/shots/fr-void.webp" width="24%" alt="Void temples">
</p>

## 🕳️ BlackHole

<table>
<tr>
<td width="58%"><img src="assets/blackhole.webp" alt="Falling towards a black hole: the sky bends into rings around its bright disk"></td>
<td>

A **spinning (Kerr) black hole** in real time: every pixel follows its ray of light back through curved spacetime on the GPU. The shadow it draws matches the analytic edge to **under 1 px** at the three spins tested.

`Unreal Engine 5.6` `C++20` `HLSL`

[📦 Repository](https://github.com/SkiTemplar/blackhole) · [▶ Watch it on the portfolio](https://rodrigofernandezcarnicer.com/#blackhole)

</td>
</tr>
</table>

<p align="center">
  <img src="assets/shots/bh-m87.webp" width="32%" alt="Simulated M87*, translucent gas">
  <img src="assets/shots/bh-eht.webp" width="32%" alt="Simulated M87* blurred down to the resolution of the Event Horizon Telescope">
  <img src="assets/shots/bh-no-disk.webp" width="32%" alt="Black hole without a disk">
</p>
<p align="center"><sub>Simulations, not telescope photographs; the gas parameters were chosen to match the ring sizes the EHT measured. Sky: NASA/Goddard Space Flight Center Scientific Visualization Studio, Gaia DR2 (ESA/Gaia/DPAC). Stars: Hipparcos (ESA, 1997).</sub></p>

## 🚪 LiminalPortals

<table>
<tr>
<td width="58%"><img src="assets/liminal.webp" alt="Crossing a portal into a jungle"></td>
<td>

A hallway with **four doors that open onto other worlds**, rendered live through the portal and crossed **without a cut**.

`Unreal Engine 5.6` `C++`

[▶ Watch it on the portfolio](https://rodrigofernandezcarnicer.com/#liminal)

</td>
</tr>
</table>

<p align="center">
  <img src="assets/shots/liminal-hall.webp" width="40%" alt="Hallway">
  <img src="assets/shots/liminal-desert.webp" width="40%" alt="Desert door">
</p>

## 📸 Auto Album Maker

<table>
<tr>
<td>

Turns **a folder of trip photos into a finished square photo album** as a PDF: scores the batch, drops near-duplicates and bad shots, and lays out the pages.

`Tauri` `Rust` `Python` `OpenCV` `CLIP`

</td>
<td width="58%"><img src="assets/album.webp" alt="Album pages generated from trip photos"></td>
</tr>
</table>

<p align="center">
  <img src="assets/shots/album-grid.webp" width="40%" alt="Choosing photos">
  <img src="assets/shots/album-dupes.webp" width="40%" alt="Near-duplicate detection">
</p>

## 🟤 Marble Glide

<table>
<tr>
<td width="30%" align="center"><img src="assets/marble.webp" alt="Marble Glide gameplay"></td>
<td>

A sliding-marble puzzle for Android with **1,570 generated, solved and graded levels**.

`Unity 6` `C#`

<p>
  <img src="assets/shots/marble-nivel.webp" width="31%" alt="Level 75">
  <img src="assets/shots/marble-mapa.webp" width="31%" alt="Chapter map">
  <img src="assets/shots/marble-capitulos.webp" width="31%" alt="Chapters">
</p>

[▶ Watch it on the portfolio](https://rodrigofernandezcarnicer.com/#marble)

</td>
</tr>
</table>

## 🧺 Laundry Club

<table>
<tr>
<td width="58%"><a href="https://www.laundryclub.es"><img src="assets/shots/laundry-hero.webp" alt="Laundry Club website"></a></td>
<td>

The **live website of a dry cleaner** in San Sebastián de los Reyes (Madrid), with an admin panel for the owners.

`Next.js 16` `React 19` `TypeScript` `Supabase` `Vercel`

[🌐 laundryclub.es](https://www.laundryclub.es)

</td>
</tr>
</table>

---

<p align="center">
  <a href="https://rodrigofernandezcarnicer.com/"><b>See every project running on the portfolio →</b></a>
</p>
