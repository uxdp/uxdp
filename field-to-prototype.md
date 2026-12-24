# From field interviews to a working prototype, with agents

[Version française](field-to-prototype.fr.md)

For 15 years I did product design by hand: listening to recordings, sorting notes, comparing products, drawing screens, building the slides. Agents can now do most of that production work.

**What stays with me is the part that decides if the tool will be used: understanding the job, choosing the problem, and checking that the screen really helps.**

Today, as an AI Forward Deployed Engineer, I bring this to product teams at the start of a project: they get something to click before anyone pays for a full build.

## The chain

```mermaid
flowchart TD
  A["I meet the people who do the work"] --> B["Agent: transcribes and sorts the recordings"]
  B --> C["I check the quotes and choose the problem"]
  C --> D["Agent: compares existing products"]
  D --> E["Agent: builds the screens from the design system"]
  E --> F["I check that it fits the job"]
  F -->|Not yet| E
  F -->|Yes| G["The team tries it"]
  G --> H["Agent: prepares the summary and the slides"]
```

## Who does what

| Step | What the agent does | What I do |
|---|---|---|
| **Field feedback** | Transcribes the audio, groups what comes back often, keeps the exact quote and where it was said | I run the interviews, then check the quotes against the recording |
| **Benchmark** | Looks at how other products solve the same problem, with links and screenshots | I choose what is worth keeping. We take ideas, we do not copy |
| **Screens** | Takes the components from the design system and builds the screen on its own | I check the rules of the job, the exceptions, and what happens when something goes wrong |
| **Prototype** | Links the screens into something people can click | I put it in front of real users and watch |
| **Report** | Gathers the key insights in a PowerPoint, each one tied to its source | I decide what we recommend, and I present it |

## Why the design system comes first

Without one, an agent invents a new button on every screen. With one, it works with the same pieces as your team: the same components, the same names, the same rules.

If a component is missing, the agent says so. It does not make one up. Someone on the team decides.

## What an agent gets wrong

- **A clean screen can still be the wrong screen.** It may look finished and miss the one exception that happens every day.
- **A summary can smooth things over.** The person who disagreed with everyone else is sometimes the one who was right. That is why each insight keeps its quote.
- **It has not been in the room.** It did not see the person hesitate, or open a paper notebook because the tool was too slow.

## With recordings of real people

People agree before they are recorded. Names are removed before the analysis. When the recordings must not leave the company, the work can run on a local model.

## What the team keeps

The sorted feedback with its sources, the benchmark, the prototype, the slides, and the instructions given to the agents, so the team can run it again without me.

See also: [how I follow an agent from my phone](remote-agent-workflow.md).
