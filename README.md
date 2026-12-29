# Mohamed Ouda

AI/ML engineer and data analyst. Final-year Business Analytics student in Cairo, graduating 2027.

I write the thing, test it, and publish what it does not do. Three repos to open first, each with a number in its README you can check yourself:

| Open this | What it is | What the README shows |
|---|---|---|
| [arabizi-intent-classifier](https://github.com/mohamed-oda245/arabizi-intent-classifier) | An intent classifier for Egyptian Arabic, Franco-Arabic and English, written from scratch in plain Python with no dependencies | 0.963 accuracy on 54 held-out messages against 0.667 for keyword rules, plus the intents it still gets wrong |
| [clinic-rag-pipeline](https://github.com/mohamed-oda245/clinic-rag-pipeline) | Answers a question from a clinic's own documents, copies the sentence it used, and refuses when the documents do not cover it | recall@3 0.964 over 28 questions; 13 of 14 answers carry the gold phrase; refusal is the weakest stage and the README says where it fails |
| [ad-performance-reporting-pipeline](https://github.com/mohamed-oda245/ad-performance-reporting-pipeline) | Ad exports in, validated tables and SQL KPIs out, and one HTML report that names the days that broke | CTR, CPA and ROAS from summed totals rather than averaged ratios; 7 tests; 3 of 3 injected faults found; synthetic data |

Then, depending on the role:

- [crop-plan-optimiser](https://github.com/mohamed-oda245/crop-plan-optimiser) - a linear program that plans 50 feddans across five crops under land, water and rotation limits, with a price on risk. 13 checks, and the README shows what caution costs in profit.
- [baton](https://github.com/mohamed-oda245/baton) - shift handover briefs for Jira: what needs action, what is waiting, what is at risk, what changed. Forge app, English and Arabic, 27 unit tests. [2-minute demo](https://devpost.com/software/baton-1yuefs).
- [clinic-voice-receptionist](https://github.com/mohamed-oda245/clinic-voice-receptionist) - Arabic speech in and out of the browser, a scripted booking engine with guardrails, and a per-call cost card. [Live](https://voice-receptionist-the5vs.vercel.app), no key.
- [sheet-to-dashboard](https://github.com/mohamed-oda245/sheet-to-dashboard) - a messy CSV in, a cleaned file and a dashboard out, with every change it made logged and counted. 17 of 18 rows kept on the built-in clinic sample, 9 dates rewritten, 8 spelling variants merged; `?selftest=1` prints the same numbers for the other two samples. [Live](https://mohamed-oda245.github.io/sheet-to-dashboard/).

**Demos.** Eleven one-page builds from the last month, each answering one question with its numbers on the page: [walk-in waiting times](https://mohamed-oda245.github.io/build-demos/walk-in-waits.html), [which hours and doctors lose the most slots](https://mohamed-oda245.github.io/build-demos/no-show-hours.html), [a unit page built from the broker's own listing](https://mohamed-oda245.github.io/build-demos/brokerage-unit.html), [a call transcript turned into a booking](https://mohamed-oda245.github.io/build-demos/transcript-booking.html). All eleven are in [build-demos](https://mohamed-oda245.github.io/build-demos/); the data on them is invented and the repo says so.

**How I work.** Every repo runs its own tests and states its limits: the sample size, the synthetic data, the stage that fails. The demos are demos and the pages say so. Nothing here is client work.

**Dates.** The public work on this account started on 4 December 2026 and is still being added to, and the commit history shows the dates. Before that, my work was coursework and client builds that are not public.

I co-founded [the5vs](https://the5vs-site.vercel.app), a five-person AI and automation agency in Cairo, and I am its CEO. The clinic demos come from there.

Python (pandas, DuckDB, pytest) · SQL · JavaScript and Node · n8n

[LinkedIn](https://www.linkedin.com/in/mohamed-essam-ouda) · [portfolio](https://mohamed-ouda.vercel.app)
