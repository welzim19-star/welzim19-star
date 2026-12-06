<div align="right">
  <strong>English</strong> | <a href="README.pt-BR.md">Português</a>
</div>

<div align="center">
  <img src="assets/banner.svg" alt="Wel - Systems &amp; Low-Level Software Engineer" width="100%" />
  <br/><br/>
  <a href="https://github.com/welzim19-star">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1200&color=00FF66&center=true&vCenter=true&width=750&lines=Android+%26+Systems+Engineer:+Jetpack+Compose+to+NDK+r26;C%2B%2B20+%2F+JNI+%E2%80%A2+Clean+Architecture+%E2%80%A2+MVI%2FMVVM;Hardware-accelerated+streaming+(MediaCodec);Fail-Secure+Architectures+%E2%80%A2+DevSecOps" alt="Typing SVG" />
  </a>
  <br/><br/>
  <p>
    <a href="https://github.com/welzim19-star"><img src="https://img.shields.io/badge/GitHub-welzim19--star-black?logo=github" alt="GitHub"></a>
    <a href="https://github.com/PW-SYSTEM"><img src="https://img.shields.io/badge/Organization-PW--SYSTEM-0969da?logo=github" alt="Organization"></a>
    <img src="https://img.shields.io/badge/Focus-Android%20%26%20Systems%20%7C%20Compose%20%26%20NDK%20r26-brightgreen" alt="Focus">
    <img src="https://komarev.com/ghpvc/?username=welzim19-star&label=RADAR+VIEWS&color=00ff66&style=flat-square" alt="Radar Views">
    <img src="https://img.shields.io/badge/Location-Brazil-blue" alt="Location">
  </p>
</div>

---

### 🛡️ Engineering Philosophy & Core Pillars

I engineer resilient software with a strong focus on defensive programming, hardware acceleration, and security-first design.

* **Galvanic Decoupling & Isolation:** Strict separation between untrusted public boundaries and internal execution logic, preventing systemic cascading failures.
* **Fail-Secure & Fail-Closed Defaults:** Every assertion, boundary anomaly, or cryptographic validation failure drops operations immediately without leaking execution footprints.
* **Hardware-First Performance:** Bypassing abstraction overhead through zero-copy buffers, JNI bridges, GPU encoding (`MediaCodec`), and kernel-level direct memory mapping.
* **Deterministic Concurrency:** Event-driven async pipelines, non-blocking asynchronous I/O, and thread-isolated execution loops designed for deterministic throughput.

---

### 🛠️ Technical Competency Matrix

| Domain | Core Technologies & Tooling | Architectural Patterns |
| :--- | :--- | :--- |
| **Modern Android (High-Level)** | Kotlin (Coroutines, StateFlow), Jetpack Compose, Android 14 (API 34), Hilt (DI), Room, Retrofit, WorkManager, Scoped Storage (SAF) | Clean Architecture, MVI / MVVM, Reactive State Streams, Offline-First Sync |
| **Native & Low-Level Systems** | C++20, Android NDK (r26b), JNI (Java Native Interface), MediaCodec (GPU H.264), OpenGL ES 3.0, POSIX, `mmap`, MinHook x64 | Zero-Copy Direct Framebuffers, Low-latency streaming, Memory-Mapped FAT FS, Native ABIs |
| **Security & DevSecOps** | Automated CI/CD (GitHub Actions), KMS Envelope Encryption, AES-256-GCM, HMAC, Bandit SAST, Ruff, Pytest | Zero-Trust Gates, Fail-Secure Defaults, Cryptographic Ledgers (SHA-256 Chained) |
| **Backend & Distributed** | Python 3.12+ (FastAPI, Asyncio), Node.js (ESM), WebSockets (Socket.io), RESTful APIs | Event-Driven Microservices, Token-Bucket Rate Limiting, ABAC Governance |
| **Storage & Persistence** | SQLite (WAL Mode), PostgreSQL, Redis, In-Memory Ring Buffers | ACID Atomic Journaling, Idempotent Event Reconciliation, High-Throughput I/O |
| **Cross-Platform & Hybrid** | React 18, TypeScript, Tailwind CSS, Tauri, Capacitor | Galvanic UI/Engine Decoupling, Headless WebView Interop |

---

### 🚀 Public Architectural Showcase

