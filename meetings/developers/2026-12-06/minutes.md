# Developers Meeting: 2026-12-06

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Chris Hennes (@chennes)
- Morten Vajhøj
- Max
- pierreporte
- Billy (aka Connor)
- sliptonic
- Jackson Oursland
- Louis / @Lgt2x
- GeeBee
- Pieter
- Flaviu
- Kurt Kremitzki
- JohnOCFII
- adrianinsaval
- Dmitrii/@dpasukhi
- reqrefusion

## Topics

### Meeting Repo Moved

The meeting repository has been migrated to a new location on GitHub. All past minutes have been moved, and meetings are now automatically recorded, transcribed, and summarized by an AI notetaker named Crow. A participant noted that the calendar link in NextCloud had not yet been updated to reflect the new agenda location.

Links from the meeting chat:

- <https://github.com/FreeCAD/Meetings/blob/main/meetings/developers/2026-12-06/agenda.md>

### 26.3.0 Released

The group acknowledged the release of version 26.3.0. The release was built against OpenCascade 8.2 for most platforms, including Windows and Linux, though Windows on ARM still uses the libpack. Discussion noted that Arch Linux packages lag behind on OpenCascade versions and that the Flatpak version is maintained by a third party, not the core team.

### New Website is Live

The new Hugo-based website is live, consolidating public-facing content such as the Developers Handbook and Addon Academy. The site eliminates PHP dependencies for security. Hundreds of redirects have been configured to ensure old links remain functional. Editing documentation now occurs in the main website repository.

### Infrastructure (mostly) migrated to Infomaniak

Infrastructure has largely moved from DigitalOcean to Infomaniak due to cost and credit program changes. The setup is managed via Ansible. The forums are scheduled to migrate from phpBB to Discourse soon. Discussion arose regarding the visibility of the Ansible repository; while currently private for security through obscurity, the group considered making it visible to maintainers to facilitate contributions like updating the Crow blacklist. Infomaniak's CO2-neutral status and backup capabilities were also highlighted.

### Sketcher Needs Help

The Sketcher workbench was identified as a priority for refactoring due to its complex 'god object' architecture and lack of adequate tests. The group discussed forming a working group to plan improvements rather than attempting a full rewrite. Several participants expressed interest in joining the planning effort or contributing to testing.

### Developer documentation

Participants agreed that developer documentation, particularly regarding build processes and contribution guidelines, should be moved into the main FreeCAD repository to ensure it stays synchronized with releases. There was consensus that outdated wiki pages regarding compilation should be archived or removed, and that the CONTRIBUTING.md file should be refocused for contributors.

### 27.1 planning

The group discussed the scope of the upcoming 27.1 release, defined in FEP-0003 as a 'quality-focused' release. This entails a light feature freeze before branching, with an emphasis on bug fixes, stability, and completing unresolved work rather than new features. It was clarified that this is not an LTS release and will not receive long-term backports. Participants shared plans to work on crash reporting, CAM tool vector orientation, packaging fixes, and resolving specific regressions like the Python site-packages issue.

Links from the meeting chat:

- <https://github.com/FreeCAD/FreeCAD-Enhancement-Proposals/blob/master/FEPs/FEP-0003-release-schedule/README.md>

### Making testing better

The current testing infrastructure was criticized for being fragmented, with multiple ways to run tests (CLI, Test Workbench, C++ unit tests) and complex registration procedures. A proposal was made to deprecate the Test Workbench, arguing that testing is a development activity not suited for end-users. The group discussed adopting CTest as a unified runner with automatic test discovery for both C++ and Python tests, which would simplify the process and ensure all tests are accessible via a single command.

Links from the meeting chat:

- <https://github.com/FreeCAD/FreeCAD/issues/34848>
- <https://github.com/FreeCAD/FreeCAD/issues/34849>

## Decisions

None recorded.

## Action items

- **Chris Hennes (@chennes):** Migrate the forums from phpBB to Discourse.
- **Chris Hennes (@chennes):** Contact interested parties to organize a Sketcher working group meeting.
- **Flaviu:** Create pull requests to move developer documentation (build environments, conventions, procedures) into the main FreeCAD repository.
- **Chris Hennes (@chennes):** Implement automated crash reporting in the telemetry add-on to push reports to Sentry.

## Proposals and objections

- **Louis / @Lgt2x** (proposal): The more controversial one would be to kill the test workbench because it doesn't make any sense.
- **Louis / @Lgt2x** (proposal): Propose using CTest as the single entry point for running all tests, leveraging its ability to automatically discover tests.
