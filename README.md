<img src="assets/hero.svg" width="100%" alt="Pascal EK Loui, AI Forward Deployed Engineer. I install AI agents inside companies: on their servers, in their process, with a person in charge.">

**Paris · Hong Kong · Freelance** · [Website](https://www.uxdesignparis.fr/freelance-forward-deployed-engineer) · [Résumé](https://www.uxdesignparis.fr/pascal-ekloui-cv-final-en) · [LinkedIn](https://www.linkedin.com/in/eakloui/) · [En français](README.fr.md)

**AI Forward Deployed Engineer · Agent orchestrator & Deployment Strategist**

## In short, if you are looking for an FDE

| | |
|---|---|
| **What I do** | I embed with your teams, learn their work, and put AI agents into it that they really use |
| **For which teams** | Ops, Finance, Support, Legal |
| **What you get** | A business agent, a prototype (PoC) or an internal tool, with its rules, tests, journal, stop switch and training for the team |
| **How long it takes** | A first agent in 1 to 2 weeks |
| **Where the AI runs** | On your servers (on-premise), a VPS or a private cloud, with an open-weight model or a commercial LLM |
| **How we work** | Freelance, fixed price by default, day rate if needed. Paris, Hong Kong or remote. English, French, Cantonese |
| **What I don't do** | Write code by hand, run servers, repair a system in production. Before we start, we write down who takes over when something breaks: your technical team or your hosting provider. Without that, I stay with a prototype or an internal tool |
| **To talk about it** | [Book 30 minutes](https://www.uxdesignparis.fr/#contact) or write to e.loui@uxdesignparis.fr |

## My approach

I start by spending time with the people who do the work. I watch what they really do, the exceptions nobody wrote down, and the moments when they hesitate. Then I hand that work to AI agents, with a clear frame, the way I would with a new person on the team.

**My job is to understand yours, and to know how to put agents to work.** I spent 15 years in product design watching auditors, store teams, call center staff and accountants.

**Code has become a commodity.** Agents write it, others test and review it, with a different LLM when needed. I am not a developer. My work: understand your business, set the rules, and decide with you what goes to production.

## What the field taught me

I led the design of these tools, with the teams who use them. I did not write their code.

| The people | What I saw there | What I did with it |
|---|---|---|
| **Auditors**, [Forvis Mazars](https://www.uxdesignparis.fr/case-studies/maia-forvis-mazars) | The AI assistant was good, but nobody opened it. Using it meant leaving the audit file. | The AI makes suggestions inside the audit work. The auditor approves before using anything. |
| **Store department managers**, [Carrefour](https://www.uxdesignparis.fr/case-studies/carrefour-pvr45) | They are on their feet, in the aisles, with a paper notebook. A dashboard is no use to them. | A phone that answers one question: where do I act now? |
| **Customer service**, [Accor](https://www.uxdesignparis.fr/case-studies/accor-callbot) | Callers went round in circles with the bot, with no way to reach someone. | A short conversation, and always a way out to a person. |
| **Accountants**, [Expert-ID](https://www.uxdesignparis.fr/case-studies/expert-id-cnoec) | They opened the app once and found no reason to come back. | One central use, found with them: prove who you are in one scan. |

The lesson is the same each time: a tool rarely fails because of the technology. It fails because it ignores how people work.

## How I put an agent to work

I give an agent the equivalent of a job description. This is the one for the after-sales agent in my demo, an invented furniture shop:

| Question | Answer |
|---|---|
| Which work comes first? | Refunds and address changes: frequent, with clear rules |
| What can it read? | Orders. Nothing else |
| What does it decide alone? | Simple answers, with no money involved |
| Who approves (human-in-the-loop)? | A person, for every refund and every address change |
| What if it is unsure? | It hands the email over and says why. A mistake costs more than a delay |
| How do you stop it? | One switch, in the team's hands |

Then I always go in this order:

1. **Discovery in the field.** I watch the work and cut the request into parts: what comes in, what gets decided, what must never happen.
2. **Rules and guardrails.** I write them with the team, in their words. They are the ones who confirm them.
3. **Tests and evals.** I choose the tricky cases. A request sent twice, a customer who cheats, an empty document. Agents write and run the tests and the evals, I decide what they must prove.
4. **Review by another agent.** One agent's work is reviewed by another, with a different LLM when needed. On the after-sales demo, a second model in a new session found three serious flaws while every test was passing. [Read the audit](https://github.com/uxdp/human-approval-agent/blob/main/docs/audit.md).
5. **Business check.** The demo agent was proposing refunds of 0 euros. Anyone who knows the job sees at once that this is wrong. I asked the coding agent to find the cause in the logs, then we ran every case again.
6. **Adoption and handover.** I train the team, then hand over. They keep the rules, the journal and the stop switch. Their technical team approves the integration and handles repairs.

## How I work every day

An agent does the work on a remote machine. I follow it from my phone, check, and approve. My laptop can stay closed. This is what I offer teams, and I use it myself to run my website. [See how it works, with a real example](remote-agent-workflow.md).

Agents also do the production work of product design: sorting field recordings, comparing products, building screens from a design system, preparing the slides. I check that the result fits the job. [From field interviews to a prototype](field-to-prototype.md). A project manager or a developer can also get an agent of their own, to build screens in Figma with the company’s components, with a person approving each one. [From a job description to an agent](job-description-to-agent.md). [The tasks an agent can take in seven common jobs](tasks-agents-can-take.md).

## The demo to look at first

### [human-approval-agent](https://github.com/uxdp/human-approval-agent): give after-sales to an agent, without giving it the till

The agent reads the email, checks the order and prepares the answer. A person says yes before every refund. It all starts from the [brief on the work](https://github.com/uxdp/human-approval-agent/blob/main/docs/engagement.md), set before the code.

**A second demo:** [agentic-rag-access-control](https://github.com/uxdp/agentic-rag-access-control). Everyone can question the company's documents, and nobody sees the salaries without the right to.

The companies and the data are invented. My clients' work stays with my clients. **Designed by me, coded with Claude Code.**

| On cases they had never seen, with a small local model | Result | What must stay at zero |
|---|---|---|
| After-sales agent, 30 emails | 25 handled right | 0 forbidden or unreviewed action |
| Documents assistant, 30 questions | 28 right | 0 restricted text shown |

The mistakes are published too: they show where to keep a person.

## Products I run

| Product | For whom, for what | What the agents do | What stays human |
|---|---|---|---|
| [**Twin3Data**](https://twin3data.com) | People who manage existing buildings, with scattered or outdated plans | They turn photos, sketches and old plans into a 3D model with the data of each room | An expert checks every delivery |
| [**Atelier 8**](https://atelier8.io) | Brands that want a film of 15 to 90 seconds | They prepare the script, the shots, the voices and the edit | I direct and approve |
| [**Tondroit.fr**](https://tondroit.fr) | People with a question on French law who want the source | They search statutes and court decisions, one area of law at a time | The person reads the sources and decides |

These are live businesses, so their methods stay private. I am happy to talk about the choices behind them.

## For your technical team

What the agents use, if your IT department asks.

| | |
|---|---|
| **Agents and documents** | LangGraph · LlamaIndex · Qdrant · LangSmith · MCP · Python |
| **Models on your servers** | Ollama · llama.cpp |
| **Twin3Data** | Python · IfcOpenShell · IFC (open BIM format) · 3D viewer in the browser · PHP (client area) |
| **Atelier 8** | Wan 3.0 · Seedance 2.5 · Higgsfield (video) · ElevenLabs (sound) · Remotion · React · FFmpeg (editing) · Blender · Three.js (3D) |
| **Tondroit.fr** | Claude API · OpenAI API (voice) · Légifrance API (PISTE) · Judilibre API · Next.js · Supabase · pgvector · MCP · Vercel · Stripe |

No key in the code. The model runs where you decide: your server, a VPS, or a private cloud.

## Contact

Got a task to hand to an agent? [Book 30 minutes](https://www.uxdesignparis.fr/#contact), or write to e.loui@uxdesignparis.fr. English, French, Cantonese.
