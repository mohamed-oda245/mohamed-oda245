**I build AI assistants, automations and data pipelines for businesses.**

Python, SQL and n8n. Co-founder of [the5vs](https://the5vs-site.vercel.app).

![Clinic assistant answering a price question in Arabic, with the lead panel showing what it detected](https://raw.githubusercontent.com/mohamed-oda245/mohamed-oda245/main/docs/demo-neutral.png)

**Try it**

| Demo | What it is |
|---|---|
| [Clinic WhatsApp assistant, Arabic and English](https://the5vs-demo-bot.vercel.app/demo) | Simulated chat, fictional clinic, no real WhatsApp number |
| [Arabic voice receptionist](https://voice-receptionist-the5vs.vercel.app) | Talk to it on a phone: prices, hours, booking, transcript and cost per call |
| [Baton, Jira shift handover](https://devpost.com/software/baton-1yuefs) | 2-minute demo video of the Forge app built for Codegeist 2026 |

## What is here

| Project | What it shows |
|---|---|
| [the5vs-clinic-whatsapp-demo](https://github.com/mohamed-oda245/the5vs-clinic-whatsapp-demo) | The clinic assistant behind the live demo: Egyptian Arabic, Franco-Arabic and English. Prices, hours, booking, medical handoff. This is the current code and the one the Try it link above runs. |
| [clinic-whatsapp-assistant](https://github.com/mohamed-oda245/clinic-whatsapp-assistant) | The earlier, larger version of the same assistant, with 75 conversation and 79 HTTP test scenarios. Superseded by the demo repo above after the age and medical routing fixes; its README says so at the top. |
| [clinic-rag-pipeline](https://github.com/mohamed-oda245/clinic-rag-pipeline) | Retrieval over clinic questions: BM25, TF-IDF and hybrid, extractive answers with citations, refusal when retrieval is weak. 13 tests, plain Python. The README shows where refusal still fails. |
| [arabizi-intent-classifier](https://github.com/mohamed-oda245/arabizi-intent-classifier) | Intent classifier for Egyptian Arabic, Franco-Arabic and English, written from scratch. 144 training messages, 54 held out: softmax regression reaches 0.96 accuracy against 0.67 for keyword rules. |
| [ad-performance-reporting-pipeline](https://github.com/mohamed-oda245/ad-performance-reporting-pipeline) | Ad data to validated tables, SQL KPIs (CTR, CPA, ROAS), anomaly flags and an HTML dashboard. Python, pandas, DuckDB. Synthetic data. |
| [n8n-automation-workflows](https://github.com/mohamed-oda245/n8n-automation-workflows) | Importable n8n workflows: lead scoring, bilingual appointment reminders, daily ad digest. Sample data. |
| [rag-retrieval-baseline](https://github.com/mohamed-oda245/rag-retrieval-baseline) | BM25 retrieval and an evaluation harness (recall@k, MRR) for RAG experiments. Toy synthetic data. |
| [the5vs-lane-demos](https://github.com/mohamed-oda245/the5vs-lane-demos) | Three WhatsApp assistants on one engine, for the trades the5vs sells into: a restaurant that holds a real table inventory and offers the nearest free slot, a real-estate office that qualifies and books a viewing, a gym that books a trial. Bilingual, invented businesses. |
| [lane-intent](https://github.com/mohamed-oda245/lane-intent) | Intent classifier behind the lane assistants: one message in, one of 20 intents out with the three likeliest labels. NumPy only, no API key, no model download. 67 checks; 0.813 accuracy against 0.585 for keyword rules on the same intents. |
| [realestate-reco](https://github.com/mohamed-oda245/realestate-reco) | Two-tower recommender for the real-estate lane: criteria in, ranked matches out with a reason each, and a refusal when nothing fits. 240 invented listings, 3,200 parameters, 38 checks. |

The demos use synthetic data and each README says so. Nothing here is client work.

**One clinic assistant, in order.** [the5vs-clinic-whatsapp-demo](https://github.com/mohamed-oda245/the5vs-clinic-whatsapp-demo) is the current code behind the live demo. [clinic-whatsapp-assistant](https://github.com/mohamed-oda245/clinic-whatsapp-assistant) is the earlier, bigger version it replaced: run it and a braces question still comes back with a price, which is why it is no longer the demo.

I build these for clinics and small businesses in Egypt and the Gulf, mostly on WhatsApp and by phone.

## Tools I use

Python (pandas, DuckDB, matplotlib, pytest) · SQL · JavaScript/Node.js · n8n · REST APIs · LLM APIs (free tiers) · Git and GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/mohamed-essam-ouda) · [the5vs](https://the5vs-site.vercel.app)
