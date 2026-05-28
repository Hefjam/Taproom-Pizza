# The Taproom · Pizza — Ordering App

Canonical source for **The Taproom Pizza** table-ordering web app.

`index.html` is a self-contained single-page app: customers scan a table QR
code, browse the menu, add pizzas and extras, and place an order. It is the
single source of truth for this app — do not keep duplicate copies in other
repositories.

## Files

| File         | Purpose                                          |
|--------------|--------------------------------------------------|
| `index.html` | The full ordering app (standalone, no build step)|

## Editing

The app is a single HTML file with inline styles and scripts, so you can edit
it directly and open it in a browser to preview. Commit and push changes to
this repo; this is the version that should be deployed.

## History note

This repo previously held a manually-uploaded copy named
`The Taproom Pizza _standalone_.html` (2026-05-14). That copy had fallen
behind the actively-developed version (line-item cart, GDPR marketing opt-in,
email receipts, session order history, bug fixes). It was replaced with the
current version and renamed to `index.html` so the repo can be deployed as a
page.
