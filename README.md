# myfolyo-landing

Static site served on myfolyo.in by Vercel (no build step).

Since December 2026 it is a single **shutdown notice**: MyFolyo is now FolioQ, myfolyo.in closes on
**9 January 2027**, go to https://folioq.in. The old waitlist page (Formspree form, pricing, comparison
table, success page) is removed; it is in git history before this change.

- `index.html` is the notice. The date appears in four places: search for `9 January 2027` and `2027-01-09`.
- `vercel.json` serves the notice for every path (old links such as `/success` land on it) and sends `noindex`.

After the domain closes there is nothing to redirect; delete the Vercel project once the waitlist
submissions you are allowed to keep are exported from Formspree.
