# StockSnap

I started StockSnap with a pretty simple question: if I notice an empty box in the middle of a shift, can I get it onto the order list before I get pulled away?

**Status:** prototype · retail workflow design · private application

![StockSnap capture-to-order workflow using fictional data](assets/stocksnap-showcase.jpg)

## Why I built it

It’s easy to take a picture of an empty box and tell yourself you’ll deal with it later. Then the photo is on your phone, somebody else has a note, and whoever places the order has to piece it all together. I wanted one quick way to capture it and give the next person enough detail to act.

## From empty box to order list

1. Photograph the item or scan its barcode.
2. Review the suggested name, brand, category, and quantity.
3. Correct anything that is wrong.
4. Save the item to a shared “To Order” list.
5. Confirm that the saved record is visible and usable.

The illustration uses a fictional store and product. No workplace, customer, or live inventory information is included.

## What I worked on

- Identified and framed the operational problem.
- Defined a phone-first capture-to-order workflow.
- Guided AI-assisted implementation and revision.
- Reviewed failure cases around identification, offline work, duplicate reports, and sync status.
- Kept machine-generated suggestions editable before saving.
- Documented what requires real-device and signed-in testing.

## Product decisions

- **Review before save.** Photo and barcode recognition can be wrong, so the employee remains the final decision-maker.
- **Fast first action.** Capture starts with one prominent reporting action instead of a long form.
- **Local resilience.** A weak connection should not erase the observation or pretend it synced.
- **One active ordering record.** Repeated reports should increase useful context without creating a messy duplicate list.
- **Clear boundaries.** A private team workflow should not leak photos, records, or diagnostics into a public case study.

More detail is in [the design decisions](docs/DESIGN_DECISIONS.md), and a fictional record is provided in [sample-data/example-order.json](sample-data/example-order.json).

## How to evaluate the workflow

Start with the [design decisions](docs/DESIGN_DECISIONS.md) and [fictional sample record](sample-data/example-order.json). The intended result is one reviewable ordering record, not just a saved photo. The key design tradeoff is speed versus reliable identification: suggestions must remain editable, and local saves must be distinguished from team synchronization.

## Project status and limitations

This repository is a portfolio case study, not the full application and not a public production deployment. It demonstrates the problem framing and intended workflow. Camera behavior, barcode/photo recognition, signed-in collaboration, recovery, and end-to-end sync still require testing in the target device and environment before any production claim.

The original development repository remains private. This public repository contains no credentials, private source tree, customer data, employer details, or live service configuration.

## More of my work

[Portfolio](https://jay-clites-work-archive.the-fi9der.chatgpt.site) · [GitHub profile](https://github.com/c0in-my9r) · [LinkedIn](https://www.linkedin.com/in/justin-clites/)
