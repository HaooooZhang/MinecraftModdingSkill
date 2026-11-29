# Gameplay testing

## Choose the smallest test that exercises the path

1. Start with one normal path affected by the change. Add a failure, repeat, or restart case when it covers a concrete risk. Include additional players or optional dependencies when the behavior depends on them.
2. Before running a case, write down its initial state, trigger, expected result, and observation point. Record the actual result after execution. Use the same format for a player checklist and an automated run.
3. Use commands, fixtures, or a snapshot to prepare the initial state. Exercise the behavior through the entry point the case promises to check. For example, spawn an item and let the game handle pickup. To test a menu button, send input through the menu. A command that performs the selection proves the command path. If a case promises that an event fired, observe the event directly. Add state checks at the points where behavior can diverge.

## Choose an execution method

- Use a player checklist or direct game interaction for a short, observable path. Include setup, steps, and what the player should see.
- Reuse the project's GameTest or equivalent for behavior that can be reproduced within the game runtime. Reuse commands or a datapack when they can set up the scenario, trigger the intended path, and expose the relevant state.
- Use an existing client driver or process script when a case needs repeated restarts, multiple clients, repeatable UI input, or different dependency combinations. Add new automation only when repeated execution or a concrete observation problem warrants it.

## Keep automated cases reproducible

Record the Minecraft, loader, and dependency versions, settings, and fixture. Use isolated test data. Carry a world and player identities across runs when the case requires continuity. For release verification, use the final installable build and the dependency combinations relevant to the release.

Wait for observable readiness with a timeout. Read evidence produced after the action so stale logs cannot satisfy the assertion. Check state before retrying any action that might already have granted a reward or charged a cost. Keep reusable fixtures and reproduction steps in the project when the regression will be run again.

For a quest integration, for example, split the scenario at the points where behavior diverges. The first item unlocks the chapter without granting a reward. The second completes the quest and grants the first reward. A teammate who reconnects receives shared progress and keeps their personal reward record empty. Each step has a separate result, even when all three can be exercised in one session.
