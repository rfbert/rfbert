# Hi, I'm Rodrigo 👋

CS undergrad at Oregon State University (Honors Scholar Track B, with an approved Area of Specialization in Artificial Intelligence and Scalable Computing), finishing the bachelor's in June 2028; the specialization's graduate-level courses are scheduled for 2027–28 through OSU's Accelerated Master's Program. I take AI products from idea to working software, and I study why LLMs fail under hardware faults.

## Selected work

- 🛠️ **Internship Scout** — I was losing hours scanning postings, so I specified a product that does it for me and directed AI coding agents (Claude Code) to build it: collect → dedupe → deterministic eligibility rules → weighted rubric scoring, with LLM-assessed career-value inputs in the private instance → application tracker. The decisions are mine: one ingest path, deterministic gates before any model call, and a person accepting every result before it counts. I integrated GitHub, Vercel and managed Postgres by hand and run two deployments, a public demo and a private instance against the live search (TypeScript, Next.js, PostgreSQL, Vercel). [github.com/rfbert/internship-scout](https://github.com/rfbert/internship-scout)
- 🏦 **Speech-to-text pipeline at Mibanco (Credicorp)** — Summer 2026 Artificial Intelligence Intern at Peru's largest microfinance bank: a parallelized transcription pipeline built on Databricks with Azure AI Speech, plus a prototype LLM-interpretation layer over the transcripts. I optimized it from 7 minutes per request — 20 under concurrent load — to a stable 5 minutes, by parallelizing the concurrent work and restructuring the code rather than adding compute. Written in Python and SQL. Transcription was partially adopted on real customer calls. I closed the internship (Jun–Sep 2026) by validating the team's proposed single sign-on architecture — one Microsoft Entra ID login shared by two web apps, one embedded in the other — with a runnable proof of concept and attack and isolation tests; I surfaced missing tenant, scope and framing checks and presented it to the team as the design to carry toward production. *(code private — employer-owned)*
- ⚡ **AI Productivity Automation System** — a Python system I wrote that automated 12+ recurring scheduling and communication tasks across 5 platforms (Calendar, Gmail, Telegram, Notion, Sheets), as project work for my Diploma in Artificial Intelligence at USMP.

## Research

Undergraduate researcher at OSU's TRUE (Trustworthy and Responsible) AI Lab, selected for OSU's URSA Engage undergraduate research program, running LLM fault-injection experiments with the lab's harness on an 8× A40 Slurm cluster. I co-authored a manuscript on cross-scale model resilience across 8B–32B target models, now under review, contributing the experiments, benchmarks and accuracy/fault-tolerance trade-off analysis. Separately from the manuscript, I compared 7 defense configurations on Llama-3-8B across 2 bit-flip attack types and 3 benchmarks (GSM8K, DROP and TriviaQA). Analyzing CSMR's results under the same attacks, I showed that every fault it detected was also corrected, so residual failures are detection failures rather than repair failures. *(code private — lab-owned, until publication)*

## Coursework

Specialization courses scheduled through 2028 (the graduate-level ones through the Accelerated Master's Program): `Machine Learning` `Deep Learning` `Computer Vision` `Big Ideas in AI` `Parallel Programming` `Algorithms (graduate)` `Cloud Application Development`

Completed: `Intro to AI` `Databases` `Software Engineering` `Web Development` `Computer Architecture & Assembly Language` `Data Structures` `Analysis of Algorithms` `Linear Algebra` `Discrete Mathematics` `Statistics` `Calculus I-III`

## Stack

The languages I will defend in an interview: `Python` `SQL` `C++`

Everything else I work with rather than claim as a language: `PyTorch` `Hugging Face` `Databricks` `Azure AI` `Slurm` `PostgreSQL` `GitHub Actions` `Vercel` — and AI coding agents (Claude Code), scoped and directed, for building the things I specify.

## Elsewhere

- 🌐 [rfbert.me](https://rfbert.me)
- 💼 [linkedin.com/in/rodrigo-bertolotti](https://www.linkedin.com/in/rodrigo-bertolotti)
- 📫 rf.bertolotti@gmail.com
