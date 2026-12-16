---
name: editing-mbdt-board-init
description: "Use when the user asks to view, list, dump, show, inspect, add, remove, enable, disable, reorder, reprioritize, comment, annotate, or edit any board-init component entry (`Mcu_Init`, `Port_Init`, `Adc_Init`, `Gpt_Init`, etc.) in the MBDT Board Initialization sequence of a Simulink model targeting any NXP MBDT platform (S32K3), including editing a component's Code block, Headers, Priority, or Enabled flag, or inserting/modifying lines inside `if`, `while`, or `#if` bodies in `mbdt_board_init.c` -- driven exclusively via the `mbdt_board_init` MCP tool (action='get' to read, action='set' to edit/insert). Do not activate for general Simulink block editing, slbuild, S32DS project setup, S32CT or EB tresos AUTOSAR configuration, PIL COM port setup, FreeMASTER integration, or Hardware Implementation pane parameters; activate only when the explicit subject is the `mbdt_board_init.c` initialization sequence or its component entries."
license: LA_OPT_Online Code Hosting NXP_Software_License
metadata:
  author: NXP
  version: "1.2.0"
  product: nxp-mbdt
  tags: '[mbdt, board-init, configuration]'
---

# Editing the NXP MBDT Board Initialization Sequence

Use this skill to **read or modify the Board Initialization sequence** of a Simulink model targeting any NXP MBDT platform. The sequence is the ordered list of component init calls (`Mcu_Init`, `Port_Init`, `Adc_Init`, ...) that MBDT emits into `mbdt_board_init.c` during code generation.

This skill is **deliberately thin**: it points the agent at the single MCP tool that encapsulates the whole read/write protocol -- platform detection, namespace resolution, two-layer persistence, canonicalization, and stale-GUI detection. **Do not** drive any of that machinery yourself via `evaluate_matlab_code`; the tool exists precisely so callers don't have to.

## One Tool, Two Actions

The former `get_mbdt_board_init` and `set_mbdt_board_init` tools are now a **single tool**, `mbdt_board_init`. All arguments are **positional**, in this fixed order:

```
mbdt_board_init(action, modelName, componentName, detail, field, valueJson)
```

| # | Argument | Required | Default | Used by |
|---|---|---|---|---|
| 1 | `action` | yes | -- | both: `'get'` (read) or `'set'` (edit/insert) |
| 2 | `modelName` | yes | -- | both |
| 3 | `componentName` | `set`: yes; `get`: only with `detail='component'` | `''` | both |
| 4 | `detail` | no | `'summary'` | `get` only (ignored by `set`) |
| 5 | `field` | `set`: yes | `''` | `set` only |
| 6 | `valueJson` | `set`: depends on `field` | `''` | `set` only |

Unused slots are filled with a placeholder: `''` for `componentName`, `field`, `valueJson`; `''` or `'summary'` for `detail`. Through the MCP tool, simply omit the properties you do not need -- the server fills in the defaults.

> **Annotation note.** Because this single tool can mutate the model (`action='set'`), it is annotated as **destructive** and **non-idempotent** (a `Custom` insert appends a new entry on every call). `action='get'` performs no write, but shares the tool's annotation, so some MCP clients may surface a confirmation prompt on reads. This is expected.

## Contract: Read First, Then Edit One Field

