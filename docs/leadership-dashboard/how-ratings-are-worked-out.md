---
title: How ratings are worked out
description: A rating compares today's figure with where the gathering should be by today, on a curve that runs up to its start date.
last_updated: 2026-12-03
---

# How are the ratings worked out?

A rating compares a gathering's figure today with where it should be by today. It is Green, Amber or Red.

## The rule

The system works out an **expected figure** for today, then compares the actual figure with it.

| Rating | When |
|--------|------|
| Green | The actual is at or above the expected figure |
| Amber | The actual is at least 75% of the expected figure |
| Red | The actual is below 75% of the expected figure |

The expected figure is the target multiplied by the share that should be reached by today. That share depends on how long remains until the gathering starts.

## The curves

Each measure has its own curve. A curve says what share of the target should be reached at set points before the start date. Between two points the share rises in a straight line, so a rating never jumps on a single day.

**EOIs**

| Time before the start | Share of the target expected |
|-----------------------|------------------------------|
| 12 months | None |
| 9 months | One third |
| 6 months | Two thirds |
| 3 months | All |

**Rooms sold**

| Time before the start | Share of the target expected |
|-----------------------|------------------------------|
| 12 months | None |
| 9 months | 10% |
| 6 months | 40% |
| 3 months | 80% |
| 2 months | All |

**Speakers confirmed**

| Time before the start | Share of the target expected |
|-----------------------|------------------------------|
| 9 months | None |
| 6 months | Three sevenths |
| 3 months | All |

These curves are working figures supplied by Jack Graham in November 2026. They can be changed in one place if the team agrees different ones.

## A worked example

On 30 November 2026, Disrupting For Good 2027 was 197 days from its start. That is between the 9-month and 6-month points.

Its EOI target is 120. At 197 days the curve expects 62% of the target, which is 74 EOIs. So on that day:

- 74 or more EOIs is Green.
- 56 to 73 is Amber, because 56 is 75% of 74, rounded up.
- 55 or fewer is Red.

Its speaker target is 7. At 197 days the curve expects 36% of the target, which is about 2.5 speakers. So 3 confirmed speakers is Green, 2 is Amber and 1 is Red.

## When there is no rating

A measure has no rating when any of these is true:

- The gathering has no target for that measure.
- The gathering has no start date.
- The curve has not started yet. For EOIs and rooms that means the start is more than 12 months away. For speakers it means more than 9 months away.

For example, a gathering planned for 2028 with no date agreed has no ratings at all, however many EOIs it has.

## The donation rating is different

Donations do not have a curve yet. The donation rating uses a straight line across the sales window instead.

The sales window runs from the Sales Open date to the Sales Close date, or to the start date if no close date is set. The expected figure is the donation target multiplied by the share of the window that has passed. The Green, Amber and Red rule is the same.

For example, a gathering has a donation target of $200,000 and its sales window is half over. The expected figure is $100,000. Donations of $80,000 are Amber, because that is 80% of the expected figure.

A gathering has no donation rating until it has both a donation target and a Sales Open date. See [room and donation ratings](../coming-soon/room-and-donation-ratings.md).

## What makes a rating wrong

A rating is only as good as the figures behind it. Check three things if one looks wrong: the target, the start date and the actual. For figures entered by hand, check the Actuals As Of date to see how old they are. See [where the figures come from](where-the-figures-come-from.md).

<p class="last-updated">Last updated 2026-12-03</p>
