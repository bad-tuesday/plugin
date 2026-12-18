---
name: weekly-bad-tuesday-check
description: Use when the person asks for their weekly Bad Tuesday check, or sets up a recurring task to keep Bad Tuesday up to date. Sends anything new from the last week (renewals, certificates, monthly totals) and reports what changed.
---

# Weekly Bad Tuesday check

Run only when the person asks, or as a scheduled task they set up themselves.

1. Call `what_we_need` on the Bad Tuesday connector.
2. In the person's connected apps, look only at the last 7 days for things that fill one of those needs: renewal invites, certificates, quotes or policy changes from insurers or brokers; this month's payroll or sales totals by country.
3. If the person set this up as a scheduled task and said to send without asking, send what you found with `send_document` or `send_answer`, saying where each was found. Otherwise list what you found and ask first.
4. Totals only. Never personal details of staff or customers.
5. Call `show_cover` and report in two lines: what changed, and what waits for a yes.

If nothing new turned up, say so in one line.
