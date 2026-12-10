# Shivam Tiwari · I deploy AI where the work happens

📍 Abu Dhabi · Head of Product & AI, The Good Bug · Founder, Apli.ai (acquired) · [Résumé →](https://www.shivamtiwari.si/experience/)

**200K+** users · **65%** of tickets with no human · **3% → 7.5%** conversion · **30%** lower model cost

## ▶ Try it

| | |
|---|---|
| 🏥 [**Sanad**](https://shivamtiwari3.github.io/Sanad/) | Dubai hospital capacity gaps, district by district |
| 📡 [**community-pulse**](https://shivamtiwari3.github.io/community-pulse/) | What 33 UAE districts are missing |
| 🔑 [**keyway**](https://shivamtiwari3.github.io/keyway/) | Any model in Claude Desktop, OpenAI or Anthropic |
| 🎙️ [**stopbias**](https://github.com/shivamtiwari3/stopbias) | Voice-agent latency study, runs in 46 s |

## 🩺 What broke, and what I learned

| What broke | Lesson |
|---|---|
| Nutritionists feared Bugzy would replace them | Make them the eval team. [Story →](https://www.shivamtiwari.si/posts/nutritionists-should-own-evals/) |
| WhatsApp has no memory: "is it better now?" | Design for the real channel, not the demo |
| GPT-4o → Llama: 30% cheaper, 85%+ quality | Evals first, then swaps are business calls |
| Goodsy: 65% automated, 35% to humans | Own the agent–human line, and keep moving it |
| Noisy phone lines hide 50 ms of voice latency | Measure where the customer runs |

## 🧰 [Deployment playbook](DEPLOYMENT_PLAYBOOK.md)

Value case · Eval gate · Escalation design · Adoption plan: four one-page templates, each with a real example.

## 🔧 Open source

Merged in 12 projects (500K+★): [Google Magika](https://github.com/google/magika/pull/1539), [Ollama](https://github.com/ollama/ollama/pull/14825), [Vercel AI SDK](https://github.com/vercel/ai/pull/15212) and more.

<details>
<summary>All contributions</summary>

**AI infrastructure**

- ▲ **[Vercel AI SDK](https://github.com/vercel/ai/pull/15212)** (28k★) - PDF and other non-image files reach the OpenAI Responses API as `input_file`. Co-authored with [@aayush-kapoor](https://github.com/aayush-kapoor), from my [#14140](https://github.com/vercel/ai/pull/14140)
- 🔎 **[Magika](https://github.com/google/magika/pull/1539)** (Google, 19k★) - CI check that keeps the Python and JS content-type knowledge bases in sync, plus corrected MIME types and group metadata ([#1543](https://github.com/google/magika/pull/1543), [#1545](https://github.com/google/magika/pull/1545))
- 🦙 **[Ollama](https://github.com/ollama/ollama/pull/14825)** (190k★) - Close the thinking block before tool_use in the Anthropic API
- 🤖 **[SWE-agent](https://github.com/SWE-agent/SWE-agent/pull/1366)** (21k★) - Thread-safe patch hook for multi-worker batch runs
- 🦜 **[LangChain.js](https://github.com/langchain-ai/langchainjs/pull/10413)** (18k★) - PPTXLoader on the officeparser v6 API
- 🧠 **[exo](https://github.com/ankitvgupta/exo/pull/27)** - Allowlist instead of blocklist for the Bash PreToolUse hook

**Developer tooling**

- 🦕 **[Deno](https://github.com/denoland/deno/pull/32621)** (109k★) - Watched paths for `deno test --watch`, plus [reported test locations](https://github.com/denoland/deno/pull/32732)
- ⚡ **[Ruff](https://github.com/astral-sh/ruff/pull/25035)** (52k★) - Avoid `strict` TC001-003 behaviour when future annotations are on
- 🎭 **[Backstage](https://github.com/backstage/backstage/pull/33363)** (35k★) - Replace removed tokens in the Table component
- 🌳 **[Biome](https://github.com/biomejs/biome/pull/9515)** (26k★) - Skip unsupported `<script>` types in HTML
- 🔍 **[Jaeger](https://github.com/jaegertracing/jaeger/pull/8178)** (23k★) - Guard addJitter against zero durations
- 🔺 **[Delta Lake](https://github.com/delta-io/delta/pull/6493)** (9k★) - Fix DeletionVectorDescriptor unique IDs

**In review:** [Python Fire](https://github.com/google/python-fire/pulls?q=author%3Ashivamtiwari3) (Google, 4 PRs) · [Magika](https://github.com/google/magika/pulls?q=author%3Ashivamtiwari3) (2 more) · [graphify](https://github.com/Graphify-Labs/graphify/pulls?q=author%3Ashivamtiwari3) (8 PRs)

</details>

---

🎓 Google for Startups instructor · IIT Bombay visiting faculty · 🌐 [shivamtiwari.si](https://shivamtiwari.si) · 💼 [LinkedIn](https://www.linkedin.com/in/shivamtiwariin)
