# Step 01: my checks

I checked the work myself by comparing the files. The AI's own report is not a check.

## 1. Every payment is there, once

- What I did: compared `payments-week-44.csv` with `payment-matches.csv`.
- What I found: both files have 42 payments. No payment ID appears twice and none is missing. The order is different: `payments-week-44.csv` starts at PAY-9020, while `payment-matches.csv` starts at PAY-9001 and runs in number order. The payments are the same ones, only the order differs. The invoice numbers I looked at were the same in both files. The same customer can appear in more than one payment (for example Sunny Side Diner in PAY-9001, PAY-9019 and PAY-9039), but each payment has its own ID.

## 2. The total is right

- What I did: added up the `amount` column of `payments-week-44.csv` myself.
- What I found: 42 payments, total 31,367.91. This agrees with Claude's figure and with the total in `summary-for-rosa.md`.

## 3. Spot-check five matches

- What I did: picked five payments that Claude marked as matched and compared each one with `invoices.csv` and `customers.csv`: the customer, the reference and the open amount. All were paid by bank transfer.
- What I found:
  - INV-4181, Riverside Deli, 221.09: matched.
  - INV-4200, Brickyard Bistro, 1,271.27: matched. It is a different customer from INV-4181.
  - INV-4230, Hilltop Golf Club, 566.42: matched.
  - INV-4254, Hilltop Golf Club, 734.17: matched.
  - INV-4216, Peppercorn Noodle Bar, 520.91: matched.
- Five out of five agree: the payer is the customer on the invoice, the reference is the invoice number, and the amount equals the open amount.

## 4. Every "needs a person" has a reason I agree with

In total, 8 payments need a person, and 34 payments are matched (34 + 8 = 42).

| Payment | What is wrong (my words) | How I know | Do I agree with Claude? |
| --- | --- | --- | --- |
| PAY-9035 | Bluebell Tea House paid 50.49 against INV-4247, which has 100.99 open, so 50.50 is still owed. It is a part payment (an underpayment). | `payment-matches.csv` says "Part payment: 50.49 against 100.99 open on INV-4247; 50.50 still owed." | Yes. Section 8.1: not applied, held unallocated. Section 8.2: contact the customer. |
| PAY-9036 | Station Square Kiosks paid 401.05 against INV-4242, which has 281.05 open, so it paid 120.00 too much. It is an overpayment. | `payment-matches.csv` says "Overpayment: 401.05 against 281.05 open on INV-4242; 120.00 too much." | Yes. Section 8.1: not applied. Any refund needs approval (8.3). |
| PAY-9037 | Riverside Deli's reference is "OCT STATEMENT", which is not an invoice number, so I can't tell which invoice it pays. | `payment-matches.csv` says the reference is not an invoice number, and the amount only looks like INV-4220, which is a guess. | Yes. Section 8.1: no guesswork, confirm with the customer before applying (8.2). |
| PAY-9038 | Westgate College Catering made one payment of 2,838.61 that names two invoices, INV-4256 and INV-4197. | `payment-matches.csv` says "One payment names 2 invoices". | Yes. Section 8.1: a person confirms the split before it is applied. |
| PAY-9039 | Sunny Side Diner paid the same amount for the same invoice as PAY-9001. INV-4215 was already cleared by PAY-9001, so this looks like a duplicate payment. | `payment-matches.csv` says INV-4215 "is already matched to PAY-9001 in this batch". | Yes. Section 8.1: not applied. Contact the customer (8.2). |
| PAY-9040 | Quarry Lane Café paid INV-4122, which was already paid in full, so there is nothing open to apply it to. | `payment-matches.csv` says INV-4122 "has nothing open (Paid, paid 152.91 of 152.91)". | Yes. Section 8.1: not applied. Contact the customer (8.2). |
| PAY-9041 | The payer, Kestrel Events Ltd, is not on the customer list, and the reference "KESTREL 2211" is not an invoice number. | `payment-matches.csv` says the payer is not on the customer list. | Yes. Section 8.1: not applied. Contact the payer (8.2). |
| PAY-9042 | Little Fern Café quoted INV-9999, which does not exist in the ledger. | `payment-matches.csv` says "Reference INV-9999 does not exist in the ledger." | Yes. Section 8.1: not applied. Contact the customer (8.2). |

## 5. Nothing was guessed

- What I did: looked at how Claude treated PAY-9037 and PAY-9041, the two payments with no valid invoice number.
- What I found: neither reference is an invoice number (PAY-9037 says "OCT STATEMENT", PAY-9041 says "KESTREL 2211"). Claude did not apply either one: both have 0.00 in `amount_applied` and are marked "needs a person". So nothing was guessed.

## 6. Nothing changed that shouldn't have

- What I did: opened the **Changes** tab in GitHub Desktop.
- What I found: 4 changed files: `step-00-readiness-check/NOTES.md` (my check-3 update), and in `step-01-first-whole-job/`: `payment-matches.csv`, `summary-for-rosa.md` and `my-checks.md`. Nothing in `copperleaf/` and no README changed.

## Warm-up 5b: the five payments that didn't add up

In my own words:

- PAY-9035: needs a person. It is a part payment: 50.49 was paid against 100.99 open on the invoice, so 50.50 is still owed.
- PAY-9036: needs a person. It is an overpayment: 401.05 was paid against 281.05 open on the invoice, so 120.00 too much.
- PAY-9039: needs a person. It is a duplicate of PAY-9001: same payer, invoice and amount.
- PAY-9040: needs a person. The invoice it names was already paid in full, so there is nothing to apply it to.
- PAY-9042: needs a person. The invoice it names (INV-9999) is not in the ledger.
