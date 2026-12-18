---
name: set-up-bad-tuesday
description: Use when the person asks to set up Bad Tuesday, get their insurance into Bad Tuesday, check their business insurance with Bad Tuesday, or fill a gap Bad Tuesday shows. Finds their insurance documents and business totals in the apps they have connected, asks which to send, and sends the approved ones to Bad Tuesday.
---

# Set up Bad Tuesday

Bad Tuesday keeps one business's insurance record: what cover it has, what's missing and what may be paid twice. It fills from documents and totals the person sends. Everything sent waits for the business's yes in Bad Tuesday unless they green-lit that kind.

Only do this when the person asked for it. Use only the apps they have connected to this chat.

## Steps

1. Call `what_we_need` on the Bad Tuesday connector. It lists the documents and answers that would fill the record, and why.
2. Look for them in the person's connected apps:
   - Email: messages from insurers and brokers in the last 15 months with policy summaries (schedules), certificates, renewal invites, quotes or invoices attached. Search for words like policy, schedule, certificate, renewal, insurance, cover, and the names of insurers or brokers already in the record.
   - Files: a folder named insurance, policies or compliance.
   - Accounting: last year's sales by country and payroll totals by country.
   - Store or stock system: where stock is held and roughly what it's worth.
3. Before sending anything, show the person one short table: what you found, where you found it, and which need it fills. Ask which to send. Never send without that yes.
4. Send what they approve:
   - Documents with `send_document`: `kind` (policy, payroll, sales, stock, other), `filename`, the file as `content_base64` or as a file they uploaded in the chat, and `found_in` (for example "email from the broker, 3 Mar 2026"). If the file can't be passed, give the person the one-time upload link the tool returns.
   - Totals with `send_answer`, using the question ids from `what_we_need`. Totals by country (and US state) only.
   - Anything Bad Tuesday shows that is wrong, with `send_correction`.
5. Never send personal details of staff or customers: no names, salaries of individual people, home addresses, or health information. Payroll goes as totals.
6. Finish with `show_cover` and tell the person in two lines what changed and how many items wait for their yes.

## What Bad Tuesday doesn't do here

It shows facts and gaps. It doesn't recommend what to buy, and nothing is bought, changed or cancelled from the chat. Buying happens at www.badtuesday.co.uk.
