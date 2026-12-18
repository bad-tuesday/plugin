---
name: weekly-bad-tuesday-check
description: Use when the person asks for their weekly Bad Tuesday check, or sets up a recurring task to keep Bad Tuesday up to date. Finds anything new from the last week (renewals, certificates, monthly totals), sends it to the business's own Bad Tuesday account, and reports what was sent and what changed.
---

# Weekly Bad Tuesday check

Run only when the person asks, or as a scheduled task they set up themselves.

1. Call `what_we_need` and `list_waiting` on the Bad Tuesday connector. `list_waiting` shows `weekly_send`: whether the business's owner has turned on weekly sending in Bad Tuesday, who turned it on and when.
2. In the person's connected apps, look only at the last 7 days for things that fill one of those needs: renewal invites, certificates, quotes or policy changes from insurers or brokers; this month's payroll or sales totals by country.
3. Decide how to send:
   - Weekly sending on, and this is a scheduled run: send each item with `send_document` or `send_answer` and `weekly: true`, saying where each was found.
   - Otherwise: list what you found in one short table (what, where found) and ask which to send. Send only those, without `weekly`.
   - If the person wants this to run every week without being asked, tell them the owner can turn on weekly sending once, at the `change_at` address `list_waiting` gives. Don't send without asking until it shows as on.
4. Totals only. Never personal details of staff or customers.
5. Call `show_cover` and report in a few lines: what was sent and where each came from, what changed, and what waits for a yes.

If nothing new turned up, say so in one line.
