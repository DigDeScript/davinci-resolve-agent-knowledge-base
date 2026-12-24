# Evidence: Fusion template authoring and API sessions, 2026

Supports [fusion-macro-authoring.md](../modules/fusion-macro-authoring.md), [fusion-templates-packaging.md](../modules/fusion-templates-packaging.md) and the 2026 section of [known-traps.md](../modules/known-traps.md#fusion-authoring-and-api-findings-2026).

These are **author observations**. In every session one person ran DaVinci Resolve Studio on Windows and reported or confirmed what was visible, while an AI agent wrote files and scripts. No independent reproduction was done. No project files, media or personal data are included.

| Session group | Period | Resolve | What was exercised | Evidence kind |
|---|---|---|---|---|
| Title + controller authoring | 2026-08-24 – 2026-10-19 | Studio 21.x, exact build not recorded | `Text+`/`Text3D` titles with `StyledTextCLS` animation; a custom Fuse modifier on `Styled Text`; Fusion Console probes; `AskUser`; controller macro inline with `Text3D`; Inspector page order; `INP_External`; thumbnails; `.drfx` bundles; `Templates\Fusion` vs `Macros` discovery | Console output pasted by the user; user's description of Inspector and viewer |
| Transition authoring | 2026-12-17 – 2026-12-18 | Studio 21.2.x | 144-cell grid-reveal transition: mask performance, vector shapes, `RenderStart/RenderEnd` timing, `CurrentTime` probe, `INPB_IC_Visible`, button grids, change-only input writes, live template refresh | Versioned console lines (`GRID`, `PROBE`, `VISIBILITY`, `input writes=`); user playback observations. Lua logic was also run offline in LuaJIT with mocked Fusion objects (syntax/logic only) |
| External Python API | 2026-12-20 | Studio 21.2.2, Python 3.13 | Timeline duplication, title insertion, `AddFusionComp` on compound items, `OpenPage`, subtitles from audio, `ImportMedia` of existing files, stills, render presets | Script return values, read-backs, exported stills, rendered files |

## Probe example (transition, 30 fps, 138-frame transition)

Playhead at transition start, middle and one frame after the end:

```text
CurrentTime=0     Render=0-137
CurrentTime=69    Render=0-137
CurrentTime=138   Render=0-137   (outside: last valid frame is 137)
CurrentTime=-41 / 187            (playhead before / after the transition)
```

## Known gaps

- Exact Resolve builds for the title project were not recorded.
- `comp:Lock()` and `PassThrough` were applied, but their effect inside Edit-page transitions was not isolated.
- `UIManager` dialogs as a replacement for `AskUser` were proposed, not tested.
- Thumbnail pixel sizes for Titles come from documentation cited in an earlier session; the citation was not preserved.
- Linux panel paths come from a third-party product's documentation and acceptance plan. Native Linux behaviour is only as verified as that plan states.
