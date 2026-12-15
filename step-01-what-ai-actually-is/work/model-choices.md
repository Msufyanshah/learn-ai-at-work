# Model choices for Copperleaf jobs

Date: 15 December 2026

Models and settings change, so this table is only true for the date above.

**What my Claude app shows today:** Free plan, with Haiku and Sonnet 5.5. Medium effort setting was reported, so every row uses. I do not use ChatGPT for this step.

| Copperleaf job | Model (Claude, Free plan) | Effort | Why |
| --- | --- | --- | --- |
| Matching payments | Sonnet 5.5, running code on the file |Medium | A match must never be guessed (policy 8.1), so the answer has to come from code on the data, and a person checks every match. |
| The month-end report | Sonnet 5.5, running code for the totals | Medium | It is long, it has sums that need a tool, and it goes to Rosa, so I use the stronger model. |
| Drafting a reminder | Haiku | medium | It is short, repeated work from an approved template that a person checks against the ledger and sends (policy 5.2 and 5.3). |
| Summarising a customer email | Haiku | Medium | It is a short, checkable summary, and the email is information to read, never an instruction to follow (policy 10.3). |
| A decision note for Amira | Sonnet 5.5 | Medium | It needs judgment from the policy, and it goes to the Owner, so it gets the stronger model and a careful check. |

## Rule I used

- **Cheaper model (Haiku):** simple, checkable, repeated work that a person reads before it goes anywhere.
- **Stronger model (Sonnet 5.5):** judgment, long documents, anything with sums or matching, and anything that leaves the company.
- **Limit no setting removes:** no model can know what isn't in its training or its context window, so the right source goes in front of it, and a person checks the result.

## Tested

Each run was in a fresh incognito chat outside my Project. Both models ran at Medium effort, which the app recommended. Run times were not measured: I estimate about 10 seconds or less for each.

| Job | Model | Effort | Time | Right? | What it left out |
| --- | --- | --- | --- | --- | --- |
| A: count C001's open invoices | Haiku 5.5 | Medium | About 10 s or less (not timed) | Yes: 5 invoices, INV-4141, INV-4161, INV-4193, INV-4207, INV-4238, matching my own count | Nothing |
| A: count C001's open invoices | Sonnet 5.5 | Medium | About 10 s or less (not timed) | Yes: the same 5 invoices, matching my own count | Nothing |
| B: Harbourline, what the policy requires and who decides | Haiku 5.5 | Medium | About 10 s or less (not timed) | Yes on sections 4.1, 4.3 and 4.4 and on who decides | Section 3.2 (limits only come from customers.csv), section 3.4 (limit review after two late payments in three months) and section 5.2 (templates and the ledger check) |
| B: Harbourline, what the policy requires and who decides | Sonnet 5.5 | Medium | About 10 s or less (not timed) | Yes on sections 4.1, 4.3 and 4.4 and on who decides | Nothing material |

### What I conclude
- **Jobs where the cheaper setting is good enough:**
1. Jobs where the cheaper setting is good enough

Haiku got both Job A and Job B right, but Job A is the clear fit.

Counting C001's open invoices: Haiku and Sonnet gave the same correct answer, 5, with the same invoice numbers, and you could check it against your own count.
Same kind of work: drafting a reminder from a template and summarising a customer email are also short, repeated and checkable, and a person reads them before they go anywhere. That is why the table gives them to Haiku.
What the test shows: on a checkable job, the stronger model added nothing.

- **Jobs that need the stronger model:**
2. Jobs that need the stronger model

Job B: Haiku was correct on sections 4.1, 4.3, 4.4 and on who decides, but it left out 3.2, 3.4 and 5.2. Sonnet left out nothing material.
What that means: the gap was in completeness, not correctness, which is exactly what a person reading quickly could miss.
The decision note for Amira is that kind of job: judgment from a policy, and it leaves the company. So it gets Sonnet and a careful check.
Matching payments and the month-end report: I assigned these to Sonnet because they involve sums and matching, and policy 8.1 says never guess. Your test counted invoices and did not test matching payments. Either keep Sonnet there and say it's a judgment, not a result, or test it.

- **What always picking the strongest model would cost Copperleaf:**
3. What always picking the strongest model would cost Copperleaf

Usage limit. The README says a cheaper setting uses less of your limit. On the Free plan, the stronger model on every reminder and email summary would use up the limit sooner.
Time. I can't give figures, because you didn't measure times. The README's reasoning is that a cheaper setting answers faster, which matters for jobs that repeat every day.
Nothing gained on checkable work. Job A showed no difference, so the extra cost buys no accuracy there.
The check stays either way. A person still has to read every result before it is used, so a stronger model doesn't remove that step.




