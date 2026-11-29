# Review

Compare the current Design or maintenance baseline, Plan, and actual changes. Review the full change for scope, ownership, and consistency across code, resources, data, and dependencies. Verify important APIs or behavior using the [technical and style baseline](technical-baseline.md). A standalone Review reports findings first. Fixes follow user authorization.

## 1. Validation levels

| Level | What to verify | Evidence |
| --- | --- | --- |
| 1. Build and startup | Run the standard build and existing applicable code tests. Start the development client when the project has a client run target, and start the dedicated server when the change affects it. | Build and test outcomes, the client main menu or a clear initialization-complete log, and the server-ready log where applicable. |
| 2. World entry | Enter a test world. When joining a dedicated server matters, connect a client and verify that it enters the world. | An observed world load, or logs that establish that the player has entered the world or joined the server. |
| 3. Gameplay | Exercise a specific behavior through its real entry point and check the outcome. | Observed or asserted results for that scenario, such as a reward, a persisted value, or the state seen by a second player. |

Attempt level 1 by default. Use the project's documented build and test commands. Run existing applicable JUnit or other code tests with the build or through the project's test task. When the build already covers them, check the task or test report and reuse that result. Add a code test when required by the project or when it captures a specific regression, such as a calculation boundary, a repeated refund, or a configuration write. A running process alone is insufficient startup evidence. Use the authorization below for any build task that also runs world-entry or gameplay checks.

## 2. World entry and gameplay authorization

Look for existing test entry points and check whether the available tools can exercise the requested path. Computer use, game commands, client drivers, and scripts are options when they cover the behavior being tested. For gameplay execution or regression setup, read [Gameplay testing](gameplay-testing.md).

Run applicable level 2 and 3 checks within authorization given in the conversation or in standing repository instructions from the project maintainer. A test script or fixture shows what can be run. Look for explicit authorization to use it in the intended environment.

When a runnable in-game check is needed and authorization is missing, ask before executing it. Use the host's question mechanism when available or ask in chat. Name the checks and the world or server to be used. Reuse approval for checks it already covers. For a routine handoff without authorized in-game checks, give the player a short checklist. If a tool or environment is missing, report the gap and give reproducible steps for the affected checks. Player feedback remains the source for judgments about presentation, feel, and experience.

## 3. Report and resume

Report structural review, build, code tests, startup, world entry, and gameplay results according to scope. Distinguish passed assertions, failed assertions, checks blocked by the environment, and checks pending player testing. Describe the entry point you exercised and the evidence for each result. Starting a dedicated server, joining it, and synchronizing state between players each requires its own evidence.

Diagnose errors tied to the change and recheck authorized fixes. Keep specialized work proportional to the change. Use the existing process arrangements and preserve the user's running game instances.

Record the iteration scope and baseline, the tested build or implementation, any pending cases, and player feedback in the existing Plan or handoff. On resumption, confirm which build and actions the feedback covers. Recheck affected behavior after changes and reuse evidence that still applies.

Route implementation deviations to Development, technical approach changes to Plan, and mechanism or architecture decisions to Design. When reviewing player feedback, compare the observed behavior with the accepted Design before routing it.
