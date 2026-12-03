# Needed before launch

First pass written 2026-12-03 from the live base (`app2xsYDVihXlvvjU`), read through the Airtable MCP the same day, and from the Decision Records of 2026-11-21, 2026-11-27 and 2026-11-30. Nothing here has been seen on screen: every page was written from page layouts, form definitions, field descriptions and automation configurations.

## 1. Decisions

- [x] **Hosting.** Decided 2026-12-03: a public repository on GitHub Pages, as for the other help sites. The site is therefore readable by anyone with the address; the Airtable links in it still need a sign-in.
- [ ] **Reader-facing name.** "Help" is used throughout (`site_name`, home page). Change to "User Guide" if preferred.
- [ ] **Named contacts.** `start-here/getting-help.md` and four other pages tell readers to ask Jack Graham or Jay Kajale. Confirm both names, or replace with a shared address.
- [ ] **Guest contact details.** `gatherings/guest-list.md` tells readers to keep contact details in Salesforce, extending the 2026-11-28 instruction about Salesforce data to the manual guest list. Confirm that is the intended rule.

## 2. Link check

- [ ] Click every Airtable link on `start-here/quick-links.md` (21 screens) signed in as a member of staff who is not a base owner. Links use the form `https://airtable.com/app2xsYDVihXlvvjU/pag…`.
- [ ] Confirm the three interfaces are published and shared with the staff who need them.

## 3. Screenshots

First set added 2026-12-03 as draft images:

- [x] `gatherings/find-a-gathering.md`: the Gatherings page with the Upcoming tab open
- [x] `gatherings/the-event-page.md`: the event page, Overview and Progress sections
- [x] `communications/comms-calendar.md`: the Comms Calendar for one month
- [x] `leadership-dashboard/read-the-leadership-view.md`: Needs attention and Portfolio against target

- [ ] Retake all four with live data and mask anything sensitive. The Gatherings image shows event names, some of them the names of people; the Leadership View image shows gathering and partner names and Sandbox figures; the Comms Calendar image shows email working titles. The repository is public and keeps earlier versions of an image in its history.

## 4. Statements tied to the base

Each of these is a claim a reader will act on. Check on screen before launch, and re-check when the base changes.

- [ ] **Add buttons.** Pages say "use the button that opens the Add … form" for Event, Task, Milestone, Update, Email, Guest, Idea, Content Idea, Location, Venue, Team Member, Event Type. The forms exist as embedded forms; the buttons could not be read through the MCP.
- [ ] **All events tab.** `gatherings/find-a-gathering.md` and `gatherings/add-a-gathering.md` describe a fifth tab, All events, as listing every event. It is in the screenshot of 2026-12-03; the page layout read through the MCP the same day still returns four tabs, so its filter was not read.
- [ ] **No add form for Speakers or Partners.** `gatherings/speakers.md` and `gatherings/partners.md` say there is none yet.
- [ ] **Needs Attention against Blocked.** `gatherings/milestones.md` says a Blocked milestone flags the gathering in the Leadership View, and that the Needs Attention tick only lists the milestone on the Milestones page's own tab. That is what the Leadership View source does (`leadership-view.tsx`, the `blocked` filter). The Milestones page description in the base says the tick flags a milestone to leadership.
- [ ] **Mirrored fields.** `gatherings/speakers.md` lists the fields the hourly copies overwrite: for Disrupting For Good 2027 name, priority, stage and tags; for Peacebuilders 2027 name and priority only. Read from `Mirror D4G Speakers` and `Mirror PB Speakers` on 2026-12-03. Partner rows are described as "do not edit here" without a field list.
- [ ] **Where to work for D4G and Peacebuilders.** The table in `coming-soon/d4g-and-peacebuilders-move-in.md` says milestones, monthly updates, targets and emails for these two gatherings are kept in this base. True once Gatherings Dashboard and Constellation Comms are archived; confirm it matches what staff are told at launch.
- [ ] **Leadership View parts and filters.** `leadership-dashboard/read-the-leadership-view.md` lists six parts, the detail panel, four filters and the three-way switch from the source code. The order on screen is not stated in the page because it was not seen.
- [ ] **Rating curves.** `leadership-dashboard/how-ratings-are-worked-out.md` gives the three curves and a worked example for Disrupting For Good 2027 on 2026-11-30 (197 days out; EOI 62% of 120 = 74; speakers 36% of 7). Update the page whenever a curve or the 75% amber rule changes.
- [ ] **Salesforce counting rules.** `leadership-dashboard/where-the-figures-come-from.md` states the rules as built on 2026-11-30. The consequences of Dean Redmond's reply of 2026-12-02 (Attended / Not Attended, On Hold / Rejected / Cancelled, several due diligence records per contact) are not built and not in the page.
- [ ] **Test data note.** Three pages mention the test figures on Disrupting For Good 2027 and Generations Unite 2027. Remove the notes when the Sandbox rows and test wiring are removed.
- [ ] **Event types table.** `admin/event-types.md` lists the 13 types and their settings as read on 2026-12-03.
- [ ] **Deleting records.** `admin/event-types.md` and `admin/venues-and-locations.md` warn about deleting a type, venue or location in use. Whether delete buttons exist on those pages was not readable.
- [ ] **Guest list is empty.** `gatherings/guest-list.md` says no prospects have been entered. Remove that section once they have.

## 5. Coming soon pages

Each turns into a live page when its part is built. `README.md` has the steps.

| Page | Waiting on |
|------|------------|
| `coming-soon/live-salesforce-figures.md` | Production Salesforce access and the synced tables |
| `coming-soon/people-and-organisations.md` | Agreement to the Peers and Partners changes, then the People and Orgs syncs |
| `coming-soon/standard-tasks-and-emails.md` | The agreed standard plan per event type, then the generating automations |
| `coming-soon/series.md` | Series records and the comparison view |
| `coming-soon/room-and-donation-ratings.md` | Room and donation targets, and the donation curve |
| `coming-soon/d4g-and-peacebuilders-move-in.md` | Cut-over of D4G 2027 and Peacebuilders 2027 |

The Coming soon pages say what each part "will" do. Those sentences come from the Decision Records and the base's own descriptions, not from a signed scope. Soften any that should not read as a commitment.

## 6. Publishing

- [x] `mkdocs.yml` and `.github/workflows/deploy.yml` moved into place by hand (seen 2026-12-03).
- [ ] Check the action versions in `.github/workflows/deploy.yml` against the current majors. They are the ones recorded in the vault process on 2026-10-23 (`checkout@v7`, `setup-python@v7`, `upload-pages-artifact@v5`, `deploy-pages@v5`) and could not be re-checked from the build session.
- [x] Repository created, Pages source set to GitHub Actions, `site_url` set. Live 2026-12-03 at https://dominicrannie.github.io/virgin-unite-gatherings-help/.
- [ ] Add "update the help site" to the Virgin Unite change checklist.
