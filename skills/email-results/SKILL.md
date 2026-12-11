---
name: email-results
description: Summarise how recent Mercleo emails performed, with deliveries, opens, clicks, bounces and unsubscribes in plain words. Use when someone asks how their emails, newsletters or campaigns did.
---

# Email results from Mercleo

## Steps

1. Get the recent sends with the Mercleo connector's `list_recent_emails` tool. Use the number the person asked for, or the last five.
2. For an email the person wants in depth, read `get_campaign_results` with its id from step 1. That adds complaints and unsubscribes.

## The answer

- Lead with one sentence on how the emails did overall.
- Then a table: email, sent date, delivered, open rate, click rate, bounces.
- Call out the best and the weakest email by open and click rate, and any email with a high bounce, complaint or unsubscribe count.

Rates come from Mercleo. Don't compare them with industry benchmarks unless the person asks, and then say where the benchmark comes from.