Here is a curated selection of open-source architectures demonstrating core engineering competencies:

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/welzim19-star/zero-ping-mirror">⚡ ZeroPingMirror</a></h4>
      <p><em>Ultra-Low-Latency Android Screen Mirroring & Telemetry Engine.</em></p>
      <ul>
        <li>Kotlin 1.9+, Android 14 (API 34), MediaCodec, WebSockets</li>
        <li>Hardware-accelerated 1080p60 H.264 encoding directly on GPU</li>
        <li>Low-latency transmission over local networks</li>
        <li>Zero-copy screen capture via OS <code>MediaProjection</code></li>
      </ul>
      <p>
        <a href="https://github.com/welzim19-star/zero-ping-mirror/releases/latest"><img src="https://img.shields.io/badge/Release-APK%20Download-brightgreen?logo=android" alt="APK"></a>
        <a href="https://github.com/welzim19-star/zero-ping-mirror/actions/workflows/build-apk.yml"><img src="https://github.com/welzim19-star/zero-ping-mirror/actions/workflows/build-apk.yml/badge.svg" alt="CI"></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/welzim19-star/pw-gestao-predial-showcase">🏗️ PW Gestão Predial</a></h4>
      <p><em>Multi-Site Facilities Maintenance, Field Inventory &amp; Offline-First Android Showcase.</em></p>
      <ul>
        <li>FastAPI + PostgreSQL/SQLite backend paired with Kotlin + Jetpack Compose APK</li>
        <li>Layered galvanic isolation: strict RBAC, atomic quotas &amp; immutable <code>AuditLedger</code></li>
        <li>Idempotent offline <code>Outbox</code> sync queue and cross-client profile avatar sync</li>
        <li>Executive monthly PDF reports and 5 customizable UI skins</li>
      </ul>
      <p>
        <a href="https://pw-gestao-predial.onrender.com"><img src="https://img.shields.io/badge/Live%20Demo-Render-00C7B7?logo=render&logoColor=white" alt="Live Demo"></a>
        <a href="https://github.com/welzim19-star/pw-gestao-predial-showcase"><img src="https://img.shields.io/badge/Showcase-Screenshots-blueviolet" alt="Showcase"></a>
        <img src="https://img.shields.io/badge/Stack-FastAPI%20%2B%20Compose-blue" alt="Stack">
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/welzim19-star/archon-v">🛡️ Archon-V</a></h4>
      <p><em>High-Availability Security Interceptor & API Gateway.</em></p>
      <ul>
        <li>FastAPI, Python 3.12+, Uvicorn</li>
        <li>O(1) Token-Bucket threat shield and ABAC policy validator</li>
        <li>KMS tenant envelope encryption and SHA-256 immutable audit stream</li>
        <li>Zero stack trace disclosure and strict fail-secure defaults</li>
      </ul>
      <p>
        <a href="https://archon-v-playground.onrender.com"><img src="https://img.shields.io/badge/Live%20Demo-Playground-00C7B7?logo=render&logoColor=white" alt="Live Demo"></a>
        <a href="https://github.com/welzim19-star/archon-v/actions/workflows/ci.yml"><img src="https://github.com/welzim19-star/archon-v/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
        <img src="https://img.shields.io/badge/SAST-Bandit%20Pass-blue" alt="Bandit">
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/welzim19-star/bastion-core">🛡️ Bastion-Core</a></h4>
      <p><em>High-Throughput Asynchronous Network Audit & Cryptographic Ledger Engine.</em></p>
      <ul>
        <li>Python 3.12+, ThreadPool concurrent batching, Zero-PII</li>
        <li>SHA-256 chained tamper-evident append-only ledger</li>
        <li>Multi-layer non-invasive device intelligence synthesis</li>
        <li>Sub-second subnet sweep with SQLite WAL persistence</li>
      </ul>
      <p>
        <a href="https://bastion-core-dashboard.onrender.com"><img src="https://img.shields.io/badge/Live%20Demo-Console-00C7B7?logo=render&logoColor=white" alt="Live Demo"></a>
        <a href="https://github.com/welzim19-star/bastion-core/releases/latest"><img src="https://img.shields.io/badge/Release-Windows%20EXE-blue?logo=windows" alt="EXE"></a>
        <a href="https://github.com/welzim19-star/bastion-core/actions/workflows/ci.yml"><img src="https://github.com/welzim19-star/bastion-core/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
        <img src="https://img.shields.io/badge/Persistence-SQLite%20WAL-blue" alt="Persistence">
      </p>
    </td>
  </tr>
</table>

---

### 📊 Real-Time Engineering Telemetry & Activity

<div align="center">
  <a href="https://github.com/welzim19-star">
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=welzim19-star&theme=tokyonight&hide_border=true&background=0d1117" alt="GitHub Streak" />
  </a>
</div>

---

### 🌐 Enterprise Governance & Commercial Systems

For enterprise architectures, field operations systems, and private B2B platforms, visit the **[PW-SYSTEM](https://github.com/PW-SYSTEM)** organization. Production business rules, private microservices, and commercial mobile products (including **Capivara EMU**, a high-performance C++20/NDK Android emulation engine being prepared for Google Play) are maintained under private governance.

---

<div align="center">
  <sub>Engineered with precision, defensive design, and strict quality standards.</sub>
</div>
