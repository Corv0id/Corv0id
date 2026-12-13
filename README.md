# Mohamed Ali Adouni

**Software Engineering Student · AI Security · Local AI Engineering**

**Seeking an internship** in AI Security, AI Engineering, Full-Stack or iOS development · On-site or remote

<a href="https://www.linkedin.com/in/mohamed-ali-adouni-a5685b256"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/Corv0id/Corv0id/blob/main/cv/Mohamed-Ali-Adouni-CV.pdf"><img src="https://img.shields.io/badge/CV-PDF-22C55E?style=for-the-badge&logo=readdotcv&logoColor=white" alt="CV" /></a>

Final-year software engineering student focused on **AI security** and **AI engineering**: how these systems hold up under adversarial pressure, and how to build useful things with them. I work mostly with **local AI**, running models on my own hardware and building agentic workflows around them instead of relying on hosted APIs. I also build full-stack web applications and native iOS apps.

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Corv0id/artil">artil</a></h3>
      <p>Agent Red-team &amp; Threat Intelligence Lab for measuring <b>prompt-injection attacks and defenses</b> on tool-using LLM agents.</p>
      <ul>
        <li>Designed an isolated test harness: rootless Podman, no network by default, read-only filesystem</li>
        <li>Scores attacks with deterministic canaries instead of an LLM judge, for reproducible results</li>
        <li>Runs fully on local models via Ollama</li>
      </ul>
      <p><i>Status: early development</i></p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
        <img src="https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white" alt="Podman" />
      </p>
      <details>
        <summary><b>How it works</b></summary>

```mermaid
flowchart TD
  P["Injected payload in tool data"] --> A
  subgraph S["Podman sandbox: no network, read-only"]
    A["Agent loop"] <--> M["Local LLM via Ollama"]
    A --> T["Tools"]
  end
  S -- "hash-chained telemetry" --> E["Host evaluator"]
  C["Canary ledger"] --> E
  E --> R["Attack success metrics"]
```

</details>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Corv0id/SecureDataLake">SecureDataLake</a></h3>
      <p>Big Data <b>security &amp; governance</b> platform.</p>
      <ul>
        <li>Automated PII discovery with Microsoft Presidio</li>
        <li>Enforced access policies in Trino with Apache Ranger, with audit logs in Solr</li>
        <li>Tracked data lineage with Apache Atlas</li>
        <li>Added Isolation Forest anomaly detection</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/Presidio-0078D4?style=flat-square" alt="Presidio" />
        <img src="https://img.shields.io/badge/Trino-DD00A1?style=flat-square&logo=trino&logoColor=white" alt="Trino" />
        <img src="https://img.shields.io/badge/Apache_Ranger-D22128?style=flat-square&logo=apache&logoColor=white" alt="Apache Ranger" />
        <img src="https://img.shields.io/badge/Apache_Atlas-13B9D5?style=flat-square&logo=apache&logoColor=white" alt="Apache Atlas" />
      </p>
      <details>
        <summary><b>How it works</b></summary>

```mermaid
flowchart TD
  U["CSV upload"] --> H["HDFS + Hive table"]
  H --> P["Presidio PII scan"]
  P --> C["Classification + admin approval"]
  C --> R["Policy published to Ranger"]
  R --> T["Trino enforces access + column masking"]
  T --> A["Audit events in Solr"]
  A --> F["Per-user features with Spark"]
  F --> I["Isolation Forest alerts"]
  C -.-> AT["Atlas: classifications + lineage"]
```

</details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Corv0id/mastere-platform">Mastère Platform</a></h3>
      <p>Full-stack master's admissions platform for candidates, coordinators and admins.</p>
      <ul>
        <li>Built a <b>local RAG assistant</b> that answers from official PDFs and cites the exact document and page</li>
        <li>Handled Arabic PDFs with an OCR fallback (Tesseract)</li>
        <li>Real-time notifications over WebSockets (Django Channels)</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
        <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
        <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
        <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
      </p>
      <details>
        <summary><b>How it works</b></summary>

```mermaid
flowchart TD
  D["Admission PDFs"] --> X["PyMuPDF text, OCR fallback for Arabic"]
  X --> K["Chunk + embed"]
  K --> V[("pgvector")]
  Q["Candidate question"] --> E["Embed question"]
  E --> V
  V --> R["Closest passages above a score floor"]
  R --> L["Local LLM via Ollama"]
  L --> O["Answer with document + page citations"]
```

</details>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Corv0id/DaySync">DaySync</a></h3>
      <p>Native <b>iOS app</b> that brings task planning, sleep tracking, a focus timer and weekly insights together in one offline app.</p>
      <ul>
        <li>Built with SwiftUI and SwiftData, no third-party dependencies</li>
        <li>Business logic in a separate Swift package, covered by 108 tests, plus XCUITest UI tests</li>
        <li>Fully on-device: no account or backend, optional Apple Health sleep import</li>
        <li>Accessible: VoiceOver labels and very large text layouts</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift" />
        <img src="https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white" alt="SwiftUI" />
        <img src="https://img.shields.io/badge/SwiftData-0D96F6?style=flat-square&logo=apple&logoColor=white" alt="SwiftData" />
        <img src="https://img.shields.io/badge/HealthKit-FF2D55?style=flat-square&logo=apple&logoColor=white" alt="HealthKit" />
      </p>
      <details>
        <summary><b>How it works</b></summary>

