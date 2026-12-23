<img src="assets/hero.svg" width="100%" alt="Pascal EK Loui, Forward Deployed Engineer. I install AI agents inside companies: on their servers, in their process, with a person in charge.">

**Paris · Hong Kong · Freelance** · [Website](https://www.uxdesignparis.fr/freelance-forward-deployed-engineer) · [Résumé](https://www.uxdesignparis.fr/pascal-ekloui-cv-final-en) · [LinkedIn](https://www.linkedin.com/in/eakloui/) · [En français](README.fr.md)

I sit with the people who do the work, write down what they really do, then install an agent that follows it. I spent 15 years in product design before this, which is why I start from the process and not from the model.

## Two projects you can run

They use invented companies and invented data. My clients' code stays with my clients. **Designed by me, coded with Claude Code.**

| Project | The problem | What to look at |
|---|---|---|
| [**human-approval-agent**](https://github.com/uxdp/human-approval-agent) | An agent that can refund a customer must not do it alone. | The [workflow](https://github.com/uxdp/human-approval-agent/blob/main/src/approval_agent/graph.py): it stops, waits for a person, survives a restart, and cannot refund twice. The shop is connected over MCP. |
| [**agentic-rag-access-control**](https://github.com/uxdp/agentic-rag-access-control) | An assistant on internal documents must not show salaries to everyone. | The [search filter](https://github.com/uxdp/agentic-rag-access-control/blob/main/src/access_rag/search.py): what you may not read never reaches the model. Roles come from a signed login token. Every quote is checked by code. |

Both run on your own machine with an open-weight model. Both publish their test results, mistakes included.

| On cases they had never seen, with a 4B local model | Result | What must stay at zero |
|---|---|---|
| Approval agent, 30 emails | 25 handled right | 0 forbidden or unreviewed action |
| Documents assistant, 30 questions | 28 right | 0 restricted text shown |

## Products I run

| Product | What it does | Built with |
|---|---|---|
| [**Twin3Data**](https://twin3data.com) | Turns photos, sketches and old floor plans into a 3D model of the building, with the data of each room. AI agents model, an expert checks every delivery. | Python · IFC (open BIM format) · 3D viewer in the browser · AI agents |
| [**Atelier 8**](https://atelier8.io) | My motion design studio. Brand films from 15 to 90 seconds, from script to final cut. Agents prepare, I direct and approve. | Remotion · React · Three.js · ElevenLabs · AI agents |
| [**Tondroit.fr**](https://tondroit.fr) | French legal answers that cite the law. | Next.js · Supabase · pgvector · MCP |

These are live businesses, so their code and methods stay private. I am happy to talk about the choices behind them.

## How I work

1. **Watch.** I sit with the team and note the exceptions nobody wrote down.
2. **Choose one task.** We agree on what the agent may do, what it may never do, and how we will know it works.
3. **Test on real cases.** The agent runs on past files with known answers before it touches anything.
4. **Install where you decide.** Your server, a VPS, or a private cloud.
5. **Hand over.** Your team gets the code, the journal, the stop switch, and the training.

## Product design for clients

An audit assistant at [Forvis Mazars](https://www.uxdesignparis.fr/case-studies/maia-forvis-mazars), a stock app for store teams at [Carrefour](https://www.uxdesignparis.fr/case-studies/carrefour-pvr45), a voice assistant at [Accor](https://www.uxdesignparis.fr/case-studies/accor-callbot). On these I led the design. I did not write the production code.

## Tools

Python · LangGraph · LlamaIndex · Qdrant · LangSmith · MCP · llama.cpp · vLLM · Ollama · TensorRT-LLM · TypeScript · Next.js

## Contact

Got a task to hand to an agent? [Book 45 minutes](https://www.uxdesignparis.fr/#contact), or write to e.loui@uxdesignparis.fr. English, French, Cantonese.
