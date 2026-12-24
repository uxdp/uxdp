<img src="assets/hero.svg" width="100%" alt="Pascal EK Loui, AI Forward Deployed Engineer. I install AI agents inside companies: on their servers, in their process, with a person in charge.">

**Paris · Hong Kong · Freelance** · [Website](https://www.uxdesignparis.fr/freelance-forward-deployed-engineer) · [Résumé](https://www.uxdesignparis.fr/pascal-ekloui-cv-final-en) · [LinkedIn](https://www.linkedin.com/in/eakloui/) · [En français](README.fr.md)

**AI Forward Deployed Engineer · Agent orchestrator & Deployment Strategist**

I sit with the people who do the work, write down what they really do, then install an agent that follows it. I spent 15 years in product design before this, which is why I start from the process and not from the model.

I don't write code by hand. Claude Code and Codex write it. I decide what to build, choose the architecture, test it, have it audited, and get people to use it. **I am an AI solution architect who speaks the language of the business, not an infrastructure engineer.**

## What I take on

- **Business agents and automations** for Ops, Finance, Support and Legal teams.
- **Working prototypes (PoC) and AI products**, with a first version you can test within days.
- **Internal tools** that people adopt without friction.

Heavy infrastructure, data platforms and database tuning are not my job. Your technical team or your hosting provider does that better than I would.

## Two projects you can run

They use invented companies and invented data. My clients' code stays with my clients. **Designed by me, coded with Claude Code.**

| Project | The problem | What to look at |
|---|---|---|
| [**human-approval-agent**](https://github.com/uxdp/human-approval-agent) | An agent that can refund a customer must not do it alone. | The [workflow](https://github.com/uxdp/human-approval-agent/blob/main/src/approval_agent/graph.py): it stops, waits for a person, survives a restart, and cannot refund twice. The shop is connected over MCP. |
| [**agentic-rag-access-control**](https://github.com/uxdp/agentic-rag-access-control) | An assistant on internal documents must not show salaries to everyone. | The [search filter](https://github.com/uxdp/agentic-rag-access-control/blob/main/src/access_rag/search.py): what you may not read never reaches the model. Roles come from a signed login token. Every quote is checked by code. |

Both run on your own machine with an open-weight model. Both explain their architecture in five plain steps, say what happens when something breaks, and publish their test results, mistakes included.

| On cases they had never seen, with a 4B local model | Result | What must stay at zero |
|---|---|---|
| Approval agent, 30 emails | 25 handled right | 0 forbidden or unreviewed action |
| Documents assistant, 30 questions | 28 right | 0 restricted text shown |

## Products I run

| Product | What it does | Built with |
|---|---|---|
| [**Twin3Data**](https://twin3data.com) | Turns photos, sketches and old floor plans into a 3D model of the building, with the data of each room. AI agents model, an expert checks every delivery. | Python · IfcOpenShell · IFC (open BIM format) · 3D viewer in the browser · AI agents |
| [**Atelier 8**](https://atelier8.io) | My motion design studio. Brand films from 15 to 90 seconds, from script to final cut. Agents prepare, I direct and approve. | **AI video:** Wan 3.0 · Seedance 2.5 · Higgsfield<br>**Sound:** ElevenLabs<br>**Editing:** Remotion · React · FFmpeg<br>**3D:** Blender · Three.js |
| [**Tondroit.fr**](https://tondroit.fr) | French legal answers that cite the law. You can dictate the question. | **AI:** Claude API · OpenAI API (voice)<br>**Official sources:** Légifrance API (PISTE) · Judilibre API<br>**App:** Next.js · Supabase · pgvector · MCP · Vercel · Stripe |

**The path each one follows, in one line:**

- **Twin3Data:** plans and photos → agents build the model → an expert checks it → the IFC model and its data open in the client area.
- **Atelier 8:** script → voice and music → AI-generated shots or 3D scenes → editing → I check it before it goes out.
- **Tondroit.fr:** a typed or dictated question → the agent for that area of law → statutes and court decisions → an answer with its sources.

These are live businesses, so their code and methods stay private. I am happy to talk about the choices behind them.

## How I work

1. **I cut the need into steps.** A vague request becomes a short list: what comes in, what the agent decides, what it may never do, and how we will know it works. I sit with the team to find the exceptions nobody wrote down.
2. **I write the edge cases before I trust the code.** An empty file, a damaged one, an API that does not answer, someone asking twice, someone trying to cheat. The coding agent writes the tests and runs them. I choose what they must prove. [See them](https://github.com/uxdp/human-approval-agent/blob/main/tests/test_edge_cases.py).
3. **I have the code audited by another AI.** A different model, in a new session, told to be a strict security engineer: flaws, exposed keys, infinite loops. On the approval agent it found three serious flaws while every test was passing. [Read the audit](https://github.com/uxdp/human-approval-agent/blob/main/docs/audit.md).
4. **I read the logs until I find the cause.** My first version proposed refunds of 0 euros. The rule blocked them, but the cause was elsewhere: the local server never showed the model what each field meant. I fixed that, not the symptom.
5. **I protect keys and data.** No key in the code. The model runs where you decide: your server, a VPS, or a private cloud. What someone may not read never reaches the model.
6. **I hand over.** Your team gets the code, the tests, the journal, the stop switch and the training. For critical volumes, your developers review the work and approve the final integration.

## Product design for clients

An audit assistant at [Forvis Mazars](https://www.uxdesignparis.fr/case-studies/maia-forvis-mazars), a stock app for store teams at [Carrefour](https://www.uxdesignparis.fr/case-studies/carrefour-pvr45), a voice assistant at [Accor](https://www.uxdesignparis.fr/case-studies/accor-callbot). On these I led the design. I did not write the production code.

## Tools

Python · LangGraph · LlamaIndex · Qdrant · LangSmith · MCP · llama.cpp · vLLM · Ollama · TensorRT-LLM · TypeScript · Next.js

## Contact

Got a task to hand to an agent? [Book 30 minutes](https://www.uxdesignparis.fr/#contact), or write to e.loui@uxdesignparis.fr. English, French, Cantonese.
