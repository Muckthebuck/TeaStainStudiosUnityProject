# Audit & Production-Grade Improvement Plan — Chiki's Delivery Service

> **Status:** Draft for iteration in a Unity-capable environment.
> **Branch:** `copilot/audit-and-improve-game-code`
> **Author:** Initial audit by Copilot agent, 2026-05-19. No code has been changed yet — the plan below is intended to be reviewed and executed inside a Unity Editor session so that scene/prefab/serialized-field changes can be verified.

---

## 1. Repository Snapshot

- **Engine:** Unity **2022.1.9f1** (point release, no LTS — should be moved to a 2022.3 LTS).
- **Code:** ~2,600 lines of C# across 30 scripts in `Assets/Scripts/` + 2 stray files at `Assets/` root (`scr.cs`, `SubmissionInfo.cs`).
- **Scenes:** 11 scenes (`StartScene`, `LevelSelectMenu`, `Level1`–`Level5`, `Tutorial`, `Test Tutorial Level`, `Exploration`, `MovementTest`).
- **Origin:** University of Melbourne COMP30019 student capstone ("Tea Stain Studios"). `Assets/SubmissionInfo.cs` is graded and is explicitly marked **"Please don't modify anything below here."** It must remain untouched.
- **No CI, no tests, no `.editorconfig`, no `.gitattributes`, no asmdefs, no namespaces.**

## 2. Hard Constraints

These shape what is and isn't safely implementable without a Unity Editor:

1. **No Unity available in a code-only sandbox.** Cannot compile, run the game, run Play-mode tests, or open scenes/prefabs there. Every C# change ships unverified by a compiler unless executed in Unity.
2. **Scenes (`.unity`), prefabs (`.prefab`), animator controllers, and materials are Unity-binary YAML.** They reference scripts by GUID and serialized fields by name. **Renaming or removing any `[SerializeField]` field, public field, public method, or MonoBehaviour class silently breaks every scene/prefab/UnityEvent that references it** unless `[FormerlySerializedAs("oldName")]` is used and the GUIDs are preserved.
3. **`SubmissionInfo.cs` is graded** by Gradescope tests (per its comments) — must not be modified.
4. **No automated regression safety net exists.** Use Unity Play-mode + Edit-mode tests where possible after each change.

## 3. Findings — Bug & Quality Inventory

### 🔴 Tier A — Clear correctness bugs

