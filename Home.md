# Agent Operations Console

**The agent has drafted a correction to the README. Who gets to publish it?**

I wanted a recurring documentation check that I could leave running while I worked on something else. A useful report would quote the outdated line and propose a replacement. Deciding whether to publish the change would still be my job.

This wiki follows two parts of the public [Agent Terrarium repository](https://github.com/NavidBroumandfar/agent-terrarium). The runner prepares a local report. A separate service handles requests for actions that require a decision. A report can exist without an approval request.

| If you want to… | Start here |
| --- | --- |
| See what an operator sees | [Open the sample console](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/docs/screenshots/console-overview.png). The data is synthetic. |
| Check whether a task actually ran | [Read a receipt and run three approval tests](https://github.com/NavidBroumandfar/agent-terrarium/wiki/Walkthrough). |
| Understand the choice of Python over a framework | [Inspect the design decisions](https://github.com/NavidBroumandfar/agent-terrarium/wiki/Architecture). |

## What to look for

A task can produce a file even when the model step was skipped. An operator can approve a request even when there's no program attached to it. In both cases the next question is the same. **Which record shows what actually happened?**

The [documentation configuration](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/configs/documentation.json) defines the assignment. The run receipt identifies the steps taken. The approval service returns a separate result for execution.

[Repository](https://github.com/NavidBroumandfar/agent-terrarium) · [Walkthrough](https://github.com/NavidBroumandfar/agent-terrarium/wiki/Walkthrough) · [Architecture](https://github.com/NavidBroumandfar/agent-terrarium/wiki/Architecture)
