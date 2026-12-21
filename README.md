### Cyrus Eslamian · AI product engineer

I scope, build and ship LLM products end to end, then put a gate in front of them so they stay right. 15 years across product and engineering in fintech, enterprise and marketplaces. MEng, University of Waterloo.

**What I'm building now** (private repos, details on request)

- **A writing grader with an eval gate.** FastAPI service plus an MCP server. Every prompt change has to hold MAE under 1.0 on hand labelled posts, flag zero protected lines and cost under $0.03 a check, or CI blocks it. Stripe billing, Supabase JWT auth, hashed API keys, rate limits.
- **A subscription SaaS with citation enforced AI output.** Next.js, Supabase and Stripe monorepo past 1,000 pull requests. Any claim the model can't bind to a primary source doesn't render, and recommendations under a confidence threshold refuse out loud. CI blocks any PR that fails types, tests, function size or comment gates.
- **A property tax appeal engine for a client.** Python pipeline on Fly.io that pulls public county records under strict throttling, scores parcels against comparables in a fixed order, and returns one of three honest answers instead of a guess.

**Shipped for clients**

- AI lead desk for a dealer group: orchestrator state machine, guardrails and eval scripts. 2x email and +25% text conversion vs human reps, AI cost under 2% of lead price. [Case study](https://github.com/mojopoly/case-studies/tree/main/dealer-ai-lead-desk)
- LLM document summarizer at iCapital: cut analyst review time 70%.

**Open source**

- [refund-desk](https://github.com/mojopoly/refund-desk): a Claude support agent bound by a written refund policy, with an eval gate on accuracy, wrong refunds, leaks and cost. [Live demo](https://refund-desk-pied.vercel.app)
- [icebreaker](https://github.com/mojopoly/icebreaker): Chrome extension that drafts first messages grounded in the page you're on, with checks that catch invented details
- [evalgate](https://github.com/mojopoly/evalgate): accuracy, safety and cost gates for LLM features, extracted from the grader above
- [three-loops](https://github.com/mojopoly/three-loops): the AI coding playbook I run on all three codebases

Python · TypeScript · FastAPI · Next.js · Supabase · Postgres · Claude API · MCP · Stripe · Vercel · Fly.io

[LinkedIn](https://www.linkedin.com/in/cyruseslamian/)
