# FPA Meetup: 2026-12-10

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Billy (aka Connor)
- reqrefusion
- Yorik
- Jackson Oursland
- Chris Hennes (@chennes)
- Alexandre
- Kurt Kremitzki
- sliptonic
- vis

## Topics

### Updates and status reports from contractors

Alexandre reported that the new website workflow is functioning, though there are minor issues with automatic Markdown conversion from Google Docs that may require manual cleanup. He noted a need to investigate accessibility attributes for featured images in the Svelte interface. Chris Hennes confirmed that the continuous integration script automatically approves edits if they pass checks, regardless of whether it is a new post or an update.

### Expression/quantity expression problems

The group discussed the need to determine the scope and cost of fixing expression and quantity expression issues. Chris Hennes agreed to initiate a discussion with Peter to assess whether the task requires significant funding or is a manageable refactoring effort.

### 2026 grants voting

Voting for the 2026 grants is ongoing and will close in five days. Participants were reminded to cast their votes.

### Robotics team sponsorship

The vote for the robotics team sponsorship passed. The remaining step is to inform Adam of the result. Yorik volunteered to contact Adam.

### Trademark enforcement

The document regarding trademark enforcement has been merged via pull requests. The remaining action is to log the first action, which Chris Hennes will handle. The document is available on the FPA website under the AISBL handbook section.

### Server provisioning and forum migration

All four servers have been provisioned at Infomaniak, though additional CPU allocation is pending for the forum. The forum data has been imported to Discourse on the new infrastructure. A plan was discussed to go live after a final data sync, followed by a gradual deactivation of DigitalOcean servers. Chris Hennes noted a RAM issue with the transcription server (Crow) which has been resolved by increasing capacity. Forum moderation privileges were reorganized to follow the principle of least privilege, removing administrator rights from non-essential accounts.

### Grant cancellation policy

The vote on the grant cancellation policy passed. Chris Hennes will update the documentation page to reflect this.

### CWG Bounty Program

The program is pending budget creation by Chris Hennes and Yorik.

### Contractor reset

The contractor reset vote passed. Yorik and Theron (reqrefusion) are continuing to work on the financial process and email access changes for accounting.

### Lulzbot donation

Yorik proposed creating a specific grant program using the 2,500 euro donation from Lulzbot, potentially offering five to ten small grants for wiki-related work. The group agreed to present this proposal to the FPA members for discussion and voting.

### ERP Next CRM

The ERP Next instance is live at erp.freecad.org. Sliptonic plans to consolidate data into the new instance once time permits.

### Thanking participants

This item is pending a budget meeting between Chris Hennes and Yorik to finalize the 2027 budget.

### Next real world meetup (FOSDEM)

Preparations for FOSDEM are underway. Twelve papers have been selected for the Open Hardware Dev Room. A room has been reserved for the 29th, with efforts to secure a second room for a hackathon on the 28th. A shared table with QCAD has been confirmed. Chris Hennes submitted paperwork to list the event as a pre-conference activity and opened a call for abstracts, extending talk slots to 20 minutes.

### Grant program and end-of-year fundraising

The group discussed reallocating the same grant program for the next year. Early indications suggest an uptick in donations following the recent release. Kurt Kremitzki proposed a formal end-of-year fundraising campaign, similar to KDE's approach, to leverage seasonal giving. The group agreed to pursue this with a blog post and social media promotion. Challenges regarding tracking donations across different payment methods (Stripe, PayPal, bank transfer) were noted, with the consensus that partial data is better than none.

## Decisions

- The group agreed to present the proposal for using the Lulzbot donation for specific wiki grants to the FPA members for a vote.
- The group agreed to proceed with an end-of-year fundraising campaign involving a blog post and social media promotion.

## Action items

- **Chris Hennes (@chennes):** Start a discussion with Peter to assess the scope and cost of the expression/quantity expression problems.
- **Yorik:** Inform Adam that the robotics team sponsorship vote passed.
- **Chris Hennes (@chennes):** Log the first action for the trademark enforcement document.
- **Yorik:** Submit the Lulzbot donation grant proposal to the FPA for discussion and voting.
- **Alexandre:** Write a blog post for the end-of-year donation drive once the tracking links are ready.
- **sliptonic:** Contact Marcus Folio to determine tracking capabilities for donation links on the website and coordinate with reqrefusion for Stripe API details.
- **Chris Hennes (@chennes):** Add sliptonic to the FreeCAD website Telegram group.
