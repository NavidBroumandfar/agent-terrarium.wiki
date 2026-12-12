# Did the agent run, and did anyone authorise an action?

Use a fresh checkout of [agent-terrarium](https://github.com/NavidBroumandfar/agent-terrarium) with Python 3 and Bash. The following examples require no model account. Run each block from the repository root.

## 1. Follow the documentation task

The [task definition](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/configs/documentation.json) asks a technical writer to compare the README and status notes with a digest of recent work. Some inputs may be missing in a fresh checkout. Check which ones the runner found.

```bash
scripts/runtime/deptctl run documentation --dry-run
python3 - <<'PY'
import json
from pathlib import Path

directory = Path(".runtime/departments/documentation/outbox")
run = json.loads((directory / "receipt.json").read_text())
print([(item["name"], item["empty"]) for item in run["input_status"]])
print(run["steps"])
assert run["dry_run"] is True
assert run["steps"][0]["skipped"] == "dry_run"
assert run["external_effects"] == 0
assert (directory / "latest.md").is_file()
PY
```

The runner writes local files under `.runtime/`. The `tech-writer` step is marked `dry_run`. You have verified the task configuration, input discovery and local output path. Evaluating a proposed correction would require a run that generated one.

## 2. Check three approval outcomes

These [service tests](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/services/departments/test_live.py) create their own requests in temporary directories. The dry run above never sends a request to this service.

```bash
(
  cd services/departments
  python3 -m unittest -v \
    test_live.HandleActionTests.test_approve_external_phrase_mismatch_stays_pending \
    test_live.HandleActionTests.test_approve_external_correct_phrase_moves_to_approved \
    test_live.HandleActionTests.test_approve_with_no_executor_reports_none
)
```

| Input | Result to check |
| --- | --- |
| Incorrect phrase | The service returns 403. The original request remains pending. |
| Correct phrase | The record moves to the approved directory with an approval timestamp. |
| Correct phrase, no program attached | Approval succeeds and the execution status is `none`. |

The last case is why I check the execution result separately before saying an action happened.

## 3. Explore the operator view

Use a **second disposable checkout** for the [demo generator](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/scripts/demo/seed_demo.py). It replaces local demo state, including receipts. Keep the first checkout if you want to compare its dry run.

```bash
python3 scripts/demo/seed_demo.py
scripts/runtime/deptctl console
```

Open the HTML path printed by the console command. The sample shows 13 fictional departments. Pick a pending request and compare it with a completed report. The [memory view](https://github.com/NavidBroumandfar/agent-terrarium/blob/main/docs/screenshots/console-memory-graph.png) also shows which proposed notes still need review.

[Home](https://github.com/NavidBroumandfar/agent-terrarium/wiki) · [Why the runner is sequential](https://github.com/NavidBroumandfar/agent-terrarium/wiki/Architecture)
