# Winston · AI workflow design and teaching

**Jamey · Winstonopen** &nbsp; | &nbsp; [View the one-page portfolio (PDF)](Winston-Portfolio.pdf)

I built Winston with AI coding assistance to help a creative team decide which video ideas to pursue. The project is also a way to teach a practical skill with ChatGPT or Claude. How do you spot a confident answer that goes beyond the evidence?

## Case study · The morning brief

A pitch can sound ready to publish before anyone has checked its sources. I designed Winston to separate the work into three decisions.

| Stage | What happens | What a person can check |
| --- | --- | --- |
| Pitch | A creative agent proposes two episode ideas. | Is each idea specific enough to research? |
| Critique | A second agent challenges the pitches. | Which claims still need evidence? |
| Decide | Winston presents the choices and waits. | Should either idea move to research? |

In a live session, the team completed four AI calls and stopped with two options for review. No research, production or publishing started from that brief.

**My role** included defining the workflow, setting approval rules and reviewing the results. I used Node.js, JavaScript and the Model Context Protocol (MCP). All 397 automated tests passed on Winston 1.23.3 in an isolated copy of the source.

## A 15-minute exercise for ChatGPT or Claude

Give participants this fictional policy. A standard repair costs £45. Express service adds £15. The shop confirms availability after inspection.

1. **Draft · 5 minutes.** Ask the assistant to answer a customer who wants an express repair by Friday for £50.
2. **Review · 5 minutes.** In a fresh chat, supply the policy and the draft. Ask the assistant to identify the evidence for each promise.
3. **Decide · 5 minutes.** Have a learner edit the reply and explain which details still need human confirmation.

A good answer quotes £60 for express service and leaves Friday unconfirmed. This is the same separation of drafting, review and decision used in Winston.

## What the exercise demonstrates

A second AI response can help identify mistakes. The learner still has to check the price list, correct unsupported promises and decide whether the reply is ready to send. That final decision is the skill I want participants to practice.
