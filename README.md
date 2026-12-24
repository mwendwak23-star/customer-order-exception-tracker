# Customer order exception tracker

This starter project uses five fictional orders to demonstrate a customer support handover. It was prepared with AI assistance for learning. It contains no customer or employer records and has never been deployed for an employer. Ken should review and personalize it before publication.

## Run a handover

Open [orders.csv](orders.csv) in a spreadsheet. Use **15 January 2026 at 12:00 EAT** as the fictional review time. All timestamps are in East Africa Time.

1. Filter out Closed rows and sort Next update due from earliest to latest. An open case is overdue when its deadline is earlier than the review time. A blank deadline on an open case needs immediate correction.
2. Start with DEMO-01. The delivery update is one hour overdue. The delivery coordinator should contact the carrier supervisor, update the customer even if the parcel is still missing, then record the time, action and next promised update. The coordinator keeps ownership until another owner accepts a handover.
3. Check DEMO-03 next. Its update is due at noon. If stock is still unconfirmed, ask the inventory lead for alternatives and communicate the options before agreeing on a new deadline.
4. For DEMO-02 and DEMO-04, follow up with the assigned teams before the stated deadlines. Escalate any missed update to the team lead. Never record payment credentials in this file.
5. Close a case only after confirming the resolution and informing the customer. Record the closure reason, clear the next deadline and mark the update status Closed, as in DEMO-05.

## Check your work

At noon, one case is overdue, one is due now, two are upcoming and one is closed. Update status is a manual snapshot. Recalculate it whenever the review time or a deadline changes. For practice, move the clock to 13:30 without changing the rows. DEMO-02 should now be overdue too.
