---
title: Where the figures come from
description: Each figure on the dashboard is either entered by hand on the gathering or counted from records linked to it.
last_updated: 2026-12-03
---

# Where do the figures come from?

Every figure is either entered by hand on the gathering or counted from records linked to it. This page lists each one, so you know what to check when a number looks wrong.

## Figures counted inside the system

These are counted from records the team keeps here. To change the figure, change the records.

| Figure | How it is counted | Where to change it |
|--------|-------------------|--------------------|
| Speakers confirmed | Speakers for the gathering whose stage is Confirmed | [Speakers](../gatherings/speakers.md) |
| Speaker due diligence outstanding | Speakers whose DD Status is Queued or In Process | [Speakers](../gatherings/speakers.md) |
| Open milestones | Milestones that are not Completed or Cancelled | [Milestones](../gatherings/milestones.md) |
| Overdue tasks | Tasks and milestones past their due date and still open | [Tasks](../gatherings/tasks.md) |
| Emails planned | Every email linked to the gathering, sent or not | [Communications](../communications/plan-an-email.md) |
| Emails sent | Emails with the status Sent | [Communications](../communications/plan-an-email.md) |
| Next email | The earliest send date among emails not yet sent | [Communications](../communications/plan-an-email.md) |
| Latest status update | The update with the newest date | [Updates](../gatherings/monthly-updates.md) |

For example, a gathering shows 2 emails sent out of 5 planned. Five emails are linked to it, and two of them have the status Sent.

## Guest and money figures

EOIs, rooms sold and donations received can come from one of two places. Each gathering has a field called **Guest Data Source** that says which.

| Guest Data Source | Where the figures come from |
|-------------------|-----------------------------|
| Manual | The three figures the event lead enters by hand, with the Actuals As Of date |
| Salesforce | Counts taken from the guest and payment records in Salesforce |

A blank Guest Data Source counts as Manual. Today every gathering is on Manual, apart from the two used for testing in the note below. See [enter targets and actuals](../gatherings/targets-and-actuals.md).

## How Salesforce figures will be counted

When a gathering is switched to Salesforce, its figures are counted by fixed rules.

| Figure | What counts |
|--------|-------------|
| EOIs | Guests whose status is Interested or Confirmed, who are not complimentary and not children |
| Rooms sold | Confirmed guests who are not complimentary and have a room selected |
| Guests confirmed | Every confirmed guest, including complimentary guests and children |
| Guest due diligence outstanding | Confirmed guests whose due diligence is still open |
| Guest due diligence approved | Confirmed guests whose due diligence is approved |
| Donations received | Donation payments recorded against the gathering and paid in US dollars |

For example, a speaker attending as a complimentary guest is counted in guests confirmed. They are not counted as an EOI or as a room sold.

These rules are still being settled with the Salesforce team and may change before live figures arrive. See [live Salesforce figures](../coming-soon/live-salesforce-figures.md).

!!! note "Test figures"
    The connection to Salesforce is being tested. Two gatherings, Disrupting For Good 2027 and Generations Unite 2027, are switched to Salesforce and show made-up test figures for guests and income. The Leadership View labels them as test data. They will be removed before the system goes live.

## Guest details stay in Salesforce

The dashboard uses guest records for counting only. It never shows a guest's name, and guest email addresses are not held in this system.

## Income and likelihood

**Projected Income** and **Likelihood** are entered by hand on the gathering. The Leadership View multiplies them to show projected income weighted by likelihood. For example, a gathering with projected income of $500,000 and a likelihood of 60% adds $300,000 to that total.

<p class="last-updated">Last updated 2026-12-03</p>
