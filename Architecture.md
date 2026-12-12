# Why a sequential runner was enough

The documentation task reads a few sources, asks for a comparison and writes a report. I tried LangGraph and CrewAI in [controlled runs](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/org-memory/notes/lesson-frameworks.md). For this sequence, a Python loop and a configuration file let me follow every step. I would revisit that choice if independent roles needed to work in parallel and resume from a shared checkpoint.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/agent-terrarium/cfafcb03ec948d7c90ace3ae1fb397b4e8da84cb/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/agent-terrarium/cfafcb03ec948d7c90ace3ae1fb397b4e8da84cb/docs/visuals/workflow.svg" alt="The runner records what happened. An external action requires a separate approval check.">
</picture>

## What happens during a run

| Stage | Design decision | Where to inspect it |
| --- | --- | --- |
| Read | Each input has a type and a size limit. The prompt tells the model to treat the supplied material as untrusted. | [Task configuration](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/configs/documentation.json) |
| Route | A step names its preferred route. If a command-line route returns no output, the runner can try an API and then a local model. | [Runner](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/engine.py) and [model clients](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/brain.py) |
| Record | The outbox holds a readable report and a structured receipt. The receipt includes input status, step outcomes and hashes of the configuration and report. | [Runner tests](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/test_departments.py) |
| Decide | An external request needs the matching approval phrase. Only permitted programs may execute. A limited set of internal actions can opt into one-click approval. | [Request writer](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/approvals.py) and [decision service](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/live.py) |

## If every model route fails

A report that says “no discrepancies” would be misleading when no model completed the task. The runner writes an availability notice and records the failed routes. It skips the steps that would turn the output into new memory proposals or completed tasks.

An operator should inspect the step status before using the report. A matching file hash establishes which version was reviewed. Judging whether the suggestion is right still requires comparing it with the original inputs.

## What the public edition demonstrates

The [console generator](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/console.py) can display synthetic history without connecting to a deployed service. The [approval tests](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/test_live.py) exercise the separate decision service. Neither example requires publishing a document.

[Home](https://github.com/NavidBroumandfar/agent-terrarium/wiki) · [Run the checks](https://github.com/NavidBroumandfar/agent-terrarium/wiki/Walkthrough)
