# From a job description to an agent: screens without waiting for a designer

[Version française](job-description-to-agent.fr.md)

A project manager needs a screen for Thursday. A developer needs a form that looks like the rest of the product. There is no designer, or the only one is busy for three weeks.

I can set up an agent for that. They describe what they need, and the agent builds the screen in Figma with the components your company already uses.

**The rules come from someone who did this job for 15 years. The agent makes the screens. The judgement stays with the UX designer.**

This is an offer and a method, not a client case.

## I start from the job description

A job description mixes tasks with judgement. I read it line by line with the team, and sort it. For a product designer, it often looks like this:

| In the job description | Who takes it | Why |
|---|---|---|
| Build screens in Figma from the design system | **Agent** | The pieces and the rules already exist |
| Prepare the variants: empty, error, loading, mobile | **Agent** | Repetitive, and often forgotten |
| Link the screens into a clickable prototype | **Agent** | Quick to make, quick to throw away |
| Look at how other products do it | **Agent, then a person** | The agent collects, someone chooses |
| Check consistency and accessibility | **Agent, then a person** | The agent finds many problems, not all of them |
| Add or change a component in the design system | **Person** | It affects every product |
| Meet users and understand their work | **Person** | You have to be there |
| Decide what to build, and what to drop | **Person** | Someone must answer for it |

The same sorting works for other jobs. Only the lines change. [Here is the list for seven common jobs](tasks-agents-can-take.md).

## How a project manager or a developer uses it

1. **They describe the need.** Who uses the screen, to do what, and what can go wrong. If something is missing, the agent asks.
2. **The agent builds it.** In a draft file in Figma, with your components, your colours and your spacing.
3. **It says what it did not know.** Missing component, unclear rule, case not covered: it writes a list instead of guessing.
4. **They test it.** They click through it with someone who does the job.
5. **A person approves.** Nothing goes into the official file or to development before that.

## The limits I set

- It works on drafts. It never changes the design system.
- It uses existing components. If one is missing, it stops and says so.
- It opens only the files it is given.
- Every screen names the person who asked and the person who approved.

## When you still need a designer

- The product is new and there is no design system yet.
- The problem is not clear, so a screen would only hide it.
- The journey is sensitive: payment, health, or a decision about a person.
- Users are lost and nobody knows why.

If you have a designer, the agent takes the repetitive screens off their desk, and they set its rules. If you have none, I bring that judgement at the start: I set the first rules with you, and I tell you when to call a designer.

## What you need before we start

- A design system, even a small one, with named components. If you have none, we begin there.
- A Figma plan that allows an agent to edit files. [Figma lists the conditions](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas), and says the result may need review and cleanup.
- Five to ten past screens you are happy with, to check the agent against.

See also: [from field interviews to a prototype](field-to-prototype.md), for the work that comes before the screens.
