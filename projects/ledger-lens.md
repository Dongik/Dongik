# Ledger Lens

[Open the receipt demo](https://ryan-lee-workbench.dochsuri-remoteswitch.workers.dev/ledger) · [All projects](../README.md)

I built this review screen to keep the original receipt visible while someone corrects an expense. The model proposes seven fields. The person reviewing them decides what goes into the CSV.

## A two-minute test

Choose **Sample receipt** and run **Extract with AI**, or enter the values below manually.

| Vendor | Date | Reference | Currency | Subtotal | Tax | Total |
| --- | --- | --- | --- | ---: | ---: | ---: |
| Cedar Coffee | 2026-12-20 | R-204 | USD | 25.00 | 2.00 | 27.00 |

1. Change tax to 3.00 and leave the total at 27.00. The review should flag the discrepancy.
2. Restore tax to 2.00 and change the reference to R-240. The arithmetic passes even though the reference is wrong.
3. Compare the reference with the receipt, correct it to R-204, then download the CSV.

This is why the original document stays beside the editable fields. A calculation can catch an inconsistent total, but it cannot verify a vendor, date, or reference.

The CSV export runs in the browser. The image goes to the model when you request extraction. Use the sample documents to try it.
