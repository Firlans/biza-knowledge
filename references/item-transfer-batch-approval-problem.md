# Item Transfer Batch Approval Problem

Use this reference when a batch picker shows stock that another approval row
already allocated, a split row shows Qty Request 0, or approval still asks for
a reason after the approver enters one on the remainder.

## Batch availability

- FINA returns warehouse stock in Unit 1. For each picker option, subtract
  quantities allocated on other active rows for the same item, batch number,
  and normalized expiry date. Convert reserved quantities with their unit
  ratios. Skip the current row so it can replace its own allocation.
- Hide options with zero balance. At selection time, recompute the balance
  from the current form and the original FINA stock, then convert and round
  down to the approval unit. The balance displayed in the picker already
  includes the subtraction.

## Remainders and approval reasons

- Group splits by the original request detail ID. In Endo Medika, the
  `APPROVAL_ITEM_KEY` for a new split carries the origin and a unique suffix.
  Firebird requires persisted approver-added rows to keep `QTY_REQUEST = 0`.
  Derive the displayed residual from original demand minus previously
  approved allocations when opening or retrying the review. An older key
  with no origin has no reliable split relationship.
- Validate the summed approved quantity against the original demand. If the
  total decreases, accept the original row's explanation or use the first
  nonempty user explanation from one of its linked splits. Transfer the
  deletion reason to the origin when the approver removes a split. Exclude
  a zero-quantity split with an explicit rejection reason from the FINA
  payload and record that reason on its origin.
- Firebird validates the persisted source row on its own. When other batches
  fill the entire demand, a source row whose own approved quantity is lower
  still needs an allocation note. Keep that automatic note distinct from a
  user reason for reducing the total.

## Retry and verification

Stop loading, update the model to clear the busy state, and restore batch and
approval actions before showing a validation error. Keep the FINA retry
behavior when Biz-A has already saved approval.

Test the same batch across two rows, a batch number with two expiry dates,
exhausted and released balances, and demand split across batches. Include a
reduced remainder, a zero-quantity remainder with a reason, and a removed
remainder. Check that the form can correct an incomplete allocation and
approve again, and verify the saved review and the FINA payload quantities.

[Approval form](<../../Endo Medika/itemTransferRequestForm.js>) · [Domain helpers](<../../Endo Medika/lib_itemTransfer.js>) · [Approval tests](<../../Endo Medika/test/itemTransferApprovalForm.test.js>)