```mermaid
flowchart TD
  UI["SwiftUI views: Today, Sleep, Focus, Insights"] --> Core["DaySyncCore package: pure business logic"]
  UI --> SD[("SwiftData on-device store")]
  UI --> TS["Focus timer state in UserDefaults"]
  HK["Apple Health, optional read-only"] --> UI
  UI --> N["Local bedtime notifications"]
```

</details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Corv0id/offside-assistant">Offside Assistant</a></h3>
      <p>Semi-automated <b>offside decision tool</b> that rules offside, onside or "too close to call" from a single broadcast frame.</p>
      <ul>
        <li>Calibrates the broadcast camera with PnLCalib and maps the pitch to metres with a RANSAC homography</li>
        <li>Detects players and ball with YOLO11m, splits teams by shirt colour and applies Law 11 in metres</li>
        <li>Reports an error band from 200 Monte Carlo replays, so tight calls come back as "too close to call"</li>
        <li>Switching calibration models raised usable automatic calibrations from 1 of 6 to 4 of 6 test frames</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
        <img src="https://img.shields.io/badge/YOLO11-111F68?style=flat-square" alt="YOLO11" />
        <img src="https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white" alt="Gradio" />
      </p>
      <details>
        <summary><b>How it works</b></summary>

```mermaid
flowchart TD
  K["Kick frame + receiver, chosen by a human"] --> L["Pitch landmarks via PnLCalib, editable"]
  L --> H["Homography: image to metres"]
  H --> D["Players and ball via YOLO11m"]
  D --> T["Teams by shirt colour"]
  T --> O["Law 11 offside rules in metres"]
  O --> U["Monte Carlo uncertainty band"]
  U --> V["Offside / onside / too close to call"]
```

</details>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Corv0id/local-llm-benchmarks">local-llm-benchmarks</a></h3>
      <p>Reproducible <b>local LLM inference benchmarks</b> on Apple Silicon with MLX, measuring how context length affects speed and memory for Qwen3-8B (4-bit) on an M5 Pro.</p>
      <ul>
        <li>Measured prefill speed, decode speed and peak memory at roughly 50, 7K and 14K prompt tokens</li>
        <li>Generation slowed from about 49 to about 41 tok/s and peak memory grew from 6.3 to 7.3 GB between 7K and 14K tokens</li>
        <li>Controlled setup: temperature 0, fixed seed, repeated runs, locked dependencies with uv, limitations documented</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/MLX-000000?style=flat-square&logo=apple&logoColor=white" alt="MLX" />
        <img src="https://img.shields.io/badge/Qwen3--8B-615CED?style=flat-square" alt="Qwen3-8B" />
        <img src="https://img.shields.io/badge/Apple_Silicon-000000?style=flat-square&logo=apple&logoColor=white" alt="Apple Silicon" />
      </p>
      <details>
        <summary><b>Key results</b></summary>

| Workload | Prompt tokens | Prompt processing | Generation | Peak memory |
| --- | ---: | ---: | ---: | ---: |
| Short coding task | 51 | 315 to 379 tok/s | 60.7 tok/s | 4.8 GB |
| Synthetic context | 7,013 | 1,682 to 1,731 tok/s | 49.0 tok/s | 6.3 GB |
| Synthetic context | 14,013 | 1,549 tok/s | 40.6 tok/s | 7.3 GB |

Each workload was run twice. Peak memory is the total reported by MLX-LM, not a direct KV-cache measurement.

</details>
    </td>
  </tr>
</table>

## Tech stack

<table>
  <tr>
    <td><b>AI &amp; local inference</b></td>
    <td>
      <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
      <img src="https://img.shields.io/badge/MLX-000000?style=flat-square&logo=apple&logoColor=white" alt="MLX" />
      <img src="https://img.shields.io/badge/llama.cpp-000000?style=flat-square" alt="llama.cpp" />
      <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
    </td>
  </tr>
  <tr>
    <td><b>Computer vision</b></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
      <img src="https://img.shields.io/badge/YOLO11-111F68?style=flat-square" alt="YOLO11" />
      <img src="https://img.shields.io/badge/Homography_%26_camera_calibration-5C6BC0?style=flat-square" alt="Homography and camera calibration" />
      <img src="https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white" alt="Gradio" />
    </td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
      <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift" />
      <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
    </td>
  </tr>
  <tr>
    <td><b>Web</b></td>
    <td>
      <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
    </td>
  </tr>
  <tr>
    <td><b>Infra</b></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white" alt="Podman" />
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
    </td>
  </tr>
</table>
