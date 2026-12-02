# NumberFeed app

**Contract source in this repo:** [`numberfeed.py`](numberfeed.py) is the Intelligent Contract (GenVM v0.4) that this app calls: `create_feed`, `refresh`, `set_threshold`, `clear_alert` and the read methods `get_latest`, `get_median`, `get_history`, `get_change`, `get_alerts`, `get_feed`, `get_recent`, `get_feeds_by_owner`. The validator logic is the `refresh` method (equivalence principle `prompt_comparative`, numbers must agree within 1%, with a check that the quoted text is on the page and contains the number). `index.html` is the app. Deployed at `0x1a9Be0E69Fa98002553FEC5627E4ce3D9f895293` on GenLayer Studio.

A web app for NumberFeed, a tiny oracle on GenLayer. Register a public web page and describe the number to read from it. Press Refresh: validators read the page, pull out the number and must agree within 1%. The app shows the latest value, the quote from the page that backs it, the median and the history.

Live app: https://obitotobi1.github.io/numberfeed-app/

## Honest results

Every write is checked three ways before the app says it worked: the wallet confirmation, the execution result of the transaction, and a read-back from the contract. If validators could not verify a number on the page, the app says so and the old value stays; it never shows a made-up number. Since Studio v0.123 every write needs a fee, so the app estimates it with `estimateTransactionFeesForWrite` and sends it with the transaction.

## Use it

1. Get test GEN: open https://studio.genlayer.com and use the drop icon next to your balance.
2. Open the live app and press **Connect wallet**.
3. Register a feed, for example name `RFC 2606 number`, page `https://www.rfc-editor.org/rfc/rfc2606.txt`, number `the RFC number shown in the document header`.
4. Select it and press **Refresh with validators**. After about a minute it shows 2,606 with the quote "Request for Comments: 2606".

Tip: only the first 8,000 characters of a page are read, so pick numbers near the top of the page.

## Run it yourself

It is a single `index.html`. It loads `genlayer-js` 2.x from esm.sh. To use another deployment, paste its address in the box at the top.

## Tests

Tested in a real browser against a stand-in for the SDK that rejects writes without a fee: empty state, https check, create feed, unreadable result reported as not a success, a value shown with its quote, accepted-but-not-stored reported, and no sideways scroll on a phone.


## v1.1: change tracking and threshold alerts

New in this version (contract and app):

- **Change and trend.** `get_change(feed_id)` returns the move between the last two readings in basis points (100 = 1%) and UP / DOWN / FLAT. The app shows it under the latest value, for example "▲ UP 10.00% since the previous reading".
- **Threshold alerts.** The feed owner sets a threshold with `set_threshold(feed_id, threshold_bps)`. When a refresh moves the number by at least that much, the feed's alert flag is raised. A failed or unreadable refresh never raises or changes an alert. `get_alerts(limit)` lists feeds currently in alert, and the owner can reset the flag with `clear_alert`. The app has an owner-only box to set the percent and clear the alert.
- **Safety.** Only the feed owner can change the threshold or clear the alert, the threshold is limited to 0-100000 basis points, and the percent math is integer only (rounded toward zero, no base means no percent).
- **Tests.** 5 new tests cover the percent math, trend, owner-only rules, alert raise and clear, and refreshes that fail. 17 tests pass in total (`python -m pytest tests -q` in the contract repo).
