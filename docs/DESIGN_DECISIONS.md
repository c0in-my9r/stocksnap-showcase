# Design decisions

## Optimize for interruption

The workflow begins with the observation a worker can make immediately: “this item needs attention.” Optional detail can follow, but the observation should survive an interruption.

## Treat recognition as a draft

Barcode lookup, OCR, and image recognition can speed up entry. They do not replace review. Suggested details should be visibly editable, and the save action should make the employee’s confirmation explicit.

## Make sync status truthful

“Saved on this phone” and “synced with the team” are different states. The interface should say which one is true, retain failed work, and offer a retry path without asking someone to recreate the item.

## Handle duplicate observations deliberately

Two workers may report the same item. The system should preserve the useful evidence—who observed it, when, and any notes—while presenting one understandable active ordering task.

## Protect the operational context

Product photos, staff notes, account identifiers, and ordering history belong in the private application. A public portfolio can explain the decision-making with fictional data and an interface illustration instead of exposing the working dataset or deployment configuration.

## Verification boundary

This case study does not claim that every part of the private application is production-ready. A complete verification run would include a physical phone, camera permission, a known and unknown barcode, an offline save, reconnection, a second signed-in account, and confirmation that the final ordering record appears once with the expected details.

