**I build AI assistants, automations and data pipelines for businesses.**

Python, SQL and n8n. Co-founder of [the5vs](mailto:the5vs@outlook.com). Live clinic demo: [the5vs Clinic Assistant](https://the5vs-demo-bot.vercel.app/demo).

![Clinic assistant answering a price question in Arabic, with the lead panel showing what it detected](https://raw.githubusercontent.com/mohamed-oda245/mohamed-oda245/main/docs/demo-neutral.png)

**Try it now:** [a voice receptionist that answers in the browser](https://voice-receptionist-the5vs.vercel.app) and [four WhatsApp-style assistants for a café, an estate agency, a gym and a salon](https://the5vs-lane-demos.vercel.app/). Both open with no signup and no key.

## What is here

| Project | What it shows |
|---|---|
| [crop-plan-optimiser](https://github.com/mohamed-oda245/crop-plan-optimiser) | A linear program that plans 50 feddans across five crops under budget, water and rotation limits, with a price on risk. 13 tests, illustrative data, and a README that shows what the risk weight costs in profit. |
| [clinic-voice-receptionist](https://github.com/mohamed-oda245/clinic-voice-receptionist) | A clinic phone line that answers itself: real speech in and out in the browser, a scripted booking engine with guardrails, and a per-call cost card. Live demo, no key. |
| [the5vs-lane-demos](https://github.com/mohamed-oda245/the5vs-lane-demos) | Four assistants on one engine: a café that holds real table inventory, an estate agency that qualifies and books a viewing, a gym that books a trial, a salon that books a named stylist. |
| [baton](https://github.com/mohamed-oda245/baton) | Shift handover briefs for Jira: what needs action, what is waiting, what is at risk, what changed. Forge app, English and Arabic, 20 unit tests. [2-minute demo](https://devpost.com/software/baton-1yuefs). |
| [clinic-whatsapp-assistant](https://github.com/mohamed-oda245/clinic-whatsapp-assistant) | Bilingual Arabic and English assistant: prices, hours, booking, complaints, reschedule, medical handoff. 75 conversation and 79 HTTP test scenarios, all passing locally. Node.js, no runtime dependencies, MIT. |
| [the5vs-clinic-whatsapp-demo](https://github.com/mohamed-oda245/the5vs-clinic-whatsapp-demo) | The build behind the live clinic demo: the same idea in a smaller snapshot, branded as the5vs. |
| [lane-intent](https://github.com/mohamed-oda245/lane-intent) | Intent classifier behind the lane assistants: one message in, one of 20 intents out with the three likeliest labels. NumPy only, no API key, no model download. 67 checks; 0.813 accuracy against 0.585 for keyword rules on 193 held-out sentences. |
| [realestate-reco](https://github.com/mohamed-oda245/realestate-reco) | Two-tower recommender for the estate lane: ranked matches with a reason each, and a refusal when nothing fits. 240 invented listings, 3,200 parameters, 38 checks. |
| [clinic-rag-pipeline](https://github.com/mohamed-oda245/clinic-rag-pipeline) | Retrieval over clinic questions: BM25, TF-IDF and hybrid, extractive answers with citations, refusal when retrieval is weak. 13 tests, plain Python. The README shows where refusal still fails. |
| [arabizi-intent-classifier](https://github.com/mohamed-oda245/arabizi-intent-classifier) | Intent classifier for Egyptian Arabic, Franco-Arabic and English, written from scratch. 144 training messages, 54 held out: softmax regression reaches 0.96 accuracy against 0.67 for keyword rules. |
| [ad-performance-reporting-pipeline](https://github.com/mohamed-oda245/ad-performance-reporting-pipeline) | Ad data to validated tables, SQL KPIs (CTR, CPA, ROAS), anomaly flags and an HTML dashboard. Python, pandas, DuckDB. Synthetic data. |
| [n8n-automation-workflows](https://github.com/mohamed-oda245/n8n-automation-workflows) | Importable n8n workflows: lead scoring, bilingual appointment reminders, daily ad digest. Sample data, 11 checks. |
| [rag-retrieval-baseline](https://github.com/mohamed-oda245/rag-retrieval-baseline) | BM25 retrieval and an evaluation harness (recall@k, MRR) for RAG experiments. Toy synthetic data. |
| [sheet-to-dashboard](https://github.com/mohamed-oda245/sheet-to-dashboard) | Messy CSV in, cleaned file and dashboard out, with every change it made logged. [Live demo](https://mohamed-oda245.github.io/sheet-to-dashboard/) |

The demos use synthetic data and each README says so. Nothing here is client work.

## Tools I use

Python (pandas, DuckDB, matplotlib, pytest) · SQL · JavaScript/Node.js · n8n · REST APIs · LLM APIs (free tiers) · Git and GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/mohamed-essam-ouda) · the5vs · [clinic demo](https://the5vs-demo-bot.vercel.app/demo)
