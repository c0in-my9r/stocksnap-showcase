# StockSnap

> A sanitized product case study about capturing an out-of-stock item quickly and turning it into an accurate ordering task.

![Illustrated StockSnap workflow using fictional data](assets/stocksnap-workflow.svg)

## The problem

During a busy shift, a worker can notice an empty product box long before there is time to stop, find a form, and enter every detail. Notes, texts, photos, and memory then become separate systems. The useful question was:

> How can someone capture what they saw in seconds, review the important details, and leave the ordering list better than they found it?

## The focused workflow

1. Photograph the item or scan its barcode.
2. Review the suggested name, brand, category, and quantity.
3. Correct anything that is wrong.
4. Save the item to a shared “To Order” list.
5. Confirm that the saved record is visible and usable.

The illustration uses a fictional store and product. No workplace, customer, or live inventory information is included.

## My contribution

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

## Current status

This repository is a portfolio case study, not the full application and not a public production deployment. It demonstrates the problem framing and intended workflow. Camera behavior, barcode/photo recognition, signed-in collaboration, recovery, and end-to-end sync still require testing in the target device and environment before any production claim.

The original development repository remains private. This public repository contains no credentials, private source tree, customer data, employer details, or live service configuration.

