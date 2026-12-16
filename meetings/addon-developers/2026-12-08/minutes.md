# Addon Developer Meetup: 2026-12-08

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Frank (mnesarco)
- John ( PhoneDroid )
- vis

## Topics

### Addon ecosystem reports and developer documentation

Frank presented a simplified health report for the addon ecosystem and a new documentation resource called 'FreeCAD Skills'. The report tracks ecosystem progress, though download statistics are currently unavailable due to changes in the Matomo configuration. The 'FreeCAD Skills' documentation is designed to serve both human developers and AI agents, providing updated guidelines, code examples, and rules to reduce errors and ensure compliance with addon policies, including those regarding AI-generated code.

Links from the meeting chat:

- <https://github.com/mnesarco/freecad-skills>
- <https://freecad.github.io/Addon-Reports/health-report.html>

### AI-generated addons and filtering

Participants discussed the prevalence of AI-generated addons and the lack of a filter in the Addon Manager to identify them. John expressed strong opposition to using AI-generated code and suggested a mandatory declaration system similar to Steam's policy. Frank noted that while he has not worked on the Addon Manager itself, the new 'FreeCAD Skills' documentation encodes the latest rules for AI automation and security, aiming to guide agents to produce compliant code and assist in reviewing submissions.

Links from the meeting chat:

- <https://store.steampowered.com/news/group/4145017/view/3862463747997849618>

### New FreeCAD website and documentation format

The group reviewed the new FreeCAD website, discussing its design and content structure. Criticism was raised regarding the visual design, including font choices, alignment issues, and the use of clip-art style icons. There was a preference expressed for technical documentation in raw Markdown format (as found on GitHub) rather than rendered HTML pages. It was noted that the Academy content has been migrated to the main site, though the specific repository structure was unclear to the participants.

### Meeting schedule and attendance

Due to low attendance throughout the year and the holiday season, Frank proposed canceling the developer meetings for the remainder of December. He plans to reassess the meeting format, potentially introducing a shared agenda to attract more participants, and may permanently discontinue the series if attendance does not improve by January.

Links from the meeting chat:

- <https://github.com/FreeCAD/Meetings/tree/main/meetings>

### General discussion on AI and industry trends

The participants engaged in a broad discussion about the impact of AI on software development, citing personal experiences with AI-generated code quality. They also touched upon external news regarding AI industry leaders, hardware costs, and the sustainability of current AI business models, though these topics were not specific to FreeCAD development tasks.

Links from the meeting chat:

- <https://duckduckgo.com/?q=russian+eggs&ia=images&iax=images>

## Decisions

None recorded.

## Action items

- **Frank (mnesarco):** Fix the download statistics in the addon health report, which are currently broken due to changes in Matomo.
- **Frank (mnesarco):** Cancel the developer meetings for the rest of December and potentially reorganize or discontinue them based on future attendance.
