# Mixin

Use this reference when planning, changing, or diagnosing a Mixin. Use the project's resolved Minecraft, loader, mappings, Mixin version, and target mod version where applicable.

## 1. Choose the extension point

Trace the behavior from its actual entry point to the state change. Check existing hooks, loader events, host APIs, and data configuration for the required timing, data, and runtime side. Use a supported extension point that covers the behavior. If the need is member access, follow the project's conventions and choose a supported access mechanism such as an accessor, invoker, access transformer, or access widener as applicable. Use behavioral injection when the required change belongs inside an existing execution path and the supported hooks leave a concrete gap.

## 2. Confirm the target and implement the smallest change

- Find the target in the resolved source or class file. Check the declaring class, method descriptor, callers, and success and failure branches. Disambiguate overloads and verify where state is committed. If the relevant source or bytecode is unavailable, identify the missing evidence before committing to an injection point.
- Match the operation to the change. Use a callback to observe an execution point, an argument modifier for a specific argument, or a wrapper for an operation that still needs to run, where the existing toolchain supports it. Keep gameplay rules in the owning system. When cancelling, redirecting, or overwriting behavior, account for the original side effects and other mods that use the same path.
- Explain what an `ordinal`, instruction shift, or captured local selects when the injection depends on it. Confirm candidate instructions in bytecode when source is ambiguous. Keep a required hook's injection checks in place and investigate mismatches using the actual runtime target.
- Verify that the loader registers the Mixin config and that the mixin is listed for the intended physical side. For server-owned state, verify the logical side at the execution point too. Check the built JAR for the config and any mapping artifacts the toolchain requires.

## 3. Verify application and behavior

Follow [Review](review.md) for build, startup, and authorization for testing in-game. Check the affected path and a branch that should keep its original behavior. Startup verifies initialization. A gameplay result requires triggering the path that loads and uses the target. When reviewing a release, repeat the relevant checks using the installable JAR.

If the hook fails to apply, start with the first actionable error and check config registration, target availability, handler signature, mappings, and instruction matches. If the hook applies but the behavior differs, trace the caller, branch, and side that actually ran. Inspect transformed bytecode with the project's debug options when logs and resolved source leave the mismatch unexplained.

## Examples

**Reward a successful operation once.** Suppose a target method returns `false` on denial and `true` after committing on two different paths. A callback at `RETURN` can observe both successful paths and grant only when the verified return value signals success. `TAIL` selects the final return instruction and would miss the earlier successful return in this case. Verify that the normal and early successful paths each add one reward and that denial adds zero. Check the reward through the actual action that calls the target. [Mixin injection points](https://github.com/SpongePowered/Mixin/wiki/Injection-Point-Reference#beforereturn)

**Apply compatibility only when an optional mod is present.** Reuse the project's optional-integration mechanism where available. If it uses `IMixinConfigPlugin`, use `shouldApplyMixin` to decide whether to apply the compatibility mixin to its target class, using a presence check valid at that stage. Keep optional target types out of the early plugin's dependencies. Test startup and the base path without the mod. With a supported version installed, trigger the integration and verify its result. [Mixin config plugin contract](https://github.com/SpongePowered/Mixin/blob/master/src/main/java/org/spongepowered/asm/mixin/extensibility/IMixinConfigPlugin.java)

## References

- For annotation contracts and diagnosis, use [Mixin callback injectors](https://github.com/SpongePowered/Mixin/wiki/Advanced-Mixin-Usage---Callback-Injectors), the injection point reference above, and [debug properties](https://github.com/SpongePowered/Mixin/wiki/Mixin-Java-System-Properties). Confirm details against the resolved version.
- For loader registration, consult the target loader's versioned docs. [NeoForge Mixin configuration](https://docs.neoforged.net/docs/gettingstarted/modfiles/#mixin-configuration-properties)
- For a Chinese introduction to annotation names, callback structure, and descriptors, see [IAFEnvoy's Mixin tutorial](https://docs.iafenvoy.com/zh/docs/tutorial/mixin/). Verify syntax and injection semantics against the upstream contract and the project.
