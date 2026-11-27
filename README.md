<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/terminal-dark.svg">
  <img src="./assets/terminal-light.svg" width="100%" alt="Terminal: Charan Sri Teja Burra, full-stack and AI engineer in Stockholm. Open to full-stack, backend and AI roles in Sweden and India.">
</picture>

<kbd><a href="#about">about</a></kbd>&nbsp;
<kbd><a href="#projects">projects</a></kbd>&nbsp;
<kbd><a href="#stack">stack</a></kbd>&nbsp;
<kbd><a href="#contact">contact</a></kbd>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="https://www.charansriteja.com/">website ↗</a>&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/charan-sri-teja-b-a386a5225/">linkedin ↗</a>&nbsp;&nbsp;
<a href="mailto:charansriteja.burra@gmail.com">email ↗</a>

</div>

<br/>

## ~/about

```yaml
name:      Charan Sri Teja Burra
role:      Full-stack & AI Engineer
based:     Stockholm, SE
shipped:   Runix Software AB   # sole dev · workflows → SaaS · ~60% less manual work
daily:     [Claude API, RAG, agentic pipelines, MCP, Claude Code, Codex]
principle: "an AI answer is only as good as the evidence behind it"
education:
  - B.Sc. Computer Science, Blekinge Institute of Technology  # Swedish Institute Scholarship
  - B.Tech, JNTU Kakinada
open_to:   [full-stack, backend, ai engineering]  # Sweden · India
```

## ~/projects

<sub>click to expand · each card shows how data flows through the system</sub>

#### `evals & reliability`

<details>
<summary><b>harnesslab</b> &nbsp;<sub>optimizes agent harnesses against a 120-task benchmark, with an evidence ledger behind every answer</sub></summary>
<br/>

```
task ─▶ dispatcher (BullMQ) ─▶ worker graph ─MCP─▶ read-only sandbox SQL
                                    │
                                    ▼
                    evidence ledger ─▶ evaluator ─▶ holdout gate ─▶ promote
```
`typescript` `python` `fastify` `next.js` `bullmq` `postgres` `mcp` &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/HarnessLab)
</details>

<details>
<summary><b>weightpatch-lab</b> &nbsp;<sub>can an LLM repair a corrupted classifier through bounded weight edits? sealed tests and 8 control arms</sub></summary>
<br/>

```
train ─▶ corrupt ─▶ blind LLM patch (bounded JSON) ─▶ validate ─▶ controls ─▶ freeze ─▶ sealed test
```
`python` `pytorch` `aws bedrock` `streamlit` · live runs on DeepSeek & Nemotron under $1 per model &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/Weight-Patch-Lab)
</details>

<details>
<summary><b>threadback</b> &nbsp;<sub>local-first interruption recovery for developers · Nebius × NVIDIA hackathon</sub></summary>
<br/>

```
tb run ─▶ bounded capture ─▶ SQLite (WAL) ─▶ secret redaction ─▶ SHA-256 payload approval
                                                                        │
                                       cited resume capsule ◀─ Nemotron ◀┘
```
`rust` `tauri` `typescript` `sqlite` &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/threadback)
</details>

<details>
<summary><b>webops-agent</b> &nbsp;<sub>audits sites you're authorized to test and turns findings into evidence-backed issues</sub></summary>
<br/>

```
approve origins ─▶ queue scan ─▶ crawl (Playwright) ─▶ checks ─▶ evidence ─▶ issues ─▶ report snapshot
```
`typescript` `python` `playwright` `bullmq` `aws bedrock` &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/webops-agent)
</details>

#### `applied llm`

<details>
<summary><b>skift</b> &nbsp;<sub>restaurant staff scheduling that checks Swedish labor law and keeps PII out of prompts</sub></summary>
<br/>

```
shifts + contracts ─▶ PII anonymizer ─▶ Claude ─▶ labor-law validator (Arbetstidslagen) ─▶ schedule
```
`next.js` `supabase (rls)` `claude api` &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/scheduler)
</details>

<details>
<summary><b>deallens</b> &nbsp;<sub>turns lead lists into acquisition-research priorities with explainable scores</sub></summary>
<br/>

```
lead CSV ─▶ normalize & dedupe ─▶ SSRF-safe crawl ─▶ evidence ─▶ 3 deterministic scores ─▶ shortlist
```
`next.js` `fastify` `zod` `supabase` &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/deallens)
</details>

<details>
<summary><b>ai-ticketing-assistant</b> &nbsp;<sub>RAG support desk that hands off to a human when confidence is low</sub></summary>
<br/>

