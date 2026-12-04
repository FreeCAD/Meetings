# CAM Meetup: 2026-12-04

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Billy (aka Connor)
- Fae
- Carl
- jffmichi
- David
- 3
- sliptonic
- gyordanov
- Jackson Oursland
- Alan Grover

## Topics

### Release 26.3 and Backporting Process

The group discussed the recent release and identified several fixes needed for the 26.3 maintenance branch. Billy (aka Connor) highlighted a broken tool change fix (XY before Z) requiring backporting. Fae noted a missing default setting in a post-processor enum that needs a small PR for backport. Jackson Oursland clarified the release strategy: 26.3 will receive monthly patch releases, while the first release of the year will receive patches for the entire year. Several other PRs were flagged for potential backporting, including a UI fix for post-processor selection and a performance optimization for G-code text building.

Links from the meeting chat:

- <https://github.com/FreeCAD/FreeCAD/pull/33226#issuecomment-7353230721>

### PR Reviews and Blockers for 27.1

The meeting reviewed the status of various pull requests targeting version 27.1. Key items included:
- **Sort Edges**: Identified as a blocker for the OpenWire PR; David agreed to address Chris Hennis' review comments.
- **Stepdown Mode UI**: Discussion on the UI behavior for single-pass vs. multi-pass operations with finish stepdowns. The group agreed the UI language or behavior needs clarification to distinguish between a spring pass and a finishing stepdown.
- **Handle Multiple Features**: Tarman's PR is ready for final re-review by Billy.
- **Rotary Surface**: A bug was found and fixed by Tarman; sliptonic will re-review.
- **Maho Post-Processor**: A new contribution requiring the enum fix from Fae before it can proceed.
- **Biarc Approximation**: David presented a PR to fix issues in the `2xArts` helper function used by CAM and DraftSVG, proposing more robust validation checks.
- **Depth Fixes**: A series of PRs fixing depth calculations in various operations (Profile, Engrave, Slot) were grouped under a parent issue for tracking but will be reviewed separately.

### Job-Level Independent Work Coordinate System

Billy presented a major PR implementing job-level independent work coordinate systems, divorcing the model origin from the document origin. This change supports future work-holding features and tool vector operations. The PR includes significant test coverage and GUI updates. Fae volunteered to test the new workflow to ensure it is intuitive for users.

### CAM Simulator and Collision Detection

Billy demonstrated new simulator capabilities merged into the 27.1 branch. The simulator can now automatically run sanity checks during post-processing to detect collisions (e.g., shank crashes) and report them as warnings. An advanced setting allows users to disable automatic simulation for performance on lower-end machines, enabling manual checks instead.

### AI-Assisted Development and External Contributions

sliptonic and Billy described an experiment using a shared Telegram bot to facilitate transparent, multi-party AI-assisted code review, aiming to make prompting and context visible to all participants. David expressed concern about the increased burden of evaluating unsolicited "cherry-pick" PRs from external forks (e.g., AstroCAD, XWZCAD), noting that many lack an advocate to explain or defend the changes. The group discussed whether these contributions are AI-generated or manually ported by developers watching other forks. It was agreed to raise this topic at the larger developer meeting.

## Decisions

- The 'sort edges' PR is a priority as it blocks the OpenWire PR and other downstream work.
- The series of depth-related PRs (Profile, Engrave, Slot) will be tracked under a single parent issue but reviewed as separate pull requests.
- The PR optimizing G-code text building (removing duplicate calls) should be backported.

## Action items

- **Fae:** Create a new PR with a few lines of code to allow setting the tool change enum default in the post-processor, targeting the backport branch.
- **David:** Address Chris Hennis' review comments on the 'sort edges' PR.
- **Billy (aka Connor):** Re-review sliptonic's PR on generalizing assets to multiple stores.
- **Billy (aka Connor):** Perform final re-review on Tarman's 'Handle multiple features' PR.
- **sliptonic:** Re-review Tarman's fix for the rotary surface bug.
- **sliptonic:** Review the ADR for tool holders to ensure it aligns with the merged implementation.
- **Billy (aka Connor):** Provide David with the test model and parameters used in the 'Adaptive fix for Overcut' analysis.
- **Billy (aka Connor):** Review and approve the 'Make flat combined horizontal faces' PR.
- **sliptonic:** Merge the 'Make flat combined horizontal faces' PR after approval.
- **Billy (aka Connor):** Test the post-processor selection fix against version 26.3 to determine if a separate backport PR is needed.
- **sliptonic:** Close the simplistic Maho post-processor PR in favor of Billy's version and request the original author to review Billy's PR.
- **Fae:** Comment on the Maho post-processor PR noting that the enum tool change fix must be merged first.
- **sliptonic:** Review the 'strip the Z' PR (generic 4557).
- **sliptonic:** Add the modal G-code optimization PR to his review list.
- **Billy (aka Connor):** Add the backport label to the G-code text building optimization PR and assign it to the milestone.
- **Fae:** Test the job-level independent work coordinate system PR to verify UI and workflow usability.
- **sliptonic:** Seek maintainer attention for David's `2xArts` PR by highlighting its impact on fixing existing bugs.
- **Billy (aka Connor):** Assign Alan Grover to review the 'Wire up G0' PR and also request an AI review in the context of the XY before Z fix.
- **sliptonic:** Link the individual depth-fix PRs to a parent issue for tracking.
