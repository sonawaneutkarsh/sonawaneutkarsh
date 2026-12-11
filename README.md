<div align="center">

<img src="./assets/generated/identity.svg" width="620" alt="Utkarsh Sonawane"/>

<br>

[sonawaneutkarsh.github.io](https://sonawaneutkarsh.github.io/) &nbsp;·&nbsp;
[linkedin](https://linkedin.com/in/sonawaneutkarsh) &nbsp;·&nbsp;
[email](mailto:utkarshsonawane@psu.edu)

</div>

<img src="./assets/generated/hd-about.svg" width="620" alt="about"/>

I'm an honors CS student at Penn State building applied AI systems: LLM prototypes, data pipelines, evaluation, and the reliability work that makes them usable.

Right now that means agentic RAG with citation validation, transactional rollback for AI agent database writes, LLM fine-tuning and evaluation, and undergraduate research on LLM systems. I like building software around problems I actually have, then measuring whether it works.

**Looking for Summer 2027 applied AI and software engineering internships.**

<img src="./assets/generated/hd-stack.svg" width="620" alt="stack"/>

<samp>python &nbsp; sql &nbsp; pytorch &nbsp; ollama &nbsp; rag &nbsp; fastapi &nbsp; postgresql &nbsp; sqlite &nbsp; pgvector &nbsp; swift &nbsp; typescript &nbsp; github actions &nbsp; linux &nbsp; git</samp>

<img src="./assets/generated/hd-projects.svg" width="620" alt="projects"/>

**[ScoutRAG](https://github.com/sonawaneutkarsh/scoutrag)** &nbsp;·&nbsp; [PyPI](https://pypi.org/project/scoutrag/) &nbsp;·&nbsp; <samp>python, ollama, fastapi, sqlite-vec · 2026</samp><br>
Agentic RAG that detects insufficient retrieval coverage, searches and indexes web sources dynamically, validates citations against retrieved documents, and abstains when no valid citation is available. 10/10 on a custom keyword-based documentation QA benchmark across Flask, Jinja, and Werkzeug; 6/6 live and 9/9 component tests passing. Citation validation checks references, not semantic support for every claim.

**[Agendo](https://github.com/sonawaneutkarsh/agendo)** &nbsp;·&nbsp; [PyPI](https://pypi.org/project/agendo/) &nbsp;·&nbsp; <samp>python, postgresql, fastapi · 2026</samp><br>
Transactional rollback engine for AI-generated database operations, using PostgreSQL triggers and row-level JSONB snapshots of affected rows. Foreign-key-aware atomic reversal, idempotent undo, and concurrent-write conflict detection with three-way diffs, exposed through a Python SDK and FastAPI. 16/16 tests passing. It reverses tracked database writes, not external side effects.

**[Nytr](https://github.com/sonawaneutkarsh/Nytr)** &nbsp;·&nbsp; [case study](https://sonawaneutkarsh.github.io/projects/nytr/) &nbsp;·&nbsp; <samp>swift, python, fastapi, postgresql · 2026</samp><br>
Evidence-driven decision system built around Penn State's Stacks Market. Combines daily dining availability with HealthKit, food logs, and Hevy training history to produce deterministic meal and training guidance in a native iOS app. 1,135 backend tests (1,124 passing in CI with Postgres) · 251 iOS XCTest cases.

**[Talks](https://github.com/sonawaneutkarsh/Talks)** &nbsp;·&nbsp; [case study](https://sonawaneutkarsh.github.io/projects/talks/) &nbsp;·&nbsp; <samp>swift, swiftui, watchos, ios · 2026</samp><br>
Apple Watch meeting recorder with durable Watch-to-iPhone transfer, on-device transcription and Apple Foundation Models summaries, and Notion sync. 57 XCTest cases pass in CI on the iOS Simulator; CI also builds the watchOS app.

**[Clage](https://github.com/sonawaneutkarsh/Clage)** &nbsp;·&nbsp; [case study](https://sonawaneutkarsh.github.io/projects/clage/) &nbsp;·&nbsp; <samp>python, javascript, neat, fastapi · 2026</samp><br>
From-scratch NEAT engine evolving autonomous neural agents in a 2D ecosystem. Built Clage Studio, a browser workbench with live visualization, neural-network inspection, evolutionary lineage, deterministic replay, and reproducible experiments. 429 Python tests plus JavaScript and browser coverage; OR/AND/XOR each solved across all five documented benchmark seeds using minimal initialization.

**[Devvy](https://github.com/sonawaneutkarsh/devvy)** &nbsp;·&nbsp; [case study](https://sonawaneutkarsh.github.io/projects/devvy/) &nbsp;·&nbsp; <samp>javascript (node.js), discord ipc, devtools · 2026</samp><br>
Local Discord Rich Presence daemon unifying VS Code, OpenCode, and Command Code. Implements Discord IPC directly, with source arbitration, heartbeat-based liveness, TTL expiry, automatic reconnection, and privacy-conscious activity metadata. Packaged for macOS with a managed background lifecycle.

**ScholarAI** &nbsp;·&nbsp; [team repo](https://github.com/faridabachir769-code/USAII_GlobalAI-Hackathon-2026_ScholarAI) &nbsp;·&nbsp; [my pipeline](https://github.com/faridabachir769-code/USAII_GlobalAI-Hackathon-2026_ScholarAI/tree/main/data-engineering) &nbsp;·&nbsp; <samp>python, postgresql, pgvector · jun 2026</samp><br>
Government-scheme discovery platform built by a 5-person team at the USAII Global AI Hackathon 2026; our team was a finalist among 6,081+ participants. My part was the data engineering: normalization, embeddings, and PostgreSQL/pgvector ingestion for 1,007 loaded (1,008 scraped) schemes.

**Also:**

- **[MedClarity](https://github.com/sonawaneutkarsh/MedClarity)** &nbsp;·&nbsp; <samp>typescript, react, gemini · 2026</samp><br>
  Medical PDF question answering across multiple documents, with Gemini-backed answers, clickable page-level citations, and a cross-document timeline. Citation checks make sources inspectable; they do not validate the model's claims. 66 Vitest tests.

- **[PyOpt](https://github.com/sonawaneutkarsh/pyopt-slm-exp)** &nbsp;·&nbsp; <samp>python, qwen3-4b, lora · sep 2026</samp><br>
  LoRA fine-tuning of Qwen3-4B for Python code optimization, with executable correctness and performance evaluation, seeded dataset generation, and train/test leakage checks. The published v1.1 split had 13 overlapping prompts out of 40; v1.2 fixes the split, but the model has not been retrained on it.

- **[ListCraft](https://github.com/sonawaneutkarsh/listcraft)** &nbsp;·&nbsp; <samp>python, qwen3.5-4b, lora, tinker · oct 2026</samp><br>
  LoRA fine-tuning of Qwen3.5-4B on Tinker to write SEO-optimized Etsy listing titles from rough seller notes. 536 pairs (483 train / 53 eval): keyword coverage 0.77 → 0.93, titles in the 120–140 character sweet spot 0% → 83%, blind-judge wins 35–5. It learned listing format more than better prose, and it over-generates tags (~66 vs 13 in the reference).

<img src="./assets/generated/hd-languages.svg" width="620" alt="languages"/>

<div align="center">

<img src="./assets/generated/langs.svg" width="620" alt="Languages by share of bytes and repository count"/>

</div>
