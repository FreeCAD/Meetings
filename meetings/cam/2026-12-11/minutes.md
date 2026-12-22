# CAM Meetup: 2026-12-11

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- sliptonic
- Fae
- 3
- Billy (aka Connor)
- Jackson Oursland
- creymore
- David
- Carl
- jffmichi
- gyordanov

## Topics

### Post-processor hiding limitations

Billy reported an issue where certain machine output options could not be hidden in the post-processor dialog because they lacked scope settings. He described a workaround involving wrapping the dialog to hide specific rows. The group agreed this should be fixed globally rather than via workarounds.

### Pull Request review and merge status

The team reviewed the status of multiple pull requests. Several bug fixes for version 0.26.3 were discussed, including issues with the NaviCube appearing in sanity reports and operations ignoring work planes. The simulator epic PRs were reviewed; a Windows build error in PR #34962 was identified as a variable naming conflict ('near') on Windows and fixed. PR #34459 (sorted edges) was merged after confirmation from Chris. PR #34540 (slicing changes) was merged after confirming CAM is the primary user of the affected code. Other PRs regarding deburring, depths checks, and rotary feed rates were noted as pending or requiring further review.

Links from the meeting chat:

- <https://stackoverflow.com/questions/22848825/compiler-error-when-using-near-as-a-variable-name>

### Copyright header updates

A large PR updating copyright headers across many files was discussed. Concerns were raised about the rebase burden this places on other contributors. The group decided to proceed with the merge to satisfy external requirements, noting that rebases are trivial.

### G33 rendering and path length support

A PR adding support for G33 (spindle synchronization) for turning operations was discussed. There was uncertainty about the distinction between G33 and rigid tapping (G33.1). Sliptonic volunteered to investigate the technical details and implications for FreeCAD core.

### Ramp method renaming

A first-time contributor proposed renaming ramp methods. Concerns were raised about backward compatibility and translation string updates. Billy and Sliptonic agreed to review the changes to ensure translations work correctly and old files are not broken.

### Asset registry and content distribution strategy

The group discussed the architecture for distributing CAM assets (machines, workholding, tools) using the new registry system. They debated whether to use a single repository for all assets or separate repos per asset type, and whether the registry should be hard-coded or an add-on. The consensus favored a single community-maintained asset repository to simplify contribution and review, with a unified registry add-on. They decided to repurpose the existing 'machines' repository for CAM assets and proceed without a formal FEP to avoid delays.

Links from the meeting chat:

- <https://claude.ai/artifact/DWcUFxsacKLpQ3J1dkT4bq#97bf4484-5a13>

### Documentation automation experiment

Sliptonic presented a documentation testbed using the Diátaxis framework and an agentic AI loop to automatically draft documentation updates based on merged PRs. The system aims to keep reference material up-to-date while humans review for quality. The group discussed the potential for AI to handle routine documentation updates.

Links from the meeting chat:

- <https://sliptonic.github.io/docs-ology/>

### File formats for tool holders and machine models

Billy suggested moving tool holder definitions and machine models to pure JSON formats instead of FreeCAD files to simplify updates and avoid recompute issues. This was noted as a topic for future discussion.

### PrintFEA workbench

Carl mentioned the PrintFEA workbench for running finite element analysis on 3D prints. Sliptonic recalled skepticism from the engineering community regarding the accuracy of FEA on 3D printed parts due to material variability, though the possibility was not entirely dismissed.

## Decisions

- Proceed with merging the large copyright header update PR despite the rebase burden on contributors.
- Merge PR #34540 (slicing changes) as CAM is the primary consumer and the fix is validated.
- Adopt a strategy of using a single repository for community-maintained CAM assets (machines, workholding, tools) and a unified registry add-on, proceeding without a formal FEP to avoid delays. *(review)*

## Action items

- **Billy (aka Connor):** Create an issue regarding the post-processor hiding limitation and mention the relevant PR.
- **sliptonic:** Assign himself to the post-processor PR and investigate if the fix needs to be applied globally.
- **Billy (aka Connor):** Investigate and fix the Windows build error in the simulator PR (#34962).
- **sliptonic:** Follow up with Chris regarding the merge of the sorted edges PR.
- **Billy (aka Connor):** Rebase and merge the 'fixed circle, pathwalker' PR.
- **sliptonic:** Re-review the rotary surface PR (#33680).
- **Billy (aka Connor):** Review the PR renaming ramp methods, check translation compatibility, and ensure backward compatibility. *(review)*
- **Billy (aka Connor):** Backport Fae's PR to version 0.26.3 as requested by a user.
- **sliptonic:** Investigate the G33 spindle synchronization PR and provide an opinion on its inclusion.
- **Billy (aka Connor):** Consolidate documentation notes with Sliptonic and prepare asset registry implementation. *(review)*
