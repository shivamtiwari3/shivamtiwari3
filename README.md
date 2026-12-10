# Shivam Tiwari · I deploy AI where the work actually happens

📍 Abu Dhabi · Head of Product & AI at The Good Bug · Founder of Apli.ai (acquired) · Lead Instructor, Google for Startups

The demo is easy now. The production version is a different sport, and the gap between the two is where most AI projects quietly die. It's almost never the model that kills them. This page is what a résumé can't hold: what broke, what fixed it, and the tools I reuse every time. ([The résumé is here.](https://www.shivamtiwari.si/experience/))

**200K+** users on an AI health coach · **65%** of 24K monthly tickets resolved without a human · **3% → 7.5%** conversion · **30%** lower inference cost at 85%+ quality · **1** startup acquired

---

## ▶ Try it in 60 seconds

| | What you'll see | |
|---|---|---|
| 🏥 **Sanad** | A concept response to Dubai's 2026–2040 clinical capacity plan: bed and specialist gaps by district, demand forecasts, and a planning brief per district | [Open live](https://shivamtiwari3.github.io/Sanad/) |
| 📡 **community-pulse** | Which of 33 UAE districts are short on schools, clinics, transit and parks, from 31K real OpenStreetMap amenities | [Open live](https://shivamtiwari3.github.io/community-pulse/) |
| 🔑 **keyway** | Point Claude Desktop at any OpenAI- or Anthropic-compatible model. A ~300-line gateway that translates between the two APIs | [Download](https://shivamtiwari3.github.io/keyway/) |
| 🎙️ **stopbias** | Run the whole voice-latency study yourself: 16 phone-line conditions, ~46 seconds, no API keys | [Run it](https://github.com/shivamtiwari3/stopbias) |

## 🩺 Field notes: what actually breaks

**"So you are replacing us."**
We were shipping Bugzy, a WhatsApp gut-health coach, and the eight in-house nutritionists who had answered those chats by hand for over a year screenshotted every wrong answer to the founders. Some were fair: the agent told a user with acidity to eat citrus. We made them the eval team, with their rubric and their call. They stopped flagging single answers and started flagging patterns ("it keeps getting fermented foods wrong for PCOS users"). By month three they were requesting features. Bugzy reached 200K+ users.
→ *The team most threatened by the AI is your best eval author. Give them ownership of quality.* [Full story](https://www.shivamtiwari.si/posts/nutritionists-should-own-evals/)

**"Is it better now?"**
WhatsApp has no sessions. A user asks about bloating on Monday and says "is it better now" on Thursday, and the agent has to know what *it* means. Stuffing in the last N messages works until users have chatted daily for weeks. Then context bloats, costs spike, and the model confuses its own instructions with the user's history.
→ *Design memory for the channel the customer actually uses, not the one in the demo.*

**Swapping GPT-4o for Llama was a P&L call, not an infra call.**
At The Good Bug we moved a production workload from GPT-4o to Llama 3.2 11B for 30% lower cost at 85%+ quality parity. That was only safe because faithfulness and relevancy evals had been running on every change for months.
→ *Build the eval harness before you need it. Then changing a model is a business decision, not a gamble.*

**The line between agent and human moves every month.**
Goodsy resolves 65% of 24K monthly support tickets on its own: refunds, order changes, subscriptions. The other 35% go to a 30-person support team, who we trained on the handoff. Where that line sits is the hardest conversation in any deployment, and it changes as models improve.
→ *Design the escalation path before launch, and give someone the job of moving it.*

**A noisy phone line makes a voice agent look 50 ms faster than it is.**
Voice benchmarks measure on clean 16 kHz files. Real agents run over phone networks. In [stopbias](https://github.com/shivamtiwari3/stopbias) I measured the gap with known ground truth: the codec costs nothing, but the PSTN passband, Opus, bursty packet loss and line noise cost 10–96 ms, and can flip the sign.
→ *Measure where the customer runs, not where the benchmark runs.*

More in [The gap between an agent demo and production](https://www.shivamtiwari.si/posts/agent-demo-to-production/).

## 🧰 The deployment kit

Every deployment above reused the same few artifacts, so I wrote them down: **[DEPLOYMENT_PLAYBOOK.md](DEPLOYMENT_PLAYBOOK.md)**

1. **Value case** - the outcome, today's baseline, what phase one must prove, and when to expand
2. **Eval gate** - what has to pass before launch, and who writes the rubric
3. **Escalation design** - where the agent stops, how the handoff works, who owns the line
4. **Adoption plan** - how the people who work alongside the AI get trained and get ownership

Copy them, use them with your team, and tell me what's missing.

## 🌍 Built for the Gulf

I live in Abu Dhabi and build for problems here. [Sanad](https://github.com/shivamtiwari3/Sanad) responds to the Dubai Clinical Services Capacity Plan 2026–2040 RFP. [Xpand](https://github.com/shivamtiwari3/Expand) and its first prototype [community-pulse](https://github.com/shivamtiwari3/community-pulse) were built for the Abu Dhabi AI PropTech Challenge, turning service gaps across the 7 emirates into briefs that investors and planners can act on.

## 🔧 I fix the plumbing AI runs on

Merged PRs in 12 open-source projects with 500K+ stars between them, including **[Google's Magika](https://github.com/google/magika/pull/1539)**, **[Ollama](https://github.com/ollama/ollama/pull/14825)** (the Anthropic API) and the **[Vercel AI SDK](https://github.com/vercel/ai/pull/15212)** (sending PDFs to the OpenAI Responses API).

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

## 🎓 Teaching

I've taught AI basics, product and prototyping as Lead Instructor for Google for Startups, as visiting faculty at IIT Bombay, MESA and Masters' Union, and across 20+ events. I've also trained the teams who work with the systems I ship, from support agents to nutritionists to a client's e-commerce team.

---

🌐 [shivamtiwari.si](https://shivamtiwari.si) · 💼 [LinkedIn](https://www.linkedin.com/in/shivamtiwariin) · ✍️ Writing on agentic AI and evals for 24K+ founders and PMs