| # | File | Issue |
|---|---|---|
| A1 | `MainMenuController.SaveSeed` | Reads input via `TextMeshProUGUI.text` (label) instead of `TMP_InputField.text`. The "trailing null char" workaround `Substring(0, length-1)` throws `ArgumentOutOfRangeException` on empty input — comment claims otherwise but it's wrong. |
| A2 | `CameraControl.LateUpdate` | Reads `transform.localRotation.x` and treats it as an Euler angle. That is the **Quaternion x component** (≈ sin(angle/2)), not degrees. The vertical look-clamp is mathematically broken; it just happens to "kind of" limit motion because both bounds are quaternion-scale. |
| A3 | `LevelsController.Update` & `ExitGame.Update` | Use `Input.GetKey("escape")` (held) with a 0.5s manual debounce. Pause-toggle is timing-fragile and can double-fire; `ExitGame` re-fires if escape held. Should be `GetKeyDown`. |
| A4 | `LevelsController.Update` | `Input.GetKey("c")` for camera switch — same held-key bug; switches repeatedly while held. |
| A5 | `PlayerControl.Update` line 170 | `state == PlayerState.Rise & rigidBody.velocity.y < 0` — bitwise `&`, not logical `&&`. Works for bool but is a code smell and bypasses short-circuit. |
| A6 | `PlayerControl.Start` | `playerAnimator = GetComponent<PlayerAnimator>()` overwrites the inspector-assigned `[SerializeField] PlayerAnimator playerAnimator;` — the serialized reference is dead. Same pattern with `collider` (no null check after `GetComponentInChildren`). |
| A7 | `PlayerControl` field 58 | `[SerializeField] private readonly float playerScaleFactor;` — `readonly` + `[SerializeField]` is contradictory; field is never used anywhere. Dead code. |
| A8 | `PlayerControl.MovePlayer` | Calls `TriggerIdle()`/`TriggerWalk()` **every FixedUpdate** instead of on state transition; spams `SetTrigger`/`ResetTrigger`. |
| A9 | `PlayerControl.Update` use-key branch | `FindObjectsOfType(typeof(InteractiveObject))` runs **on every use-key press** — O(N) scene scan instead of OverlapSphere or cached registry. |
| A10 | `mapBuilder.cs` line 3 | `using UnityEditor;` in a runtime MonoBehaviour. **Will fail to compile in non-Editor builds** (player builds strip `UnityEditor`). Unused — must be removed. |
| A11 | `mapBuilder.checkAllRot` | `var nrot = (skt.type == socketType.river0) ? 2 : NROT;` computed and never used; loop still iterates `NROT` regardless. River0 will get invalid rotations. |
| A12 | `mapBuilder.findIntersect` | Returns an empty list, never null, but callers check `validStates == null` — dead branch hides real failures. |
| A13 | `Respawner` | Doesn't reset held-object state or animator state. Player respawned mid-hold leaves orphan objects/animations. |
| A14 | `Goal.CompleteGoal` & `PlayerGoals.Start` & `PackageWinDetect.Start` | Use `GameObject.Find("LevelController" / "GoalController")` — slow, brittle, and `GoalA.cs` does it on every goal completion. |
| A15 | `InteractiveObject.Start` | `transform.Find("SpringOff")` hard-coded child name with no null guard → `NullReferenceException` if child missing or renamed. |
| A16 | `LevelsController.CompleteLevel` | After a non-best run, still writes nothing but reads `Level X Time` for display — correct if save existed, but logic relies on **two** PlayerPrefs keys staying in sync; only `Level X Time` is needed (medal can be derived). Brittle. |
| A17 | `PlayerControl.GroundCheck` | `Debug.Assert` runs every frame; performs 9 raycasts per frame regardless of state; allocates 3 new `List<>`s per frame (GC pressure). |
| A18 | `MainMenuController` & `LevelsController` | Volume default `0.5f` not persisted on first run (in MainMenuController) — inconsistent with sensitivity which does persist. |
| A19 | `KillZone` | Uses `OnCollisionEnter` not `OnTriggerEnter`; commonly inconsistent with how kill zones are configured in scenes (likely a trigger). Needs scene verification. |
| A20 | `LevelsController.Awake` | `PlayerPrefs.GetFloat("Sensitivity")` is implicit 0 on first run → sensitivity becomes 0.1, locking player's look — works but masks missing-key case (MainMenuController seeds it, but if user enters a level scene directly, sensitivity is 0.1). |

### 🟡 Tier B — Code quality / robustness

