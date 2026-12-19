# Developers Meeting: 2026-12-19

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Billy (aka Connor)
- FEA-eng (NewJoker)
- Jackson Oursland
- caio-venancio
- Louis / @Lgt2x
- Flaviu
- Chris Hennes (@chennes)
- John O’Shaughnessy (JohnOCFII)
- David Carter

## Topics

### Meeting repository location

Participants clarified that the meeting agenda and minutes have moved to a new repository structure under FreeCAD/Meetings to facilitate automated note-taking.

Links from the meeting chat:

- <https://github.com/FreeCAD/Meetings/blob/main/meetings/developers/2026-12-19/agenda.md>
- <https://github.com/FreeCAD/Meetings/tree/main/meetings>

### Automated code review tools

The group discussed using AI tools for code reviews. Billy demonstrated a self-service harness using Claude that performs live testing and generates screenshots. Concerns were raised about relying on proprietary tools like CodeRabbit versus open-source alternatives like PR-Agent, and about ensuring reviews remain opt-in to avoid overwhelming developers. It was agreed to investigate open-source, self-hosted options while keeping any implementation opt-in.

### FreeCAD Day Call for Abstracts

Chris Hennes announced that the call for abstracts for FreeCAD Day at FOSDEM'27 (January 29, 2027) is open. The event is informal, and submissions are encouraged to help plan the schedule.

### Sketcher Working Group

Chris Hennes proposed forming a Sketcher working group to address the need for dedicated development attention. The first meeting is proposed for Monday, January 11, 2027, with time slots before or after the PR review meeting. Participation is open to all interested developers.

### Migration from GitHub and CI infrastructure

Chris Hennes reported on efforts to reduce dependence on GitHub. Incredibuild has offered free CI runners, enabling experiments with non-GitHub CI. A Forgejo instance at code.freecad.org is running as a mirror and potential hot backup. While GitHub remains the primary host, the group discussed the benefits of having a self-hosted alternative for control over moderation and continuity. Challenges regarding Mac CI runners were noted, with volunteers offering to host hardware.

Links from the meeting chat:

- <https://www.pangram.com/>

### Stacked Pull Requests

The group investigated enabling stacked pull requests on GitHub. It was determined that the feature currently requires all branches to be in the same repository and does not support cross-fork stacks, limiting its immediate utility for the project's fork-based workflow.

Links from the meeting chat:

- <https://github.com/FreeCAD/coin/stack/79>
- <https://docs.github.com/en/pull-requests/how-tos/stacked-pull-requests>

### Asset registry and repository system

Billy demonstrated a new asset registry system developed for the CAM workbench, allowing users to install individual machine configurations or materials without downloading entire repositories. The system uses an index.json file and supports multiple registries. The group discussed adapting this system for the Parts Library to enable selective downloads and manage large file sizes, avoiding Git limitations on repository size.

### Add-on health reports and static analysis

David Carter raised questions about the FreeCAD add-ons health report and static analysis scores. Chris Hennes explained that Frank (mnesarco) maintains the reporting bot. The group discussed how to suppress false positives in static analysis tools like Bandit and noted that the Addon Manager can display rankings if configured, though this is currently a hidden parameter.

## Decisions

- The group agreed to investigate open-source, self-hosted AI code review tools (such as PR-Agent) as an alternative or complement to proprietary tools, keeping any implementation strictly opt-in.
- The next developer meeting will remain scheduled for the first Sunday in January (January 3), with Billy (aka Connor) potentially leading in Chris Hennes' absence.

## Action items

- **Chris Hennes (@chennes):** Investigate open-source AI code review tools (e.g., PR-Agent) and report back at the next meeting.
- **Chris Hennes (@chennes):** Create accounts on the Forgejo instance (code.freecad.org) for any developers interested in testing the migration.
- **Chris Hennes (@chennes):** Read the GitHub documentation on stacked pull requests and enable the feature if possible, noting the cross-fork limitation. *(review)*
- **Billy (aka Connor):** Develop an indexer and schema for the Parts Library using the new asset registry system to allow selective downloads.

## Proposals and objections

- **Louis / @Lgt2x** (objection): Objection to adopting CodeRabbit due to insufficiency for merging approval and reliance on proprietary tools.
- **Chris Hennes (@chennes)** (proposal): Proposal to sign up for a CodeRabbit account configured as an opt-in, mention-based bot for trial purposes.
- **Chris Hennes (@chennes)** (proposal): Proposal for the first Sketcher Working Group meeting on Monday, January 11, 2027, at either 15:30 UTC or 17:30 UTC.
