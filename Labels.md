**NOTE:** The premise here is that once an RFW is posted, it is ready to be evaluated. In other words, Product should make sure to not have lingering RFWs in the `Requests` repo before they are actually ready to be reviewed by R&D. One can adopt a tool such as Obsidian for working on RFWs locally.

## Status

- `STAGE-0: Planning` is given to an RFW to indicate that it is being prepared
- `STAGE-1: Review` is given to an RFW to indicate that the RFW is being reviewed
- `STAGE-2: Allocated` is given to an RFW to indicate that the RFW has been allocated i.e. there is an agreement that it will be fulfilled in a given window
- `STAGE-3: Commenced` is given to an RFC to indicate that its fulfillment is in progress

**Status** labels are always with color and are always assigned by R&D.

## Context

- `Draft` is given to an RFC to indicate that it is draft status
- `Blocked` is given to an RFC to indicate that something is blocking it
- `Sealed` is given to an RFC at the point in time when it is sealed and ready for commencement
- `Fulfilled` is given to an RFC to indicate that the underlying specification has been fulfilled
- `Tested` is given to a fulfilled RFC once it has been properly tested
- `Released` is given to a fulfilled and tested RFC once it has been merged and when applicable, is available in

**Context** labels are always black and are always assigned by R&D.

## Misc

In addition to **Status** and **Context** labels, there can be miscellaneous labels. Miscellaneous labels can be added to both RFWs and RFCs.

**Misc** labels are always white and are the only kind of labels that Product can assign.

## Notes

- White background labels can be used to give additional context to things but must be categorized  (e.g. `TOPIC: UX` for anything that relates to the topic of UX improvements)
- White background labels must not have any descriptions, the label itself must be self-explanatory
- All other labels must have a description