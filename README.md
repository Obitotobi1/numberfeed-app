# NumberFeed app

**Contract source in this repo:** [`numberfeed.py`](numberfeed.py) is the Intelligent Contract (GenVM v0.4) that this app calls: `create_feed`, `refresh` and the read methods `get_latest`, `get_median`, `get_history`, `get_feed`, `get_recent`, `get_feeds_by_owner`. The validator logic is the `refresh` method (equivalence principle `prompt_comparative`, numbers must agree within 1%, with a check that the quoted text is on the page and contains the number). `index.html` is the app. Deployed at `0x58Adc5561e29FED7bA525C3F9A2bbCBf2DAeBE39` on GenLayer Studio.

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
