# Fusion macro authoring — `.setting` anatomy, Inspector controls, control scripts

> [Back to GUIDE.md](../GUIDE.md) | [Capability index](INDEX.md) | Installation and packaging: [fusion-templates-packaging.md](fusion-templates-packaging.md) | Traps: [known-traps.md](known-traps.md#fusion-authoring-and-api-findings-2026) | Evidence: [fusion-authoring-2026.md](../evidence/fusion-authoring-2026.md)

This module covers hand- or script-authored Fusion macros used as Resolve **Titles, Transitions, Effects and Fusion tools**. It complements [Fusion and animation](fusion-and-animation.md), which covers driving existing comps through the Python API.

**Evidence context.** Two authoring projects on Windows, DaVinci Resolve **Studio**:
- *Title/controller project* (Aug–Oct 2026, Resolve 21.x, exact build not recorded): a per-character "exploding text" Title, a Fuse modifier experiment and a Fusion controller macro for `Text3D`.
- *Transition project* (Dec 2026, Resolve 21.2.x; 21.2.2 installed by 2026-12-20): a grid-reveal transition with 144 cells, Inspector button grids and a manual reveal sequence.

Labels follow [CONTRIBUTING.md](../CONTRIBUTING.md). "User-observed" means the person running Resolve confirmed the visible result; no independent reproduction. Claims marked *externally documented* were cited from Blackmagic material in an earlier session whose citations were not preserved; re-check them in the installed manuals.

## 1. File anatomy

A template `.setting` is a Lua table: `{ Tools = ordered() { Name = GroupOperator|MacroOperator { ... } } }`.

| Part | Role | Status |
|---|---|---|
| `GroupOperator` / `MacroOperator` | Outer node users see. Both appear in shipped templates. | locally tested |
| `Inputs = ordered() { X = InstanceInput { SourceOp = "Tool", Source = "Input", Page = "...", Name = "...", Default = ... } }` | **Published controls**: which internal inputs appear in the Inspector, in what order, on which page. | locally tested |
| `Outputs = { MainOutput1 = InstanceOutput { SourceOp = ..., Source = "Output" } }` | Image or 3D output of the macro. | locally tested |
| Internal tool `UserControls = ordered() { ... }` | Defines **new** controls on an internal tool (buttons, labels, sliders) that can then be published with `InstanceInput`. | locally tested |
| Comments such as `-- PR_DEFAULT_X` after values | Survive as text; usable as anchors for scripts that rewrite defaults in the file. | locally tested (transition project) |

**Transitions.** Resolve feeds the outgoing clip to `MainInput1` and the incoming clip to `MainInput2`. In the transition project both were published from one `Dissolve` tool: `MainInput1 → Background`, `MainInput2 → Foreground`; a mask on the Dissolve decided where the incoming clip showed. *Locally tested, user-observed.*

## 2. User controls

Common `UserControls` entries (all *locally tested* in at least one template unless noted):

| Control | Key attributes | Notes |
|---|---|---|
| Button | `INPID_InputControl = "ButtonControl"`, `BTNCS_Execute = [[lua]]` | Runs Lua in the comp context on click. `bmd.openurl('https://…')` opened a web page. |
| Label / section header | `INPID_InputControl = "LabelControl"` | Text or collapsible section. |
| Choice row | `INPID_InputControl = "MultiButtonControl"`, `MBTNC_AddButton = "..."` | Numeric value = button index. |
| Slider / number | `LINKID_DataType = "Number"`, `INPID_InputControl = "SliderControl"`, `INP_MinScale/INP_MaxScale`, `INP_Default` | `INP_MinAllowed/MaxAllowed` clamp typed values; scale only limits the slider. |
| Editable text | `LINKID_DataType = "Text"`, `INPID_InputControl = "TextEditControl"`, `TEC_Lines = 2` | Text field; `TEC_Lines` limits height. |
| React to changes | `INPS_ExecuteOnChange = [[lua]]` | Runs when the value changes, including programmatic `SetInput`. Guard against loops and double updates. |

**No keyframe diamonds.** `INP_External = false` on a control removes its animation (keyframe) button and prevents connecting a modifier. Use it for settings that are only read when a button is pressed. *Externally documented (Fusion SDK), applied and user-observed.*

**Read-only display fields.** To show information without letting the user type into it, use a `LabelControl` whose label is updated by script, not a `TextEditControl`. In the title project, text fields meant as "info only" stayed editable until they were replaced. *User-observed.*

## 3. Inspector pages and order

- `Page = "Name"` on an `InstanceInput` and `ICS_ControlPage = "Name"` on a `UserControls` entry both place controls on a page (tab).
- **Order trap (user-observed):** pages that are created by `ICS_ControlPage` on internal tools registered **before** pages named only by `InstanceInput.Page`. The Inspector showed `3D → Animation → Text → Transform` instead of the intended order. The fix was to declare the pages explicitly with priorities at the macro level (`ControlPage` entries with `CT_Priority`; a higher priority is placed further left). Check the result in the Inspector, not only in the file.
- The **Settings** page is added by Resolve automatically; do not create one.
- After changing pages, the order shown for an **already inserted** clip can differ from a freshly inserted one. Test with a new instance.

## 4. Showing and hiding controls at run time

`tool:SetAttrs({ INPB_IC_Visible = bool })` on an input can hide or show it in the Inspector. Results in the transition project, Studio 21.2.x (user-observed with console diagnostics):

1. Right after load, `GetAttrs().INPB_IC_Visible` reported `false` for controls that were visible. A script that only changes values that differ never hid them.
2. Changing a value from `true` to `false` did hide the control.
3. A button that was **hidden in the file at load** and shown later by script appeared, but clicking it ran **nothing**: no console output.
4. Working approach: keep buttons visible in the file, hide them by script after load, and only change visibility when the wanted state differs from the last state the script set itself. The script keeps that state; it does not trust the reported attribute.
5. The Inspector may need the clip to be deselected and selected again before visibility changes appear.

**Button grids.** Buttons with a narrow `ICD_Width` (for example `1/12`) flow left to right and wrap when a row is full. When only some are visible, they all pack into one row. A full-width, empty "row break" control after each grid row, shown only for the rows in use, kept rows aligned. Changing `ICD_Width` at run time was **not** applied (the value stayed the same). *User-observed.*

## 5. Time in control scripts and expressions

- **Length-independent animation:** expressions based on `comp.RenderStart` and `comp.RenderEnd` (for example a progress value `(time - comp.RenderStart) / (comp.RenderEnd - comp.RenderStart)`) re-timed automatically when the transition was lengthened or shortened on the Edit page. No keyframes were needed. *Locally tested.*
- **Playhead in a transition:** inside a button script on the Edit page, `comp.CurrentTime` followed the playhead and was **relative to the transition start**. A 138-frame transition reported `0…137`. With the playhead on the next frame after the transition it reported `138`, and positions outside the transition gave negative or larger values. Reject such clicks. *Locally tested with a probe button.*
- **Fusion Console context:** on the Edit page the global `comp` was `nil` and `fusion:GetCurrentComp()` returned `nil`. With the Fusion page open, `resolve:Fusion():GetCurrentComp()` returned the composition. *User-observed.*

## 6. Performance

Observations from the grid-reveal transition (user-observed playback):

| Approach | Result |
|---|---|
| 144 `RectangleMask` tools chained with `PaintMode = Add`, each `UseFrameFormatSettings = 1` | Each mask is drawn at full frame size every frame. Playback lagged and the last frames "hung" on screen while Resolve caught up. |
| 26 thin full-frame line masks for a grid border + `ErodeDilate` | Additional per-frame full-resolution work. |
| Vector shapes: `sRectangle` per cell → several `sMerge` groups → **one** `sRender` used as the effect mask | Single rasterization per frame; replaced the mask chain. |
| Control scripts rewrite only inputs whose value changed | Large reduction in recalculation after each control change (log showed hundreds of writes → a handful). The user then saw controls update immediately. |
| `comp:Lock()` … `comp:Unlock()` around batch writes; `PassThrough` for disabled branches | Applied. Whether Lock and PassThrough take effect inside Edit-page transitions was not isolated. *Experimental.* |

Shape units: in that template, shape size and position were calculated in frame-width units, with height = 9/16 for 16:9 frames. Check this against a test render before relying on it.

## 7. Modifiers and Fuses on `Text+`

Goal in the title project: attach per-character animation to an **existing** `Text+` without losing its text.

- A `.fuse` file registered with `REGS_Category = "Category"` and `REGS_Name = "Name"` appeared when right-clicking the **Styled Text** input as `Category → Name`. It did not appear as a separate "Modify With" entry. *User-observed.*
- The Fuse's **Modifiers** tab has a **Reload** button that reloads the changed `.fuse` without restarting Resolve. It only exists once the modifier is applied. *User-observed.*
- **Text was lost on first application.** Applying the Fuse from the context menu connected its output to `StyledText`, but the original text was not copied into the Fuse's `Text` input, so the title went blank. The native `Follower` modifier keeps the text. Working pattern (*locally tested*):

```lua
local comp = resolve:Fusion():GetCurrentComp()
local tool = comp.ActiveTool                       -- the Text+ node
local t = comp.CurrentTime
local original = tool:GetInput("StyledText", t)
if tool:AddModifier("StyledText", "Fuse.MyTextModifier") then
  local mod = tool.StyledText:GetConnectedOutput():GetTool()
  mod:SetInput("Text", original, t)
end
```

- In Fuse code, `InText:GetValue(req)` returned a `cdata<struct Text *>` object. The string is in its `.Value` field.
- A Fuse text input left the text read-only or ignored typing until its input attributes matched `Follower`'s text input (`TextEditControl`, page and label attributes). Compare with a native modifier through `GetAttrs()` when a custom input misbehaves.

**Final design choice.** The project dropped the Fuse modifier for a separate **controller macro** (section 8).

## 8. Controller-node pattern for `Text3D`

A macro that does not change the picture but owns the animation logic:

```text
Text3D → Controller (3D pass-through) → Merge3D (optional) → Renderer3D → MediaOut
```

- Connecting the controller **inline** identifies its target without relying on `ActiveTool` or node names, so the right `Text3D` is used even when the comp has several. *Locally tested.*
- `Text3D` and the controller output **3D scene data**. `MediaOut` accepts only 2D images, so a `Renderer3D` must sit before it. *User-observed: the direct connection was refused.*
- Buttons such as *Generate*, *Set Position Keyframe* and *Delete Position Keyframe* read the controller's settings (`INP_External = false`) and write `StyledTextCLS → BezierSpline` keys on the connected text.
- Per-character keys live in the `CharacterLevelStyling` spline. Only delete keys inside the generated interval. Keep keys the user made outside it, and keep the start frame's character state. *User requirement, implemented and user-observed.*
- A per-character state was invalid for new text with no CLS data yet. Count characters from the text itself, not from existing CLS keys. Store a "text signature" to detect later text edits. *Locally tested.*
- Keys created by one button could not be deleted from the Spline view, while generated keys could. Provide a script-side delete action. *User-observed; cause not established.*

**Why not an Edit-page Effect:** a Fusion Effect template receives the **rendered image** of the clip. It cannot reach `Text+` glyphs or CLS, so it cannot drive per-character animation of an existing title. *Externally documented, consistent with tests.*

## 9. Dialogs

- `comp:AskUser()` opens a modal dialog. Pressing **Enter** in a numeric field **hung Resolve**, while clicking OK worked. *Observed to fail (Studio 21.x, Windows).* The project switched to an **Inspector-based controller**. A `UIManager` window, whose `LineEdit` has its own `ReturnPressed`/`EditingFinished` events, was proposed but not tested.

## 10. Aspect ratio

To match a `Text3D` title to `Text+` size in vertical projects, the project scaled `Text3D` by `factor = (Width/Height) / (16/9)`. That gives `1.0` at 16:9 and `0.3164` at 9:16. The user judged the result "almost exactly" matched at 9:16 and slightly larger at 16:9. This is a fitted visual result, not a documented Resolve rule.

## 11. Testing loop

1. Edit the `.setting` in place. Templates in `Support\Fusion\Templates\Edit\...` refreshed in the effects list right after the file changed; no restart was needed (user-observed, 21.2.x). New titles from a freshly installed `.drfx` appeared only after a restart and some delay.
2. Bump the version in the file name and the macro's visible label for larger changes, so stale instances can be told apart from new ones.
3. Print a short, versioned log line from control scripts (`Name vX | ACTION | key=value`), and keep diagnostic output behind a switch.
4. Before testing in Resolve, check Lua syntax offline (for example with LuaJIT and mocked `comp`/tool objects). This catches syntax and logic errors only. Inspector layout, visibility and rendering must be checked in Resolve.