```
ticket ─▶ ticket-service (postgres) ─▶ RAG ─▶ Claude ─┬─ confident ─▶ reply by email
                                                      └─ unsure ────▶ escalate to human
```
`node` `express` `postgres` `react` `docker` `github actions` &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/AI_Ticketing_assistant)
</details>

<details>
<summary><b>amme-voice-agent</b> &nbsp;<sub>healthcare voice receptionist: grounded answers, no diagnoses, emergency escalation</sub></summary>
<br/>

```
voice ─▶ Nova Sonic (STT) ─▶ ChromaDB RAG ─▶ Nova Lite + safety rules ─▶ speech
```
`fastapi` `chromadb` `bedrock` `react` &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/AMME-VoiceAgent)
</details>

#### `systems`

<details>
<summary><b>ai-content-engine</b> &nbsp;<sub>multi-tenant content generation SaaS with queue workers and exports</sub></summary>
<br/>

```
form ─▶ Fastify API ─▶ BullMQ / Redis ─▶ worker ─▶ outputs ─▶ JSON · TXT · PDF
```
`next.js` `fastify` `bullmq` `redis` `supabase` `docker` &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/AI_Content_Engeine_SaaS) · [live](https://ai-content-engeine-saa-s-web.vercel.app)
</details>

<details>
<summary><b>hvdc-digital-twin</b> &nbsp;<sub>edge-to-cloud industrial telemetry demonstrator</sub></summary>
<br/>

```
OPC UA sim ─▶ edge gateway (validate, store & forward) ─▶ MQTT/TLS ─▶ FastAPI twin ─▶ postgres ─▶ react
```
`python` `opc ua` `mqtt` `fastapi` `postgres` `react`
</details>

<details>
<summary><b>pose-estimation-thesis</b> &nbsp;<sub>B.Sc. thesis: cyclist biomechanics from video</sub></summary>
<br/>

```
video ─▶ AlphaPose (2D) ─▶ MotionBERT (3D, temporal smoothing) ─▶ biomechanics ─▶ streamlit
```
`pytorch` `opencv` `streamlit` · opened an [upstream PR to AlphaPose](https://github.com/MVIG-SJTU/AlphaPose/pull/1232) for CPU-only runs &nbsp;→&nbsp; [repo](https://github.com/itscharanteja/Human_Pose_Estimation_Streamlit)
</details>

<details>
<summary><sub>+ more</sub></summary>
<br/>

[transcript-checklist-qa](https://github.com/itscharanteja/AutoTranscriptionChecklist) · scores call transcripts against a checklist, with an evidence quote per item<br/>
[linkedin-outreach](https://github.com/itscharanteja/Linkedin_Outreach_Automation) · multi-pass LLM notes, rate-limit safety, circuit breaker<br/>
[job-tracker](https://github.com/itscharanteja/job_tracker) · Gmail → local LLM → kanban; nothing leaves the machine<br/>
[email-routing](https://github.com/itscharanteja/email-routing-system) · rules first, LLM second, humans for the uncertain cases<br/>
[fyndak](https://github.com/itscharanteja/FYNDAK) · real-time auctions on Supabase Realtime with Swish payments<br/>
[jobportal-aspnet](https://github.com/itscharanteja/JobPortal_ASP.NET) · ASP.NET Core + React job portal with JWT roles
</details>

## ~/stack

```
lang    typescript · python · javascript · rust · c# · c++
web     react · next.js · tailwind · mantine · vite · tauri
api     node · fastify · express · fastapi · asp.net core
data    postgres · supabase · redis · bullmq · sqlite · chromadb
ai      claude api · mcp · aws bedrock · ollama · rag · evals · pytorch
infra   docker · github actions · gcp · aws · vercel · linux
```

<details>
<summary><sub>github stats</sub></summary>
<br/>
<img height="150" src="https://github-readme-stats.vercel.app/api?username=itscharanteja&show_icons=true&theme=transparent&hide_border=true&count_private=true" alt="GitHub stats" />
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=itscharanteja&layout=compact&theme=transparent&hide_border=true&langs_count=8" alt="Top languages" />
</details>

## ~/contact

```sh
$ mail charansriteja.burra@gmail.com   # hiring? say hi
```
<a href="mailto:charansriteja.burra@gmail.com">email ↗</a>&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/charan-sri-teja-b-a386a5225/">linkedin ↗</a>&nbsp;&nbsp;
<a href="https://www.charansriteja.com/">website ↗</a>
