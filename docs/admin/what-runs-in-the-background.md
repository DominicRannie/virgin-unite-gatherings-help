---
title: What runs in the background
description: The automations that run without anyone pressing a button, the temporary tables, and the fields nobody should edit.
last_updated: 2026-12-03
---

# What runs in the background?

A small number of automations run on their own, and some fields are worked out by the system. This page lists them, so the people who own the system know what to leave alone.

An automation is a rule that Airtable runs for you. For example, "every hour, copy new speakers from the project base".

## Hourly copies from the two project bases

Disrupting For Good 2027 and Peacebuilders 2027 are still run in their own Airtable bases. Nine automations copy their speakers and partners into this system every hour.

| Automation | What it copies |
|------------|----------------|
| Mirror D4G Speakers | Speakers for Disrupting For Good 2027 |
| Mirror D4G Sales Connectors | Sales connectors for Disrupting For Good 2027 |
| Mirror D4G Brain Trust | Brain Trust organisations for Disrupting For Good 2027 |
| Mirror D4G Sales Network Partners | Sales network partners for Disrupting For Good 2027 |
| Mirror PB Speakers | Speakers for Peacebuilders 2027 |
| Mirror PB Sales Connectors | Sales connectors for Peacebuilders 2027 |
| Mirror PB Nonprofit Partners | Nonprofit partners for Peacebuilders 2027 |
| Mirror PB Referral Partners | Referral partners for Peacebuilders 2027 |
| Mirror PB Foundation Partners | Foundation partners for Peacebuilders 2027 |

Each one creates a row the first time it sees a person or organisation, then refreshes that row every hour. None of them deletes anything. If someone is removed in the project base, their row stays here until it is removed by hand.

These automations are temporary. They are switched off when the two gatherings move in fully. See [D4G and Peacebuilders move in](../coming-soon/d4g-and-peacebuilders-move-in.md).

## Tables whose names start with [IMPORT]

Eight tables in the base have names that start with `[IMPORT]`. They are read-only copies of the two project bases, and they feed the hourly copies above. Do not build views, fields or interfaces on them. They will be deleted when the move is complete.

## Linking Salesforce records

Four automations connect Salesforce records to the right gathering and the right person. They match on Salesforce's own IDs.

| Automation | What it does |
|------------|--------------|
| Link Campaign Member To Event | Links a guest record to the gathering with the same Salesforce Campaign ID |
| Link Income To Event | Links a payment to the gathering with the same Salesforce Campaign ID |
| Link Campaign Member To Due Diligence | Links a guest record to that person's due diligence record |
| Link Due Diligence To Campaign Members | Links a due diligence record to that person's guest records |

This is why a gathering's **Salesforce Campaign ID** must be exact. For example, if the ID on a gathering has one character wrong, its guests are never linked to it and its Salesforce figures stay empty.

## Fields nobody should edit

Some fields are worked out or filled in by the system. Editing them by hand either fails or breaks something.

| Field | Where | Why |
|-------|-------|-----|
| Any figure the system works out, such as Event Name, the ratings, Speakers Confirmed and Overdue Tasks | Events | They are calculated. Change the thing they are counted from. |
| Source Base, Source Record ID, Source Status | Most tables | They record where a row was brought in from. The hourly copies match on them. |
| Guest Data Source, Salesforce Campaign ID | Events | They decide where guest figures come from. Only the people who own the system change them. |
| Template | Tasks, Communications | It will record which standard task or email a row was created from. |

## Choice names that must not be renamed

A few choices are read by name elsewhere in the system. Renaming one silently breaks a count.

| Choice | Where | What reads it |
|--------|-------|---------------|
| The six milestone keys | Tasks | The milestone statuses on each gathering |
| Sent | Communications status | Emails Sent on each gathering |
| Confirmed | Speaker stage | Speakers Confirmed on each gathering |
| Queued, In Process | Speaker DD Status | Speaker due diligence outstanding |
| Completed, Cancelled | Task status | Open milestones and overdue tasks |

For example, renaming the email status "Sent" to "Delivered" would make Emails Sent show zero for every gathering.

## Keep notifications off on people fields

Fields that hold an Airtable account, such as Event Lead and Owner, have a setting called "Notify users with base access when they're added". It is switched off on every such field in this base. Leave it off. With it on, Airtable emails a person every time they are added to a record, including when records are filled in bulk.

## Changing how the system is built

Changes to tables, fields, automations and the Leadership View are made by the system's builder, with a record of what was changed and why. If something needs to change, raise it with Jack Graham or Jay Kajale. See [getting help](../start-here/getting-help.md).

<p class="last-updated">Last updated 2026-12-03</p>