1. **Read** with `mbdt_board_init('get', modelName, componentName, detail)`. Returns a struct with `components` -- a struct array, one entry per init component (`Mcu`, `Port`, `Adc`, ...) -- and additionally **prints a human-readable view of the sequence to stdout** as a side-effect. The print is controlled by `detail` (`summary` / `full` / `component` / `none`) and exists precisely so the agent can see component Names, Priorities, Headers, and Code lines **in one call**, without a follow-up `evaluate_matlab_code` to unfold the struct. See [Choosing a Detail Mode](#choosing-a-detail-mode) below.
2. **Edit** with `mbdt_board_init('set', modelName, componentName, '', field, valueJson)`. Each `set` call targets **one component** and overwrites **one field** (`Code`, `Header`, `Enabled`, `Priority`) or **inserts** a new entry (`field='Insert'`). Every other component, the `Skipped` sentinel, and every `Tokens` map are preserved verbatim.

The returned struct from `get` is **byte-identical regardless of `detail`** -- the parameter only changes what gets printed.

## When to Use

- View / list / dump / show / inspect the board init sequence, any entry's Code, Headers, Priority, or Enabled flag.
- Add / remove / enable / disable / reorder / reprioritize / comment / annotate / edit an entry.
- Insert lines anywhere in a Code block, including the middle of `if`/`while`/`#if` bodies.
- Insert a new `Custom` freeform block, or a catalog component already present in the model's project.

## When NOT to Use

- The user wants to **change the target MCU / hardware part / configuration template** -> use `setting-mbdt-target-mcu`. That regenerates the sequence; pre-editing entries about to be replaced is wasted work.
- The user wants to **open the external configuration tool (S32CT / EB tresos)** -> use `opening-mbdt-config-tool`. The board init sequence calls components' `_Init` functions; it does not configure their parameters.
- The user wants to set any other **Hardware Implementation field** (PIL, Clocking, Build, peripheral options, ...) -> use `setting-mbdt-model-params`.
- The user wants to **add custom C source files, include paths, or Custom Code pane content** -> use `inserting-mbdt-custom-code` (it calls this tool for the Board Init part).
- The user wants to **trigger code generation** and inspect `mbdt_board_init.c` on disk -> that is a build action. This skill operates on the template the build uses, not on the build output.
- The user wants to **add a component that is not in the platform's `BoardInitData` catalog** -> use `field='Insert'` with `componentName='Custom'` for freeform user code; a catalog component that is not in the model's configured project cannot be added (`mbdt_board_init:NotInProject`).

## Workflow

1. **Identify the model.** If unspecified, use the currently focused MBDT-targeted Simulink model; if multiple are open, ask which one.

2. **Always read first, with the right `detail` mode.** Call `mbdt_board_init('get', modelName, componentName, detail)` to obtain the live sequence. Pick `detail` per [Choosing a Detail Mode](#choosing-a-detail-mode):
   - `'summary'` (default) for structural edits (toggle `Enabled`, change `Priority`, append to `Header`) -- the printed table carries everything you need. Call as `mbdt_board_init('get', modelName)`.
   - `'component'` when the user already named the component to edit (e.g. *"add a comment to the Mcu init"*) -- prints just that one component's `Header` and full `Code` cellstr line-by-line. Call as `mbdt_board_init('get', modelName, 'Mcu', 'component')`.
   - `'full'` when the user has not yet named the component and the edit will touch `Code` contents (e.g. *"find which component initializes the watchdog"*). Call as `mbdt_board_init('get', modelName, '', 'full')`.
   - `'none'` when the sequence has already been printed earlier in the same turn and you only need the return struct. Call as `mbdt_board_init('get', modelName, '', 'none')`.

   The return struct carries:
   - `platform` -- the MBDT family the tool auto-detected.
   - `source` -- `'customized'` (read from `nxp.settings`) or `'default'` (materialized via `gen_default_sequence`).
   - `components` -- struct array with `Name`, `Priority`, `Enabled`, `Header`, `Code`, `Tokens`. The first entry is the `Skipped` sentinel (`Priority=-Inf`, `Enabled=false`) and is excluded from `mbdt_board_init.c` emission; live entries are indices >= 2.
   - `gui_open` -- whether a Board Initialization AppDesigner dialog is currently open against this model.

3. **Resolve the user's intent against the live sequence.** Match the user's wording to a single component `Name` exactly. If ambiguous (e.g. "the CAN init" with both `Can_43_FLEXCAN` and `CanTrcv_43_AE` present), list candidates and ask -- never silently pick.

4. **Edit one field per call.** Call `mbdt_board_init('set', modelName, componentName, '', field, valueJson)`. To make several independent changes, issue several `set` calls (re-reading between them is cheap and keeps the agent's mental model current). There is no multi-field transaction: each `set` call is persisted and saved on its own. See "Recipes" below for the common shapes.

5. **Report.** Surface `applied=true` and, for `Insert`, `insertedPriority` / `insertedIndex`. If the earlier `get` reported `gui_open=true`, warn the user that any open Board Initialization dialog now shows out-of-date information and that closing + reopening it will show the new state.

## Canonicalization and Persistence

`gen_board_init_c` (the MBDT renderer that emits `mbdt_board_init.c`) walks `ModelComponents` in **storage order** and never re-sorts. After **every** successful `mbdt_board_init('set', ...)` write the stored array is canonicalized, regardless of which field was edited:

1. The `Skipped` sentinel is pinned at index 1 (`Priority = -Inf`).
2. Remaining components are sorted by `Priority` ascending.
3. Ties on `Priority` are broken alphabetically by `Name`, so multiple `Custom` blocks all at `Priority = Inf` have a deterministic emit order.
4. Empty / `NaN` `Priority` values are promoted to `Inf` before sorting.

The model is then saved with `save_system`, so the change survives a MATLAB restart. There is no opt-out -- every `set` saves. This canonicalization runs even on non-`Priority` edits, so any prior drift left in the store by the GUI or a manual `evaluate_matlab_code` is repaired by the next `set` write.

## Recipes

Each recipe reads with `action='get'` and edits with `action='set'`. Because the tool is field-based, mutate one field per `set` call. The 4th positional slot (`detail`) is unused by `set` and passed as `''`.

### Add a comment to a Code cellstr (anywhere)

```matlab
% Cheapest read for a known-target Code edit: 'component' mode prints
% Mcu's Code line-by-line with cell indices, so you know exactly which
% slice to use for the splice without a follow-up unfold call.
info = mbdt_board_init('get', modelName, 'Mcu', 'component');
idx  = find(strcmp({info.components.Name}, 'Mcu'), 1);
code = info.components(idx).Code(:);

% Top:
newCode = [{'/* reviewed */'}; code];
% Bottom:
newCode = [code; {'/* reviewed */'}];
% Middle (e.g. after line 5):
newCode = [code(1:5); {'/* checkpoint */'}; code(6:end)];

mbdt_board_init('set', modelName, 'Mcu', '', 'Code', jsonencode(newCode));
```

### Toggle Enabled

```matlab
% Structural edit -- the default 'summary' print is enough; no need to see Code.
mbdt_board_init('get', modelName);   % detail='summary' by default
mbdt_board_init('set', modelName, 'Spi', '', 'Enabled', 'false');
```

### Change Priority (move X before Y)

```matlab
% Structural edit -- the summary table shows every component's Priority.
info = mbdt_board_init('get', modelName);
iY = find(strcmp({info.components.Name}, 'Adc'), 1);
% Pick a value strictly below Adc's (and above Adc's predecessor if X must
% stay after it). Ties break alphabetically by Name, so a tie with Adc
% places X before Adc only when X sorts before 'Adc' alphabetically.
newPrio = info.components(iY).Priority - 1;
mbdt_board_init('set', modelName, 'Pwm', '', 'Priority', num2str(newPrio));
```

### Add a header

```matlab
info = mbdt_board_init('get', modelName, 'Mcu', 'component');
idx  = find(strcmp({info.components.Name}, 'Mcu'), 1);
hdr  = info.components(idx).Header(:);
if ~any(strcmp(hdr, 'MyDriver.h'))
    hdr = [hdr; {'MyDriver.h'}];
end
mbdt_board_init('set', modelName, 'Mcu', '', 'Header', jsonencode(hdr));
```

### Insert a new Custom freeform block

```matlab
% Priority may be a number or the string "Inf" (default when omitted).
% Do not use jsonencode(Inf) -- it produces null.
v = jsonencode(struct('Priority', 37, 'Code', {{'/* my init */'}}));
mbdt_board_init('set', modelName, 'Custom', '', 'Insert', v);
```

### Insert a catalog component present in the project

```matlab
% Default catalog priority:
mbdt_board_init('set', modelName, 'Adc', '', 'Insert', '{}');
% Override its priority:
mbdt_board_init('set', modelName, 'Adc', '', 'Insert', jsonencode(struct('Priority', 90)));
```

## Choosing a Detail Mode

The `detail` argument (4th positional) of `mbdt_board_init('get', ...)` controls **what gets printed to stdout** so the agent can see the sequence in one call instead of issuing a follow-up `evaluate_matlab_code` to unfold the returned struct. The returned struct is byte-identical regardless of `detail`; only the printed view changes. Pick the cheapest mode that exposes what the next step needs:

| `detail` | What gets printed | When to use |
|---|---|---|
| `'summary'` *(default)* | One-row-per-component table: `#`, `Priority`, `Enabled`, `Name`, `#Code` (line count), `#Header` (include count). The `Skipped` sentinel at index 1 is included so the agent's indexing matches the stored array. | Structural / metadata edits where Code line content is not needed: toggle `Enabled`, change `Priority`, reorder, append to `Header`. Also the right pick for "show me the board init sequence" or "which components are enabled?" Cheapest option. |
| `'component'` | The banner plus **one** named component's `Header` list and full `Code` cellstr line-by-line (with the cell index). Requires `componentName` (3rd positional). Raises `mbdt_board_init:MissingComponentName` if it is empty and `mbdt_board_init:UnknownComponentName` if it does not match a live entry. | Mid-Code edits where the target component is already known: *"add a comment to the Mcu init"*, *"insert a `goose was here` inside the PLL-lock `while` body"*, *"swap line 5 of Adc's Code"*. Second-cheapest option; preferred over `'full'` whenever the target is known. |
| `'full'` | The summary table plus **every** component's `Header` list and `Code` cellstr (Skipped sentinel skipped). | The user has not yet named the component but the next edit will touch Code contents -- e.g. *"find the component that calls `Mcu_DistributePllClock`"*, *"which init uses the LIN headers?"* Most expensive on context; only use when discovery genuinely requires it. |
| `'none'` | Nothing. | The sequence was already printed earlier in the same turn (e.g. the agent re-reads after a write to confirm and the user has already seen the table). Avoids printing the same payload twice. |

**Default to `'summary'`.** Step up to `'component'` only when about to mutate one named component's `Code`; step up to `'full'` only when discovery genuinely requires seeing every component's contents. Stepping down to `'none'` is appropriate only when something *else* in the same turn has already printed the same data.

## Defaults and Disambiguation

- If the user names a component ambiguously, list candidates (matched by `Name`) and ask. Don't silently pick.
- For *enable / on / true / yes / 1 / check* use `field='Enabled'`, `valueJson='true'`; for *disable / off / false / no / 0 / uncheck* use `valueJson='false'`.
- For "move X before Y": read the sequence, find Y's priority, set X's `Priority` to a value strictly below Y's (and above Y's predecessor if order relative to it matters). Equal priorities are legal -- ties break alphabetically by `Name`.
- For "add a comment" without a position hint, prepend (top of Code cellstr). For "annotate" / "mark" / "tag" likewise.
- For "insert inside the while": find the line containing the matching `{` and the line containing the matching `}`, splice into the slice between them. Show the agent's plan back to the user before writing, especially if the surrounding code is non-trivial.
- When several `Custom` entries exist, a non-Insert `set` on `componentName='Custom'` edits the **first** one in storage order (lowest Priority) and warns `mbdt_board_init:AmbiguousName`. Tell the user which one was edited.

## Examples

| User says | What the agent does |
|---|---|
| "Show me the board init sequence for `{model}`." | Calls `mbdt_board_init('get', modelName)` (default `detail='summary'`). The tool prints the per-component table directly; the agent relays it. Notes whether `source` is `'customized'` or `'default'`. |
| "Show me the Mcu init code." | Calls `mbdt_board_init('get', modelName, 'Mcu', 'component')`. The tool prints just that component's `Header` and `Code` cellstr line-by-line. |
| "Dump the full board init." | Calls `mbdt_board_init('get', modelName, '', 'full')`. Use sparingly -- expensive on context. |
| "Add a comment `/* reviewed */` to the Mcu init." | Reads with `mbdt_board_init('get', modelName, 'Mcu', 'component')`, prepends to the `Code` cellstr, calls `mbdt_board_init('set', modelName, 'Mcu', '', 'Code', jsonencode(newCode))`. Reports `applied=true`. |
| "Disable the Spi entry." | Reads (default summary), calls `mbdt_board_init('set', modelName, 'Spi', '', 'Enabled', 'false')`. |
| "Move Pwm before Adc." | Reads (default summary -- the table shows every Priority), computes a priority strictly below Adc's, calls `mbdt_board_init('set', modelName, 'Pwm', '', 'Priority', '<value>')`. |
| "Add a new `/* diag */` block at the end." | Calls `mbdt_board_init('set', modelName, 'Custom', '', 'Insert', jsonencode(struct('Code',{{'/* diag */'}})))`. Priority defaults to `Inf` (tail). |
| "Add the Gpt init back." | Reads; if `Gpt` is absent, calls `mbdt_board_init('set', modelName, 'Gpt', '', 'Insert', '{}')`. Surfaces `NotInCatalog` / `NotInProject` verbatim if raised. |
| "Insert a comment inside the PLL-lock while in Mcu." | Reads with `detail='component'` -- the printed Code listing shows the cell-index line numbers needed to locate the `{` and `}` of the `while` body. Splices the comment between them and writes via `field='Code'`. |
| "Open the Board Initialization dialog." | Out of scope -- use `setting-mbdt-model-params` on `(Hardware, Initialization_Configure)`. |

## Guardrails

- **Never fabricate runtime values.** Component names, priorities, header includes, init-function names, token maps, C code bodies, and file paths are never invented by the author or the agent. Every such value comes from a runtime discovery call (`mbdt_board_init('get', ...)` for the live sequence, `evaluate_matlab_code` against the `mbd_{family}.common.nxp.*` package). If discovery is unavailable, stop and ask the user. Any component name or code shown in this skill's examples is an illustrative placeholder, never an asserted catalog fact.

- **Always pass arguments positionally, in order.** The signature is `(action, modelName, componentName, detail, field, valueJson)`. Name-Value syntax (e.g. `'detail','full'`) is not accepted and would be misread as positional values. For `set`, fill the unused `detail` slot with `''`.

- **Never bypass the tool.** Do not call `nxp.settings.*`, `nxp.init.*`, `codertarget.data.setParameterValue('Initialization.Sequence', ...)`, or any other MBDT internal from `evaluate_matlab_code` for the *write* side. The tool handles platform detection, namespace resolution under `mbd_{family}.common.nxp.*`, two-layer write ordering, and canonicalization.

- **Never write the on-disk store directly.** `codertarget.data.setParameterValue(hCS, 'Initialization.Sequence', ...)` without first updating `nxp.settings` will be silently overwritten on the next GUI open. The tool always writes both layers in the right order; let it.

- **Never insert a catalog component that is already present.** `field='Insert'` of a catalog component already in the sequence raises `mbdt_board_init:DuplicateComponent`. Edit the existing entry instead, or use `componentName='Custom'` for a new freeform block.

- **Never re-run a `Custom` insert blindly.** `Custom` inserts always append -- there is no duplicate check. After a failure or an uncertain outcome, re-read with `get` and check whether the entry already exists before inserting again.

- **Never silently accept ambiguous component names.** If the user says "the CAN entry" and the sequence has multiple matches, list candidates and ask. `mbdt_board_init:UnknownComponent` rejects any Name not in the sequence, but it cannot disambiguate between two equally valid ones.

- **Always surface `gui_open`.** When the earlier `get` reported an open Board Initialization GUI, tell the user it is now stale after a `set`. The AppDesigner app caches `ModelComponents` at construction time and does not auto-refresh.

- **Never operate without verifying the target MBDT toolbox is installed.** `mbdt_board_init:NamespaceMissing` is raised by `get` when `mbd_{family}.common.nxp.*` is not on the path. Always `get` before `set`; report errors verbatim -- never substitute a different family's tools.

- **Never unfold the returned struct with `evaluate_matlab_code` just to see what is in it.** The `detail` argument exists precisely so the agent does not need a follow-up call to print `info.components(idx).Code{:}` or `{info.components.Name}`. Pick the right `detail` mode at read time -- `'summary'` for structural edits, `'component'` for known-target Code edits, `'full'` only when discovery genuinely requires it, `'none'` to suppress reprints.

- **Never invent a `componentName` for `detail='component'`.** It must match a `Name` returned by an earlier read (the `'summary'` table is the cheapest source). The tool raises `mbdt_board_init:UnknownComponentName` with the live name list; surface that list to the user rather than retrying with a guess.

## Validation loop

1. After `mbdt_board_init('set', ...)` returns, check `applied=true`; for `Insert`, note `insertedIndex` and `insertedPriority`.
2. Re-read with `mbdt_board_init('get', modelName, componentName, 'component')` (or `'summary'` for structural edits) and confirm the edited field shows the new value and that Priorities are non-decreasing.
3. If `gui_open` was true, warn the user that the open Board Initialization dialog is out of date.
4. On any `mbdt_board_init:*` error, surface it verbatim and stop; do not retry with guessed values.

## References

- `mbdt_board_init` -- the single MCP tool for the Board Initialization sequence; positional signature `(action, modelName, componentName, detail, field, valueJson)`. `action='get'` returns the live sequence (auto-detects platform, falls back to `gen_default_sequence` when uncustomized, normalizes Tokens to cellstr for transport) and prints a human-readable view per `detail` (`'summary'` / `'full'` / `'component'` / `'none'`). `action='set'` edits one field of one component (`Code` / `Header` / `Enabled` / `Priority`) or inserts a new entry (`field='Insert'`), then canonicalizes and saves the model.
- `inserting-mbdt-custom-code` -- the skill for Custom Code pane edits and Custom board-init inserts that call user C functions.
- `setting-mbdt-model-params` -- the skill for opening the Board Initialization GUI (via the `Initialization_Configure` pushbutton in the Hardware group).
- `setting-mbdt-target-mcu` -- the skill for changing the target MCU; that operation regenerates the sequence and supersedes any pre-existing customization.
