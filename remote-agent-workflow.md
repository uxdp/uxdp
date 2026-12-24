# The work moves forward, and nobody has to sit at the screen

[Version française](remote-agent-workflow.fr.md)

I do not install AI to follow the hype. I install it when it is useful. For me, this way of working saves a lot of time, and I no longer have to stay at my PC.

Many jobs still tie a person to a desk: open the file, check, type, send, start again.

I set up agents that do this work on a remote machine. The person follows them from a phone, answers when a decision is needed, and can stop them at any time. The office computer can be off.

**The person does not disappear. They move from doing the task to deciding.**

| Before | With an agent you follow from a distance |
|---|---|
| Someone sits at the desk to do the task | The agent does it, on a remote machine |
| The work stops when they leave | It goes on until the next decision |
| They check at the end | They see the steps, and approve the ones that matter |
| You ask a colleague how far they got | You open your phone and look |

For example, an agent can sort support requests, prepare quotes or chase missing documents. Nothing is sent, paid or deleted until the person says yes.

## A common request: collect, compare, report

You send one message from your phone: "Look at these five supplier sites, compare them with our price file, and tell me what changed."

1. **It collects.** The agent opens the sites and the files you allow, and reads the data.
2. **It compares.** It puts everything in one table and flags gaps and contradictions.
3. **It reports.** You get an Excel file and a one-page summary.
4. **You check.** Each figure keeps its source, so you can open it and verify.

It only goes where it has the right to go: the access you give it, and the terms of each site. When a figure is missing, it says so instead of guessing.

## The proof: my own website

I work this way every day. I ask for a change in plain words. An agent edits [uxdesignparis.fr](https://www.uxdesignparis.fr), tests it, publishes it and checks the result online. I follow and approve from my phone or any computer, with my laptop closed.

This is my own site, not a client project. I did not build the agent: it is Claude Code. My part is the frame around it: the rules, the access, the checks and the approvals.

## The loop

```mermaid
flowchart TD
  A["I ask, in plain words"] --> B["The agent reads the rules and edits"]
  B --> C["It tests on phone and desktop sizes"]
  C --> D{"A proposal, or a change I asked for?"}
  D -->|Proposal| E["I see a preview and decide"]
  E -->|Yes| F["It publishes"]
  E -->|No| B
  D -->|Asked for| F
  F --> G["It checks the live site"]
  G --> H["I look too"]
  H -->|Something is wrong| A
```

## Where things run

| Piece | Role |
|---|---|
| **The conversation** | Where I ask, see previews and approve, from any device |
| **The agent** | Works in a separate cloud workspace, so my laptop can stay closed |
| **A remote Windows PC (VPS)** | Holds my browser and my other AI tools. The agent uses that browser when a task needs one. I open it with Windows App |
| **GitHub** | Records every change to the site, and lets us go back |
| **Vercel** | Puts each published change online |

## What the agent may do

| Action | Who decides |
|---|---|
| Make a change I asked for | The agent, then it tells me |
| Publish something it proposes | Me, after a preview |
| Delete something for good, or write to someone | Me, every time |
| Type a password | Me only. The agent never does |

The rules, my past choices and the words I never use are written down. The agent reads them at the start of each session.

## One real request, start to finish

24 December 2026, times in UTC. The "My job" section of the home page was hard to understand.

| Time | What happened |
|---|---|
| 07:20 | I ask for a new version: explain how I work, keep the same animation |
| 07:31 | A preview is ready, in five steps |
| 07:32 | I say yes. It goes online |
| 07:40 | On mobile, I see the text covering the animation. The agent's tests had missed it |
| 07:42 | The fix is saved, then goes online |

The last two lines matter most. The tests passed and the page was still wrong. That is why a person stays in the loop.

## What I would change for a client

Here, "ask me before publishing" is a written rule. The agent follows it, but nothing technical stops it from publishing. For my own site, I accept that: a mistake is quick to undo.

For a client, I would ask for a real lock:

- the agent proposes, and cannot publish by itself;
- a named person approves in GitHub before anything goes online;
- its access is limited to the one project it works on;
- the client's technical team holds the keys and can stop it at any time.

The client also chooses the model and where it runs.

The site's code and my full rules stay private. To see a demo where approval is built into the code, look at [human-approval-agent](https://github.com/uxdp/human-approval-agent).

**Designed by me, coded with Claude Code.**