- **Empty dead scripts**: `scr.cs`, `LandscapeGen.cs`, empty `Update()` in `GoalController`. Per-frame no-op overhead and noise.
- **Naming**: classes `mapBuilder`, `socket`, `socketType`, `faceCam`, `miniMap`, `scr` violate C# PascalCase. Renaming breaks `.meta` GUIDs / scene refs unless done very carefully.
- **Typos**: `propogate` (×many), `prefapskt`, `naerest`, `radnom`, `Retrival`, `Movemnt`, `modle`, `cordRot` (could keep this one).
- **`using System.Reflection;`** in `mapBuilder.cs` — unused.
- **No namespaces** — anything goes in global. Two `MonoBehaviour` classes are at `Assets/` root (`scr`, `SubmissionInfo` is fine because it's static).
- **GC churn**: `PlayerControl.GroundCheck` allocates lists per frame; `mapBuilder` allocates lists in inner loops. `Goal`/`PlayerGoals`/`PackageWinDetect` use `Find`.
- **No object pooling** for grass/topology/building floors — they're instantiated per generation.
- **No `[RequireComponent]` attributes** on MonoBehaviours that hard-depend on Rigidbody/Collider/Animator. Misconfigured scenes throw NREs instead of being caught by Unity inspector.
- **No `Input` abstraction** — direct `KeyCode` references throughout. Migration to Unity's new Input System would be a larger refactor.
- **`PlayerPrefs` cleartext** scores — trivially editable. Not a security issue per se, but no save-versioning means a future change can corrupt user saves.
- **Magic numbers**: spring constants (100/5), gravity proportion, offsets, etc., embedded in code.
- **Inconsistent `SerializeField` vs `public`** access modifiers; some fields are `public` only for inspector visibility.

### 🟢 Tier C — Project hygiene & infra

- Unity version is **2022.1.9f1** (non-LTS, ~3 years old, security/perf fixes missing). Should pin to **2022.3 LTS**.
- No `.editorconfig` / `Directory.Build.props` / coding-style.
- No `.gitattributes` (no Unity Smart Merge, no LFS marking for large binaries — but project doesn't have huge bins).
- No `asmdef` files — every script recompiles for every change.
- No CI workflow. A `GameCI` GitHub Action could at least verify the project compiles per push.
- `README.md` is the team's submission report (58 KB); no developer/contributor docs.
- No issue/PR templates.
- `Assets/scr.cs` and `Assets/SubmissionInfo.cs` in the wrong place (not under `Assets/Scripts`). `SubmissionInfo.cs` must stay where it is (Gradescope path). `scr.cs` is empty.

### ⚪ Requires opening in Unity to audit

- Physics layers and collision matrix.
- Animator state machines (transition conditions, blend trees).
- Shader correctness (water/cloud), lighting/bake settings.
- Audio mixer routing.
- Scene-level UI/Canvas setup.
- Prefab references / missing scripts.
- Navmesh, build settings.

## 4. Phased Improvement Plan

Each phase ends with a commit on the working branch. After each plan refinement and after each implementation, run a multi-model review (sub-agents using different models such as Claude Opus, GPT-5.x, Gemini 2.5 Pro) and incorporate feedback before committing.

### Phase 0 — Plan approval
- Present this audit and plan. Wait for approval / changes before any code touch.

### Phase 1 — Safe critical bug fixes *(no behavior/scene-reference risk)*
Scope: fixes that change only function bodies, not field names, public APIs, or class names. Each fix targets a Tier-A bug.
- **A10**: Remove `using UnityEditor;` and `using System.Reflection;` from `mapBuilder.cs` (build-blocker for player builds).
- **A2**: Fix `CameraControl` vertical clamp to read the correct Euler angle (`transform.localEulerAngles.x` normalised to ±180°), preserving the same serialized fields.
- **A1**: Fix `MainMenuController.SaveSeed` to use `TMP_InputField` and remove the broken substring trick (verify field-type compatibility carefully; falls back gracefully if it's still a label).
- **A3, A4**: Replace `GetKey` with `GetKeyDown` in `LevelsController` and `ExitGame`; remove manual debounce timers (keep fields for back-compat to avoid scene churn).
- **A5**: `&` → `&&` in `PlayerControl`.
- **A6**: Remove the `GetComponent<PlayerAnimator>()` overwrite in `PlayerControl.Start` (respect the inspector reference). Add null check for `collider`.
- **A11**: Use the computed `nrot` to bound the rotation loop in `mapBuilder.checkAllRot`.
- **A12**: Remove the dead `validStates == null` branches.
- **A8**: Track previous animation state in `PlayerControl` and only call `TriggerIdle/Walk` on transitions.
- **A17**: Allocate `GroundCheck` lists once as fields; convert `Debug.Assert` to `#if UNITY_ASSERTIONS` guard.
- **A7**: Remove unused `playerScaleFactor` field (it's `private` and never used externally → safe). Leave anything `[SerializeField] private` that *is* read in code untouched.

**Validation:** Open in Unity 2022.x, enter Play mode for each level scene, verify pause/escape, camera switch, vertical look clamp, jump/glide/use, map generation in Exploration scene, level completion flow.

### Phase 2 — Safe robustness & performance fixes
- **A9**: Replace `FindObjectsOfType` in `PlayerControl` use-key with `Physics.OverlapSphere` using `groundMask` (or a new `interactableMask` left configurable, defaulting to everything to be safe).
- **A14**: Cache `LevelsController`/`GoalController` lookups in `Goal`, `PlayerGoals`, `PackageWinDetect` via lazy field caching.
- **A15**: Null-guard `transform.Find("SpringOff")` in `InteractiveObject` and surface a clear error.
- **A13**: Have `Respawner` notify a held-object detach on respawn (add a `UnityEvent` field, optional).
- **A18**: Persist default volume in `MainMenuController` on first run for parity with sensitivity.
- **A19**: After confirming `KillZone` colliders are triggers, swap to `OnTriggerEnter` (this requires scene confirmation — may be deferred).
- Delete genuinely dead empty scripts that are **not** referenced by any scene: this requires grepping their GUIDs against all `.unity`/`.prefab` files; if unreferenced, delete `scr.cs`, `LandscapeGen.cs`. If referenced, leave them.
- Add `[RequireComponent]` attributes (these are additive and safe — they only add warnings at edit-time).

### Phase 3 — Infrastructure & docs (zero gameplay risk)
- Add `.editorconfig` with the existing style (4-space indent, brace style observed).
- Add `.gitattributes` enabling Unity Smart Merge for `.unity`, `.prefab`, `.asset`, etc.; mark binary types.
- Add a **GameCI** GitHub Actions workflow that does a `Test runner` / build check on push so future PRs catch what this sandbox can't.
- Add `CONTRIBUTING.md`, `docs/architecture.md`, `docs/controls.md` summarising structure and gameplay (already implicitly documented in README).
- Add issue/PR templates.
- Note in `README` the recommended Unity LTS upgrade with a step-by-step (do *not* automatically change `ProjectVersion.txt`; that breaks the project for anyone without that LTS installed).

### Phase 4 — Targeted code-quality cleanups (low risk, no public API change)
- Fix typos **only in private identifiers and comments** (e.g., `propogate` → `propagate` in `mapBuilder` private methods). Public methods (`GoalRetrival`) stay or get a wrapper for back-compat.
- Add XML doc comments to public APIs.
- Replace `GameObject.Find` patterns flagged in A14.

### Phase 5 — Larger refactors (do these inside Unity Editor)
These need a Unity environment for verification and would otherwise risk silent breakage:
- Renaming public/serialized classes (`mapBuilder` → `MapBuilder`, etc.) requires `[FormerlySerializedAs]` + scene re-save under Unity.
- Migration to the new Input System.
- Save-data versioning, encryption, atomic writes.
- Object pooling for procedural generation.
- Asmdefs and namespaces (requires resolving all cross-references and rebuilding).
- Unity 2022.3 LTS upgrade (must be done in Unity Editor — `ProjectVersion.txt` edit alone won't migrate).

## 5. Iterative Review Workflow

For each phase:
1. **Plan refinement** → spawn 2 review sub-agents using different models (e.g. GPT-5.x + Gemini 2.5 Pro) to critique the phase plan. Iterate up to twice.
2. **Implement** the phase as small, individually reviewable edits.
3. **Implementation review** → spawn 2 review sub-agents to do a focused code review (correctness, no unintended scene-binding break, no regression). Iterate until clean.
4. **Run `codeql_checker`** for any non-trivial change.
5. **Open in Unity, Play-mode smoke-test** the affected scenes.
6. **Commit + push**, then move to next phase.

## 6. Open questions to resolve before Phase 1

1. **Scope ceiling**: Confirm Phase 5 items (LTS bump, naming refactors, input-system migration, object pooling) stay deferred until in-Unity verification is available.
2. **`SubmissionInfo.cs`** stays untouched (graded). Confirm.
3. **README.md** is the team's submission report. Add new dev docs as separate files (`docs/*.md`, `CONTRIBUTING.md`) and leave `README.md` alone? Or fold a "Developer Guide" section into it?
4. **`scr.cs` / `LandscapeGen.cs`**: only delete if their GUIDs are not referenced in any scene. Confirm OK to delete in that case.
5. **CI**: OK to add a GameCI workflow targeting Unity 2022.3 LTS (will need a `UNITY_LICENSE` secret added later — workflow can be a draft that doesn't run until the secret exists)?

---

## Appendix A — Quick reference: files touched per phase

| Phase | Files |
|---|---|
| 1 | `Assets/Scripts/mapBuilder.cs`, `Assets/Scripts/CameraControl.cs`, `Assets/Scripts/MainMenuController.cs`, `Assets/Scripts/LevelsController.cs`, `Assets/Scripts/ExitGame.cs`, `Assets/Scripts/PlayerControl.cs` |
| 2 | `Assets/Scripts/PlayerControl.cs`, `Assets/Scripts/GoalA.cs`, `Assets/Scripts/PlayerGoals.cs`, `Assets/Scripts/PackageWinDetect.cs`, `Assets/Scripts/InteractiveObject.cs`, `Assets/Scripts/Respawner.cs`, `Assets/Scripts/MainMenuController.cs`, `Assets/Scripts/KillZone.cs`, possibly delete `Assets/scr.cs`, `Assets/Scripts/LandscapeGen.cs` |
| 3 | `.editorconfig`, `.gitattributes`, `.github/workflows/ci.yml`, `CONTRIBUTING.md`, `docs/architecture.md`, `docs/controls.md`, `.github/ISSUE_TEMPLATE/*`, `.github/PULL_REQUEST_TEMPLATE.md` |
| 4 | `Assets/Scripts/mapBuilder.cs` (typos in private methods/comments), XML docs across all `Assets/Scripts/*.cs` |
| 5 | Entire project (do not start without Unity Editor) |

## Appendix B — How to resume in a Unity-capable environment

1. Check out branch `copilot/audit-and-improve-game-code`.
2. Open the project in Unity 2022.1.9f1 (or follow Phase 5 LTS upgrade first).
3. Pick a phase from §4 and start with the **plan refinement** step in §5.
4. After each fix, smoke-test the relevant scenes from Appendix A.
5. Commit and push small batches; do not bundle multiple phases into a single commit.
