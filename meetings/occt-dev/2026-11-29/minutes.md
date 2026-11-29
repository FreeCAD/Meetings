# OCCT Dev Meeting: 2026-11-29

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Pieter
- Dmitrii/@dpasukhi
- Jackson Oursland
- GeeBee
- 3

## Topics

### FreeCAD Release Candidate and OCCT 8.0.2 Integration

The group discussed the status of FreeCAD Release Candidate 3, which includes OpenCascade (OCCT) version 8.0.2 for AppImage and Pixie builds. There was uncertainty regarding whether the Windows build currently includes OCCT 8.0.2, as previous experimental builds used 8.0.1. It was noted that a Windows build with the new version depends on updated dependencies.

### OCCT Issue Triage and GitHub Project Board

Pieter shared his GitHub project board used to track issues waiting for input or fixes. The discussion covered labeling strategies for crashes and bugs, noting that some issues created via API lack standard labels. Dmitrii explained that contributor permissions were granted to facilitate labeling and meta-data updates, clarifying that this was not an expectation of work but a convenience. The group also compared different views within the GitHub Projects interface for tracking progress.

### Geometry Validation: CheckShape vs. BRepCheck

GeeBee and Pieter discussed inconsistencies in geometry validation tools. They noted that `CheckShape` can produce false positives (reporting bad geometry as good) and false negatives. `BRepCheck` (referred to as Bobcheck) was identified as more precise for detecting self-intersections, though it is specifically optimized for boolean operations. Dmitrii confirmed there is no single definitive command to validate shapes perfectly and that `CheckShape` remains the recommended pre-check, while `BRepCheck` is useful for specific algorithmic notifications.

### Fillet Performance and Algorithm Improvements

Dmitrii highlighted a recent pull request that significantly optimizes fillet performance for models with a high number of edges, reducing processing time from hours to seconds in extreme cases. GeeBee described a scenario where fillets on a cylinder transitioning to a sphere create degenerated wireframes. The group discussed the complexity of handling periodic surfaces (like toroids degenerating into spheres) and the potential for future improvements using hyperboloids or B-splines in OCCT 8.1.

Links from the meeting chat:

- <https://github.com/Open-Cascade-SAS/OCCT/issues/1746#issuecomment-7171660241>

### CAM Module and External Integrations

The participants discussed the OCCT CAM module, clarifying that it is an SDK for geometric calculations on meshes rather than a complete toolpath generator or G-code producer. GeeBee mentioned ModuleWorks as a company providing advanced five-axis CAM algorithms and simulations, noting that some clients use OCCT for underlying calculations while relying on third-party solutions for toolpath generation and collision detection.

Links from the meeting chat:

- <https://www.moduleworks.com/de/>

### AI-Generated Code and Security Concerns

A brief discussion touched upon the risks of relying on AI-generated code ("vibe coding"), with concerns raised about the inability to verify the logic or security of code produced by opaque models. Pieter drew a parallel to security issues in the Internet of Things, where devices often lack adequate protection.

### Next Meeting Scheduling

The group agreed to meet again next week. Pieter committed to creating a new calendar invitation titled "OCCT devs meeting" to avoid scheduling conflicts and to post the link on the Discord channel.

## Decisions

None recorded.

## Action items

- **Pieter:** Create a new calendar invitation for the next meeting titled "OCCT devs meeting" and post it on the Discord channel.
- **GeeBee:** Accept the GitHub contributor invitation to enable labeling and updating meta-information on issues and pull requests. *(review)*
