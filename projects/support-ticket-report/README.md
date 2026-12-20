# Online Store Support Ticket Report (Excel)

A one-page Excel report on 640 support tickets of a fictional online store (September to November 2026): which issues, channels and cities need attention first, and three recommended actions. Built with four pivot tables, four pivot charts and a month slicer. Related projects: [Sales Executive Dashboard](../excel-dashboard/) and [Monthly Budget Tracker](../budget-tracker/).

![Report with the month slicer set to September to November](dashboard.png)

## What the report shows

The data is a fictional sample dataset, so these findings describe this sample only.

1. **Refund status tickets get the first fix.** They are the second-largest group (148 tickets, behind late delivery with 172) and have the lowest average rating of all six issue types (2.53 out of 5; the next lowest is damaged item at 2.79).
2. **Email is the slowest channel for every issue type.** Average resolution time is 49.6 hours by email against 15.5 by phone, 16.4 by WhatsApp and 20.5 by website chat. The gap is widest for refund status: 82.9 hours by email, 26.8 by phone. The data does not show why; that would need a check on staffing and escalation rules with a support team.
3. **Bengaluru is the city to start with.** Delhi, Bengaluru and Mumbai each hold about 22% of all tickets, so ticket share cannot pick a city. Bengaluru has the most low-rated tickets (rating 1 or 2): 32, one more than Mumbai's 31. What sets it apart is the trend: its low-rated tickets rose from 7 in September and 9 in October to 16 in November (30.2% of that month's tickets), the sharpest rise of any city (Delhi went from 6 to 8, Mumbai from 10 to 9). Refunds are 56% of its low-rated tickets (18 of 32) against 25% of its tickets overall, and email is 59% (19 of 32) against 23% overall. Jaipur has the highest low-rating rate (29.9%) but on only 67 tickets, so I would check it second.

**Recommended actions** (in the report's "What to do first" box):
1. Fix refund status tickets first.
2. Move refund status queries from email to WhatsApp or phone.
3. In Bengaluru, start with refund status and email tickets.

## Data

640 tickets with 8 columns, September 1 to November 30, 2026:

| Column | Meaning |
|---|---|
| Ticket ID, Date | Unique ID and the day the ticket was raised |
| Channel | WhatsApp, Phone, Email or Website Chat |
| Issue Type | Payment failed, Product question, Damaged item, Refund status, Late delivery or Wrong item |
| City, Agent | 6 cities and 5 support agents |
| Resolution Hours | Hours from opening to closing (2 to 121) |
| Rating | Customer rating after closing, 1 (very unhappy) to 5 (very happy) |

I added helper columns `R1` to `R5` (1 if the ticket has that rating, otherwise 0) and `Low Rating` (1 if the rating is 1 or 2, the two unhappy ratings).

## How it is built

- **Four pivot tables on the Report sheet and one month slicer.** The slicer filters all four tables and all four charts together. The months after November stay visible in the slicer, so new data works without changes.
- **Rating counts and average rating in one pivot table.** The `R1` to `R5` columns give the counts of each rating and the average of Rating sits beside them, so the table sorts and follows the slicer. (An XLOOKUP approach did not respond to the slicer.)
- **Two charts read from small helper pivot tables** on the `Chart Data` sheet, connected to the same slicer, so each chart plots only the one measure it needs.
- **City chart shows low-rated tickets, not ticket share.** Ticket share puts Delhi first, but it cannot separate three cities at about 22% each. Low-rated tickets, with their monthly trend, show where service is slipping.
- Maroon theme, no gridlines, equal chart sizes and a short manager brief under the charts.

![Field list of the first pivot table (issue type and total tickets)](pivot-fields.png)

## Files

[`Prem Gupta - Support Ticket Report.xlsx`](Prem%20Gupta%20-%20Support%20Ticket%20Report.xlsx): sheets READ ME, Tickets (data), Report (the one-page report shown above) and Chart Data (helper pivot tables).

## Skills used

Excel tables, pivot tables and pivot charts, slicers, IF-formula helper columns, chart design and written recommendations for a manager.
