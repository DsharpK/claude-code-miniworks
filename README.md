# Claude Code work collection

[한국어 ReadMe](README.ko.md)

> An index of personal tools and scripts built between March and December 2026 by directing Claude Code (Anthropic's coding agent) in natural language: 11 repositories (6 public, 5 private), 400 source files, about 64,000 lines.

All of them were made because I needed them for my daily life and hobby work. I decided and checked what was needed, which conditions had to be met and whether the results were correct. Claude Code did the design, implementation, testing and documentation. The README of each repository states that division.

## Repositories

| Repository | What | Languages and environment | Size | Work period |
|---|---|---|---|---|
| [card2vrc](https://github.com/DsharpK/card2vrc) | A conversion pipeline that turns the outfits and hair of a character card into a `.unitypackage` for VRChat avatars. Body shape fitting, automatic pose and sway (PhysBone motion) verification and the Unity build all run in one go | Python, Blender, Unity (C#) | 97 files / about 27,000 lines | 2026-12 |
| manga-translator | Text detection on a manga page → OCR → translation → erasing the original text → Korean typesetting. The Windows program and the Android app work by the same rules (kept private for personal research use) | Python, Kotlin (Android) | 32 files / about 8,500 lines | 2026-12 |
| vrc-ballcarry-testbed | UdonSharp scripts, a scene builder and texture and sound generation tools for a VRChat 6-versus-6 ball-carrying match test environment (kept private for personal research use) | C# (UdonSharp), Python | 36 files / about 8,300 lines | 2026-11, 12 |
| [unreal-stage-fx-automation](https://github.com/DsharpK/unreal-stage-fx-automation) | A record of work in which Unreal Engine stage effects (fire, LED ball show, cubes, HUD) were built and fixed one step at a time with MCP and editor Python | Python (Unreal), PowerShell, Houdini | 116 files / about 4,600 lines | 2026-11 ~ 12 |
| [sd-lora-automation-scripts](https://github.com/DsharpK/sd-lora-automation-scripts) | A UI for preparing and running LoRA training, a watcher script for consecutive training runs, a training procedure document and a record of same-seed comparison experiments. The batch generation, comparison experiment and tag extraction scripts are not included (kept private for personal research use) | Python, kohya_ss | 3 files / about 1,000 lines | 2026-04 ~ 05 |
| vn-kr-localization-tools | Archive repacking, font remapping, and apply, restore and check scripts for displaying Korean in a Japanese-only visual novel engine (kept private for personal research use) | Python | 49 files / about 3,100 lines | 2026-11 |
| rpgmaker-kr-localization-tools | RPG Maker MZ string extraction, translation memory management, building a copy, structure checks, remapping between versions (kept private for personal research use) | Python, JavaScript | 10 files / about 2,100 lines | 2026-11 ~ 12 |
| [ontroller-mapper](https://github.com/DsharpK/ontroller-mapper) | A program that reads an arcade controller over WinUSB and turns it into keyboard and mouse input. Latency was measured on the real device and judged against the criterion | Python (standard library, ctypes) | 20 files / about 2,300 lines | 2026-12 |
| gfl2-event-macro | A macro that identifies the state by screen capture and template matching and repeats the run. Includes a state machine self-test that runs without the game (kept private for personal research use) | Python (OpenCV) | 12 files / about 2,300 lines | 2026-11 |
| [vrc-avatar-editor-tools](https://github.com/DsharpK/vrc-avatar-editor-tools) | A batch shader conversion window and a costume part registration tool | C# (Unity Editor) | 6 files / about 1,800 lines | 2026-03, 12 |
| [claude-code-small-tools](https://github.com/DsharpK/claude-code-small-tools) | PDF and PNG converters, a video downloader, power mode shortcuts, a userscript, Ghidra helper scripts | Python, PowerShell, JavaScript, Java | 19 files / about 3,400 lines | 2026-06 ~ 12 |

Size is the number of code files (`.py .kt .kts .cs .js .ps1 .bat .shader .java`) and the number of lines. Documents and settings files were not counted. The 5 repositories whose names have no link are private, and they are included in the totals at the top.

## How I worked

Only what can be confirmed from the material that remains in each repository is written here.

**Plans were written and approved before implementation.** The plan documents written in Claude Code's plan mode are included as they are.

- `card2vrc/docs/PLAN.md`: confirmed facts, tool design, risks and countermeasures, rules for proceeding while I was away, verification items, unverified items
- `ontroller-mapper/docs/PLAN.md`: the reason for choosing the PC program approach after comparing it with modifying the firmware, the latency criterion (99% of added latency under 1ms) and the alternatives if it is not met
- `vrc-ballcarry-testbed/docs/PLAN.md` (private): the confirmed scope and priorities, the state of the project at the time, the order of work, constraints to know in advance, verification items
- `unreal-stage-fx-automation/docs/`: the overall plan for the stage effects, an automation plan for continuing the work while I was away, a plan for connecting Houdini MCP

**The analysis and debugging process was kept on record.**

- `card2vrc/docs/notes/`: 5 notes, one per unit of work. They record what was tried, what was wrong and which numbers were used to judge
- `vrc-ballcarry-testbed/docs/PROGRESS.md` (private): a progress record for each stage
- `vn-kr-localization-tools/09_notes/` (private): a progress record of the engine analysis and of applying the translation. Failed experiment scripts were also left as they are in `02_work/`
- `sd-lora-automation-scripts/docs/hand_fix_log.md`: a record of experiments that compared results with the same seed while changing one condition at a time
- `unreal-stage-fx-automation`: the order in which investigation scripts (`dump`, `scout`, `chk`) are followed by change scripts (`build`, `fix`, `apply`) remains in the file names

**Results were checked with numbers or tests.**

- `ontroller-mapper`: 21 unit tests, latency values measured on the real device
- `gfl2-event-macro` (private): a state machine self-test that runs without the game
- `card2vrc`: a per-pose clipping (mesh penetration) check and a sway simulation report
- `rpgmaker-kr-localization-tools` (private): a structure check after the build (`qa.py`)
- `unreal-stage-fx-automation`: measurement of pixel differences between render settings, comparison of the number of pieces in rendered frames

**Editors and tools were operated automatically.** Unreal Editor, Houdini and Unity were connected through MCP so that Claude Code could query and change them directly, and operations that MCP could not perform were worked around with screen capture and OS input (`unreal-stage-fx-automation`, `vrc-ballcarry-testbed/Tools/unity-mcp.ps1` (private), `card2vrc/scripts/`).

## Things to know when reading

- **The commit dates are the days the work was tidied up and uploaded.** Until then everything was made only in working folders without repositories, so the commit history does not show the actual course of the work. The actual work period is written in the "Work period" section of each README, based on file modification times.
- **These are copies tidied up for publication.** Paths, accounts and keys from my personal PC were replaced with placeholders (such as `<WORK_DIR>`). Some scripts therefore run only after the paths are filled in.
- **Some things are not included.** Anything that other people hold the rights to was not uploaded. This covers the data, images and translated text of commercial games and paid assets, the source of third-party programs and libraries, and training images and model files. Work that is tied to such material and cannot be separated from it was left out entirely. Each repository lists what was left out in its "Not in this repository" section.
- **Some repositories are private.** The 5 repositories marked "(kept private for personal research use)" in the table are listed only, and their contents are not published. Only the training-side tools and the work logs of `sd-lora-automation-scripts` are published.
- **Most are personal tools that were used once and then finished.** They are not general-purpose products, and the "Limitations" section of each README lists what could not be verified and the known issues.
