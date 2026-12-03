# FPA Meetup: 2026-12-03

> Crow, an automated notetaker, made these minutes. They may contain mistakes or inaccuracies and are for reference only.
>
> Model: Qwen/Qwen3.5-397B-A17B-FP8  
> Source code: <https://github.com/FreeCAD/Meetings/tree/main/bot>

## Attendees

- Billy (aka Connor)
- reqrefusion
- Yorik
- Chris Hennes (@chennes)
- marcuspollio
- Jackson Oursland
- sliptonic
- Alexandre
- Max
- Frank (mnesarco)

## Topics

### Blog team update and release announcement template

Alexandre reported on the release announcement template and asked about the transition to the new block-based blog engine. It was decided to continue using the WordPress blog for the immediate release, with Chris manually migrating posts to the new site temporarily.

### FreeCAD 1.0 Release status

Max confirmed there were no new blockers. The release video was ready and scheduled. The group agreed to proceed with tagging the release immediately, acknowledging that Windows on ARM builds would take longer than the two-hour window for the video release.

### Addons Ecosystem health report

Frank presented a simplified health report for the Addons Ecosystem and noted pending PRs related to Python initialization and other features. He mentioned that stricter validation for package.xml files is now in place, requiring email addresses.

Links from the meeting chat:

- <https://freecad.github.io/Addon-Reports/health-report.html>

### New FreeCAD website launch

Marcus announced the new website is live, incorporating the news blog, Dev Handbook, and Addon Academy. Previous repositories for these sections are being archived. Contributors were thanked for the work and illustrations.

Links from the meeting chat:

- <https://www.freecad.org/releases/26-3/>

### Funding for Expressions parser refactor

The group discussed a proposal to fund a rewrite of the expressions parser and the creation of a test suite. Concerns were raised about the cost, the need for a project lead versus a project manager, and the organizational structure required. The item was tabled until Peter (the proposer) can attend a meeting to estimate the effort.

### Q4 2026 Grants voting

Voting for Q4 2026 grants is open. The Robotics team sponsorship renewal has passed. A niche grant proposal was cancelled by its author. Voting members were encouraged to review and vote on the remaining proposals by December 15th.

### Ondsel Server security and updates

Chris reported that Ondsel Server is back online after a security incursion attempt, resulting in version 1.3.0 with new bug fixes. The server is now hosted on Infomaniac. Questions about post-quantum cryptography were noted but deemed not immediately critical.

### Trademark enforcement policy

A template letter for trademark enforcement has been drafted in a pull request. Yorik and Brad have reviewed it. The group agreed to merge the PR so Chris can begin sending the letters and documenting enforcement actions.

### Migration to Infomaniac

The migration of services to Infomaniac is nearly complete, with only the wiki and forums remaining. The forums will move to Discourse, planned for December 12th. The wiki migration is more complex due to bootstrap issues but is being rehearsed. Backups for the wiki, which were previously missing, are now configured.

### Grant cancellation policy

The vote on the grant cancellation policy has passed the threshold.

### Budget and annual report

Chris and Yorik acknowledged the need to finalize the budget and start the annual report. They agreed to schedule a live meeting to complete these tasks rather than delaying asynchronously.

### Finance Officer contract renewal

reqrefusion submitted a formal request to renew his contract as Finance Officer, detailing improvements in financial reporting and donation processing that have increased income. The group agreed to discuss the renewal and the associated cost in a future meeting after distributing the request to all members.

### CRM sandbox migration

Brad requested the migration of a test CRM sandbox to the new Infomaniac server. Chris agreed to perform the migration, noting he would delete the existing test instance and create a new one.

### Merchandise distribution via Fourthwall

Chris demonstrated the ability to distribute free merchandise using single-use codes on the Fourthwall platform, avoiding international shipping costs and inventory storage. This method was used to provide a t-shirt to a faculty member in Peru.

### Upcoming meetups and events

Discussion covered FOSDEM, with a deadline approaching for Open Hardware dev room talks. Efforts to organize a North American meetup in the Bay Area are ongoing but have not yet secured a venue. Attendance at various community meetings has been declining recently.

Links from the meeting chat:

- <https://gitlab.com/rolandixor>

### Add-on download statistics correction

Chris explained that previous download statistics using Matomo were inaccurate, double-counting requests and ignoring low-download add-ons. A new Python script parsing logs directly will provide accurate data on the new website. Frank noted he will need to adjust his reports to use the new JSON data source.

## Decisions

- Continue using the WordPress blog for the immediate release, with Chris manually migrating posts to the new site.
- Proceed with tagging the FreeCAD 1.0 release immediately.
- Table the discussion on funding the expressions parser refactor until Peter can attend a meeting.
- Merge the trademark enforcement template letter pull request.
- Migrate the forums to Discourse on December 12th. *(review)*

## Action items

- **Alexandre:** Look into the release announcement template on GitHub after the meeting.
- **Max:** Notify the team via Telegram when the release is launched.
- **Chris Hennes (@chennes):** Manually migrate new blog posts from WordPress to the new site temporarily.
- **Chris Hennes (@chennes):** Send out trademark enforcement letters once the template PR is merged.
- **Chris Hennes (@chennes):** Migrate the test CRM sandbox to the Infomaniac server.
- **Chris Hennes (@chennes):** Meet with Yorik to finalize the budget and annual report.
- **Frank (mnesarco):** Coordinate with Chris to update Addon reports to use the new JSON download statistics.
