<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/rack-mobile.svg">
  <img src="assets/rack.svg" width="100%" alt="Manuel Cáceres, AI engineer in Arequipa, Peru. A modular synthesizer with one module per project plugged into a screen: Ward, error monitoring, live. SAM, personal finance, live with paying users. Text-to-SQL, 54.2% to 69.3% on BIRD. Moontecx, co-founder since 2026.">
</picture>
</p>

I build products with AI in them, ship them and measure whether they work. Co-founder and founding engineer at [Moontecx](https://moontecx.com). Open to **AI engineer** and **forward deployed engineer** roles, remote from Peru (UTC−5), in Spanish or English.

[LinkedIn](https://www.linkedin.com/in/its-manuel-caceres) · [its.manuel.caceres@gmail.com](mailto:its.manuel.caceres@gmail.com)

## Projects

### Ward

Error and performance monitoring that explains what broke and why. In production since December 2026. Code is private.

- Puts the stack trace, request, trace, logs and likely causes of a failure in one place, next to a successful request to compare against.
- Checks error rate and p95 latency per route after each deploy and flags the ones that got worse.
- Works with the Sentry SDKs and runs as a single Node.js process with no runtime dependencies.
- Traces PostgreSQL by parsing its wire protocol, with no code changes in the app. Coding agents can query all of it too.

### SAM

Personal finance platform for web and Android, with paid plans. [Live](https://sam-app.its-manuel-caceres.workers.dev/welcome). Code is private.

- Its assistant logs expenses and answers questions about your money. The model never does the math: totals come from SQL, and writes need confirmation.
- The same actions work from ChatGPT, Claude and Cursor, with scoped tokens and redacted audit logs.

### Text-to-SQL error recovery

My thesis: a module that picks among SQL candidates written by LLMs, using execution evidence and learned quality estimators. [Code](https://github.com/LaterSpec/PFC-Tesis-Code).

| Accuracy | Before | After |
|---|---:|---:|
| BIRD, 788 questions | 54.2% | **69.3%** |
| Spider, 646 questions | 74.8% | **85.3%** |

Paired retrospective evaluation, with the regressions it introduced counted. Not an official leaderboard score.

### Also

- [Radar Electoral](https://github.com/LaterSpec/bigdata-spark-flink): 160,464 Peruvian political comments through Kafka, Flink and Spark on AWS, with an offensiveness classifier at 0.88 accuracy.
- [RAG research](https://github.com/LaterSpec/PFC1): HippoRAG with GPT-4o-mini and NV-Embed-v2, measured on Recall@k and QA exact match / F1.

## Experience

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/year-mobile.svg">
  <img src="assets/year.svg" width="100%" alt="Step sequencer with the twelve months of 2026. Newroad GI, data analyst intern: January to March. Newroad GI, software engineer: April to September. SAM, founder and engineer: since May. Nyro, co-founder: since July. Moontecx, co-founder and founding engineer: since October. Ward, creator: since December.">
</picture>
</p>

- **Moontecx**, co-founder and founding engineer. Main developer of a client's real-estate marketplace and ERP (Astro, Hono, Flutter, PostgreSQL with row-level security), and of the portal, console and app of an investment platform.
- **[Nyro Operating Studio](https://devnyro.com)**, co-founder, now non-operating. Android app and web portal for industrial safety, and an offline-first field-reporting app.
- **Newroad GI**, junior software engineer after a data analyst internship. Wealth-management platform in Next.js, FastAPI and Flutter, in a team codebase with 2,000+ commits.
- **B.Sc. Computer Science**, Universidad Católica San Pablo, expected June 2027.

## Stack

<img src="assets/stack-ai.svg" alt="AI and LLMs: OpenAI, Claude, Model Context Protocol (MCP), Hugging Face, Cursor, PyTorch, TensorFlow, scikit-learn">

<img src="assets/stack-languages.svg" alt="Languages: Python, TypeScript, JavaScript, Dart, Kotlin, C++, C, Elixir, Bash">

<img src="assets/stack-web-mobile.svg" alt="Web and mobile: Next.js, React, Node.js, FastAPI, Flutter, Android Studio, Tailwind CSS, Vite, Drizzle ORM">

<img src="assets/stack-data-cloud.svg" alt="Data and cloud: PostgreSQL, Supabase, Neon, Apache Kafka, Apache Spark, Apache Flink, pandas, Polars, AWS, Google Cloud, Cloudflare, Cloudflare Workers, Vercel, Docker, GitHub Actions">

<img src="assets/stack-tools.svg" alt="Tools: Git, GitHub, Linux, Arch Linux, VS Code, LaTeX">

<sub>For recruiting tools and AI agents: [`llms.txt`](llms.txt) and [`resume.json`](resume.json).</sub>
