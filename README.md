<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,45:fa500f,75:ff8205,100:ffd800&height=210&section=header&text=Robin%20Cacari%C3%A9&fontSize=54&fontColor=ffffff&fontAlignY=36&desc=AI%20Agents%20%C2%B7%20Forward%20Deployed%20Engineer%20%C2%B7%20Paris&descAlignY=58&descSize=18&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=900&color=FA500F&center=true&vCenter=true&width=760&lines=%24+whoami;Data+%26+AI+engineer+who+ships+to+production;RAG+%C2%B7+Agents+%C2%B7+Evals+%C2%B7+Data+platforms;Business+problem+%E2%86%92+working+system+%E2%86%92+users;Nothing+works+until+it+is+evaluated." alt="typing"/>

<br/>

<img src="https://img.shields.io/badge/Now-FDE%20%C2%B7%20AI%20Agents%20%40%20Idoption-fa500f?style=for-the-badge&labelColor=0d0d0d"/>
<img src="https://img.shields.io/badge/MSc-Albert%20School%20%C3%97%20Mines%20Paris%20PSL-ff8205?style=for-the-badge&labelColor=0d0d0d"/>
<img src="https://img.shields.io/badge/Base-Paris%20%F0%9F%87%AB%F0%9F%87%B7-ffaf00?style=for-the-badge&labelColor=0d0d0d"/>
<a href="mailto:robincacarier@gmail.com"><img src="https://img.shields.io/badge/Ping%20me-robincacarier%40gmail.com-ffd800?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d0d0d"/></a>

</div>

<br/>

```yaml
# $ cat ~/robin.yml
name:        Robin Cacarié
class:       Forward Deployed Engineer        # half engineer, half consultant, full shipper
guild:       Idoption · AI agents in production (since Sep 2026)
training:    MSc Data & AI · Albert School × Mines Paris - PSL (double degree)
past_quest:  Club Med · Data Quality & Logistics Methods (EMEA)
superpower:  sit with the business, find the real pain, ship the AI system that removes it
main_stack:  [Python, TypeScript, LangGraph, FastAPI, Next.js, SQL, dbt, GCP]
currently:   [agentic workflows, RAG evaluation, cost & latency budgets, open-weight LLMs]
next_quest:  deploy frontier AI with enterprise customers, end to end
```

## 🎮 Player stats

```text
 PLAYER 1 · CLASS: FORWARD DEPLOYED ENGINEER                     XP ████████████████████░░ 
 ─────────────────────────────────────────────────────────────────────────────────────
 [LLM & AGENTS]     RAG · tool calling · LangGraph · evals · guardrails   ██████████░  lvl 9
 [DATA ENG]         dbt · Snowflake · BigQuery · pipelines · CI            █████████░░  lvl 8
 [ML]               LightGBM · Optuna · calibration · fairness audits     ████████░░░  lvl 7
 [FULL STACK]       FastAPI · Next.js · Flutter · Firebase · Supabase      █████████░░  lvl 8
 [BUSINESS]         scoping · KPIs · stakeholder workshops · pitching     ██████████░  lvl 9
 [SHIP IT]          Vercel · Render · Cloud Run · Streamlit · Actions     ██████████░  lvl 9
```

## 🛠️ How I ship (the FDE loop)

```mermaid
flowchart LR
    A["🎯 Business pain<br/>(talk to users)"] --> B["📐 Scope & KPIs<br/>what does 'done' mean?"]
    B --> C["⚡ Prototype<br/>in days, not months"]
    C --> D["🧪 Evaluate<br/>golden set · LLM-judge · cost/latency"]
    D -->|not good enough| C
    D --> E["🚀 Deploy<br/>CI · cloud · monitoring"]
    E --> F["📈 Adoption<br/>feedback from the field"]
    F --> A
    style A fill:#0d0d0d,stroke:#fa500f,color:#fff
    style D fill:#0d0d0d,stroke:#ffd800,color:#fff
    style E fill:#fa500f,stroke:#fa500f,color:#fff
```

## ⚔️ Quest log

