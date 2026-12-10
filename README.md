# Hi, I'm Shivam 👋

📍 **Abu Dhabi, UAE** | 🧠 **AI Product Lead** | 🛠️ **Builder-PM** | 🚀 **Founder, Apli.ai (acquired)**

I take AI products from demo to production and own what happens after: model choice, evals, cost per resolution, the line where the agent stops and a human takes over, and training the teams who work alongside it. I've done it in-house, as a founder selling to institutions, and as an independent consultant embedded with a client's team.

![OpenAI API](https://img.shields.io/badge/-OpenAI_API-10A37F?style=flat-square)
![Claude Code](https://img.shields.io/badge/-Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![MCP](https://img.shields.io/badge/-MCP-6E56CF?style=flat-square&logo=anthropic&logoColor=white)
![Voice AI](https://img.shields.io/badge/-Voice_AI-0F766E?style=flat-square&logo=audiomack&logoColor=white)
![Evals](https://img.shields.io/badge/-Evals-F59E0B?style=flat-square&logo=pytest&logoColor=white)
![RAG](https://img.shields.io/badge/-RAG-2563EB?style=flat-square&logo=databricks&logoColor=white)

## Start Here

- 🔑 **[keyway](https://github.com/shivamtiwari3/keyway)** - Use any model in Claude Desktop. Bring your own key.
- 🎙️ **[stopbias](https://github.com/shivamtiwari3/stopbias)** - Does voice-agent stop latency survive the phone network? A study with known ground truth.
- ☁️ **[HobbyCloud](https://github.com/shivamtiwari3/hobbycloud)** - A cloud for small software. The full PRD, written in the open.
- 🗺️ **[Xpand](https://github.com/shivamtiwari3/Expand)** - See what every area in the UAE is missing, and where to build next.
- 🏥 **[Sanad](https://shivamtiwari3.github.io/Sanad/)** - Dubai clinical capacity gaps, district by district. [Live](https://shivamtiwari3.github.io/Sanad/)

## Shipped in Production

| Product | What it is | Result |
|---|---|---|
| 🦠 **Bugzy** | WhatsApp AI gut-health coach. Agentic RAG, multi-turn memory, hallucination guardrails | **200K+ users** in 6 months, **1.5x** retention |
| 🎧 **Goodsy** | Agentic CX that processes refunds, order changes and subscriptions, with HITL escalation | **65%** of 24K monthly tickets resolved without a human, **₹3Cr+/yr** saved |
| ⚖️ **Model migration** | GPT-4o → Llama 3.2 11B, gated on RAGAS faithfulness and relevancy evals | **30%** lower inference cost at **85%+** quality parity |
| 👓 **Lenskart / John Jacobs** | GPT-4 face-shape eyewear recommendations, 500+ case eval suite before launch | Conversion **3% → 7.5%** |
| 🛒 **Ergode** (consulting) | AI agents for a large e-commerce seller, including a marketplace listing optimizer, plus AI training for their team | Delivered as an independent consultant, Apr–Jul 2025 |
| 🎓 **Apli.ai** | NLP job matching as a ranking problem, 1,200+ institutions, 6.5L+ candidates | Sold to 1,200+ institutions, **acquired** by Edulab |

## Open Source Contributions

Merged upstream:

- 🔎 **[Magika](https://github.com/google/magika/pull/1539)** (Google, 19k★) - CI check that keeps the Python and JS content-type knowledge bases in sync, plus corrected MIME types and group metadata ([#1543](https://github.com/google/magika/pull/1543), [#1545](https://github.com/google/magika/pull/1545))
- 🦙 **[Ollama](https://github.com/ollama/ollama/pull/14825)** (190k★) - Close the thinking block before tool_use in the Anthropic API
- 🦕 **[Deno](https://github.com/denoland/deno/pull/32621)** (109k★) - Watched paths for `deno test --watch`, plus [reported test locations](https://github.com/denoland/deno/pull/32732)
- ⚡ **[Ruff](https://github.com/astral-sh/ruff/pull/25035)** (52k★) - Avoid `strict` TC001-003 behaviour when future annotations are on
- 🎭 **[Backstage](https://github.com/backstage/backstage/pull/33363)** (35k★) - Replace removed tokens in the Table component
- ▲ **[Vercel AI SDK](https://github.com/vercel/ai/pull/15212)** (28k★) - PDF and other non-image files reach the OpenAI Responses API as `input_file`. Co-authored with [@aayush-kapoor](https://github.com/aayush-kapoor), from my [#14140](https://github.com/vercel/ai/pull/14140)
- 🌳 **[Biome](https://github.com/biomejs/biome/pull/9515)** (26k★) - Skip unsupported `<script>` types in HTML
- 🔍 **[Jaeger](https://github.com/jaegertracing/jaeger/pull/8178)** (23k★) - Guard addJitter against zero durations
- 🤖 **[SWE-agent](https://github.com/SWE-agent/SWE-agent/pull/1366)** (21k★) - Thread-safe patch hook for multi-worker batch runs
- 🦜 **[LangChain.js](https://github.com/langchain-ai/langchainjs/pull/10413)** (18k★) - PPTXLoader on the officeparser v6 API
- 🔺 **[Delta Lake](https://github.com/delta-io/delta/pull/6493)** (9k★) - Fix DeletionVectorDescriptor unique IDs
- 🧠 **[exo](https://github.com/ankitvgupta/exo/pull/27)** - Allowlist instead of blocklist for the Bash PreToolUse hook


## Current Projects

### Agents & AI Tooling

- 🔑 **[keyway](https://github.com/shivamtiwari3/keyway)** - Tiny local BYOK gateway for OpenAI- or Anthropic-compatible providers. [Website](https://shivamtiwari3.github.io/keyway/)
- 🧰 **[claude-skills](https://github.com/shivamtiwari3/claude-skills)** - Claude Code skills for daily work: cold email, LinkedIn drafts, sprint summaries
- 📣 **[webengage-mcp](https://github.com/shivamtiwari3/webengage-mcp)** - Track users, log events and trigger WebEngage campaigns in plain English from any MCP client

### Voice AI

- 🎙️ **[stopbias](https://github.com/shivamtiwari3/stopbias)** - Offline full-duplex benchmarks vs real phone lines: G.711, PSTN passband, Opus, packet loss, line noise. 144 tests, preregistered Phase 2

### Product Specs, in the Open

- ☁️ **[HobbyCloud](https://github.com/shivamtiwari3/hobbycloud)** - Private internal apps with brokered credentials and spend ceilings. Problem, competition, 5-stage roadmap, pricing, validation plan

### UAE Civic & PropTech Prototypes

- 🗺️ **[Xpand](https://github.com/shivamtiwari3/Expand)** - Service-gap intelligence for UAE real estate. Abu Dhabi AI PropTech Challenge
- 📡 **[community-pulse](https://github.com/shivamtiwari3/community-pulse)** - The first Xpand prototype: real OSM amenity gaps across 33 districts. [Live](https://shivamtiwari3.github.io/community-pulse/)
- 🏥 **[Sanad](https://github.com/shivamtiwari3/Sanad)** - Bed and specialist gaps, 2026–2040 demand forecasts and planning briefs for Dubai. [Live](https://shivamtiwari3.github.io/Sanad/)

In review:

- 🔥 **[Python Fire](https://github.com/google/python-fire/pulls?q=author%3Ashivamtiwari3)** (Google, 28k★) - 4 PRs: short flags swallowed by `**kwargs`, completion for class-grouped commands, logging for diagnostics, custom `__repr__`
- 🔎 **[Magika](https://github.com/google/magika/pulls?q=author%3Ashivamtiwari3)** (Google) - 2 more PRs: supported Python versions and platforms in the docs, typos CI
- 🕸️ **[graphify](https://github.com/Graphify-Labs/graphify/pulls?q=author%3Ashivamtiwari3)** (159k★) - 8 PRs across extraction, markdown and language support

## How I Work

- **Measure the baseline before building.** Lenskart started at 3% conversion, so the launch had a number to beat.
- **Model choice is a P&L decision.** Run evals before every swap, or you're guessing.
- **Design the escalation path before launch,** not after the first angry customer.
- **Prototype in days with agents,** then decide if it deserves a roadmap.
- **Train the people who work alongside the AI.** At The Good Bug, the nutritionists who feared Bugzy [became its eval team](https://www.shivamtiwari.si/posts/nutritionists-should-own-evals/), and the 30-person support team learned Goodsy's handoffs.
- **Write the spec in public** when the thinking is the product.

## Teaching & AI Enablement

- 🎓 **Lead Instructor, Google for Startups** - AI basics, product and prototyping for early-stage founders across India
- 🏢 **Team training** - AI for the support team and nutritionists at The Good Bug, and for Ergode's e-commerce team
- 🏛️ **Visiting Faculty / Speaker** - IIT Bombay, MESA School of Business, Masters' Union and 20+ events on GenAI and product

## Connect

🌐 [shivamtiwari.si](https://shivamtiwari.si) · 💼 [LinkedIn](https://www.linkedin.com/in/shivamtiwariin) · 24K+ founders and PMs follow along
