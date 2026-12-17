# FPA Meetup: 2026-12-17

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Chris Hennes (@chennes)
- Jackson Oursland
- sliptonic
- Yorik
- Billy (aka Connor)
- shai
- Kurt Kremitzki
- Alexandre
- reqrefusion

## Topics

### ERP Next Setup and Admin Access

The group discussed the current state of the ERP Next instance, confirming that the chart of accounts and business type were set up automatically based on the Brussels location, but banking information was not yet configured. Admin access was requested and agreed upon to allow user creation.

### Email Hosting Migration Proposal

A proposal was made to migrate from the current email provider to Migadu to reduce costs and allow for unlimited email accounts with volume-based pricing. The group agreed that the low volume of emails sent by the team fits well within the proposed plan.

### Website Calendar Display Issue

Participants reported that the calendar on the main website appeared empty, although it displayed correctly on the cloud instance. It was determined to be a plugin issue on the web server rather than a data problem.

### IncrediBuild Sponsorship and CI Runners

The meeting reviewed a sponsorship offer from IncrediBuild providing faster CI runners for free in exchange for donor page placement and a case study. The group expressed support for migrating to these runners to reduce dependence on GitHub infrastructure.

### Q4 2026 Grants Voting Results

Voting for the quarter four 2026 grants was confirmed as complete. The results have not yet been posted but are scheduled to be published after the meeting.

### Adam Sponsorship Payment

Confirmation was given that the sponsorship payment to Adam has been completed, closing out that agenda item.

### Trademark Enforcement Documentation

Updates to the trademark enforcement documentation were noted as merged into the FPA repository, with final actions pending.

### Migration to Infomaniak and Forgejo Instance

The infrastructure migration to a five-server setup on Infomaniak was reported complete, including a new Forgejo instance mirroring the GitHub repository. The group discussed the pronunciation of 'Forgejo' and the potential for future migration off GitHub, though no immediate move is planned. Decommissioning of the old DigitalOcean servers is in progress.

Links from the meeting chat:

- <https://forgejo.org/faq/#where-does-the-name-come-from>

### Grant Cancellation Policy

The documentation page for the official grant cancellation policy has been updated with new language, completing this agenda item.

### Bounty Program Budget Renewal

The budget for renewing the bounty program was discussed, with a planned spend of 180,000 euros. The item was considered closed as it is now included in the budget.

### Yorik and Turan Coordination

This item remains open, awaiting coordination between Yorik and Turan.

### Discussion Topic by Yorik

A topic raised by Yorik was noted, with the decision to keep the associated issue open until a conclusion is reached.

### ERP Next Implementation Goals

The goal for the ERP Next implementation was refined to focus on capturing donor data and automating thank-you messages. A discussion also took place regarding a website banner for end-of-year donations.

### Thanking Participants Budget

The budget item for thanking participants was added, closing this agenda item.

### FOSDEM Meetup Planning

Plans for the FOSDEM meetup were reviewed, including a FreeCAD day on Friday, a hackathon on Thursday, and talks in the open hardware dev room on Sunday. Talks have been proposed and are awaiting acceptance to finalize the schedule.

### Grant Program for Next Year

It was confirmed that the grant program will continue with the same structure for the upcoming year.

### Holiday Meeting Schedule

Due to the upcoming holidays, the group discussed and agreed to cancel the next two meetings.

## Decisions

- The group agreed to migrate email hosting to Migadu and proceed with the setup. *(review)*
- The group agreed to cancel the next two meetings on December 24th and 31st.

## Action items

- **Chris Hennes (@chennes):** Grant sliptonic admin access to the ERP Next instance.
- **Chris Hennes (@chennes):** Set up the Migadu email hosting and handle the migration of existing mailboxes. *(review)*
- **Chris Hennes (@chennes):** Fix the empty calendar display issue on the FreeCAD website.
- **Chris Hennes (@chennes):** Post the results of the Q4 2026 grants voting.
- **Chris Hennes (@chennes):** Address trademark enforcement tasks.
- **Chris Hennes (@chennes):** Coordinate with Kurt Kremitzki to decommission DigitalOcean servers.

## Proposals and objections

- **Chris Hennes (@chennes)** (proposal): I propose that we sign ourselves up for Megadu and give them the 54 bucks. *(review)*
- **Chris Hennes (@chennes)** (proposal): I'd propose we cancel next week's meeting.