| | Quest | What I built | Loot | Status |
|:-:|---|---|---|:-:|
| 🔭 | **Hubble RAG Agent** 🔒 | LangGraph agent on **Mistral Small** answering from ~500 scraped ESA/Hubble releases (hybrid FAISS + BM25) plus SIMBAD and astropy tools. Cites sources, says "I don't know". | 60 human-checked golden questions, frozen test split, P@5 / MRR / nDCG, audited LLM-as-judge, injected failure tests, Langfuse tracing, CI (ruff + pytest) | ✅ shipped |
| 🏆 | **ORI Marketplace** 🔒 | Hackathon L'Étudiant × Albert School: real-time auction of anonymised, ML-scored student leads for schools + a live market-intelligence barometer | FastAPI + Firebase + Render (Docker), BigQuery + Looker Studio, pitch + business plan, **deployed for the jury** | ✅ in prod |
| ⚖️ | [**Pay-Equity Audit**](https://github.com/rcacarie-png/Pay-Equity-Audit) | Regulator-style audit: a pay model trained without sex, race or their proxies, then gaps per group | LightGBM + Optuna, isotonic calibration, **ROC-AUC 0.893** on 9.7k test people | ✅ defended |
| 🏟️ | [**Redgrave Data Platform**](https://github.com/rcacarie-png/redgrave-platform) | Medallion data platform for a football club: dbt running **inside Snowflake**, infra as code | bronze → silver → gold, 18 tests, source freshness, scheduled Snowflake task, Terraform | ✅ PASS=25 |
| 🛍️ | [**Albert's Marketplace LLM**](https://github.com/rcacarie-png/llm_funda_-_API_integration_Project_Group_9) | LLM component for a beauty e-commerce: classifier, structured extraction, RAG | 30 cases × 3 prompting strategies, prompt-injection guardrails, **cost per 1,000 calls** | ✅ team project |
| 🧠 | **Master Learner** 🔒 | Turns raw lecture transcripts into course sheets + spaced-repetition quizzes, prioritised by upcoming exams, gamified with a leaderboard | TypeScript, Supabase, Vercel, LLM pipeline, PRD-first, **0 € infra by design** | 🚧 building |
| 🎧 | **Music Scout** 🔒 | Autonomous weekly agent watching ~200 artists on YouTube and mailing a recap | YouTube Data API v3, GitHub Actions cron, Render, Gmail API | ✅ running |
| 🏃 | **Nyxia Pulse** 🔒 | Mobile app to form sports groups, with "Fitty", an AI assistant for group search | Flutter, Firebase, Cloud Run, Vertex AI, Garmin / Apple / Google Fit | 🚧 beta |
| 📦 | **HS Code Finder** 🔒 | Internal Club Med tool: customs-code matching for thousands of items | Python, RapidFuzz, scraped tariff DB, **deployed on Streamlit Cloud** | ✅ in prod |

<sub>🔒 = private repo (client or school data). Happy to walk you through the code live.</sub>

## 🏅 Achievements unlocked

<table>
<tr>
<td align="center" width="25%">🧪<br/><b>Eval-first</b><br/><sub>Nothing "works" until it is scored on a held-out set, with cost and latency tracked</sub></td>
<td align="center" width="25%">🏆<br/><b>Hackathon shipper</b><br/><sub>Live marketplace + BigQuery barometer delivered to the L'Étudiant jury</sub></td>
<td align="center" width="25%">📊<br/><b>170k records cleaned</b><br/><sub>Data-quality audit of ~62k FR + ~110k EN items at Club Med, presented to management</sub></td>
<td align="center" width="25%">🌍<br/><b>Control-tower builder</b><br/><sub>Multilingual Power BI cockpits (DCM1 → DCM7) + data dictionary for Club Med logistics</sub></td>
</tr>
<tr>
<td align="center">🏛️<br/><b>Process owner</b><br/><sub>Wrote and ran governance workshops for Club Med's article lifecycle procedure</sub></td>
<td align="center">🧱<br/><b>AI strategist</b><br/><sub>AI transformation strategy for LEGO, pitched as a 3D world built brick by brick</sub></td>
<td align="center">💸<br/><b>0 € stack</b><br/><sub>Production apps on free tiers: Vercel, Render, Firebase, Supabase, Actions</sub></td>
<td align="center">🤖<br/><b>Agent wrangler</b><br/><sub>Ships AI agents into real client workflows, daily, at Idoption</sub></td>
</tr>
</table>

## 🧰 Inventory

<p align="center">
<img src="https://skillicons.dev/icons?i=py,ts,js,nextjs,react,tailwind,fastapi,flutter,firebase,gcp,supabase,docker,githubactions,vercel,git,linux&perline=8" />
</p>

<p align="center">
<img src="https://img.shields.io/badge/Mistral%20AI-fa500f?style=flat-square&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/FAISS%20%2B%20BM25-0467DF?style=flat-square"/>
<img src="https://img.shields.io/badge/Langfuse-0d0d0d?style=flat-square"/>
<img src="https://img.shields.io/badge/OpenRouter-6566F1?style=flat-square"/>
<img src="https://img.shields.io/badge/Vertex%20AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square"/>
<img src="https://img.shields.io/badge/Optuna-2C5BB4?style=flat-square"/>
<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white"/>
<img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white"/>
<img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white"/>
<img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
<img src="https://img.shields.io/badge/Looker%20Studio-4285F4?style=flat-square&logo=looker&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white"/>
<img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
</p>

## 🗺️ Save file

```diff
+ now   · Forward Deployed Engineer, AI Agents     @ Idoption
+ now   · MSc Data & AI (double degree)            @ Albert School × Mines Paris - PSL
+ quest · Hackathon prototype shipped to the jury  @ L'Étudiant × Albert School
+ prev  · Data Quality & Logistics Methods         @ Club Med (EMEA)
! next  · Forward deployed with frontier models, wherever customers need them
```

<div align="center">

<sub><code>> press START to collaborate</code> · <a href="mailto:robincacarier@gmail.com">robincacarier@gmail.com</a></sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ffd800,35:ff8205,65:fa500f,100:0d0d0d&height=120&section=footer" width="100%"/>

</div>
