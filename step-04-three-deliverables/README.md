# Step 04: One Job, Three Deliverables

> 🚧 **Under development.** This step is written in full and is being tested with learners. Expect small changes.

Turn one piece of receivables work into the three things a business actually uses: a sheet, a doc and a short deck. From Copperleaf's open invoices you make them as Claude **artifacts**, live pieces of work that you keep editing: an aged receivables sheet, a one-page memo on the accounts most overdue, and five slides for the owner's Monday meeting. You improve the memo together with Claude, and when all three are final you save a copy of each as a file in your folder, where the team can find it.

> 🍃 **Copperleaf's ask:** Amira, Copperleaf's owner, asks every month how much customers owe and who is late. She wants one sheet she can sort, one page she can read, and slides she can show the bank.

> ⏱️ **About 5 to 6 hours**, including the reading. Good places to pause: after instruction 4, after instruction 6a, and after the checks. Your artifacts stay in Claude's **Artifacts** tab between sittings. Your files stay in your folder and the thread keeps its history, so you can stop at any of these and carry on later.

> ⭐ **Core path: about 2 to 3 hours.** On the [core path](../README.md#the-core-path-and-the-full-route), skip the optional ChatGPT part and the instructions marked ➕ (5a, 6a, 7a, 10 and 11), and do everything else. Read [One job, three deliverables](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/one-job-three-deliverables/) first, take the Check yourself round, then read only the sections behind the questions you missed. On the full route, do and read it all.

> 🎯 **The AI skill in this step:** turning one set of checked figures into the three things a business uses (a sheet, a doc and slides) as live Claude artifacts, improving them together with Claude, and keeping all three in agreement. Copperleaf is only the material. The facts below are all the receivables knowledge this step needs.
>
> **Facts for this step**
>
> - The date is **Monday 2 November 2026**. **Days overdue** = 2 November minus the due date. The age bands are not yet due, 1 to 30, 31 to 60, 61 to 90 and over 90 days ([Receivables in five minutes](../copperleaf/README.md#receivables-in-five-minutes)).
> - Rosa has already decided what happens to the eight payments that needed a person in step 03. Her decisions are in [`start/rosas-decisions.md`](start/rosas-decisions.md): you don't work them out.
> - A disputed invoice goes on its own line, never in the bands.
> - The memo cites two parts of the policy: section 4 (holds) and section 5 (the reminder schedule).

## Learn first

Read these in [The AI Agent Factory](https://agentfactory.panaversity.org/) before you start:

- [Build Something](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/overview/): what the apps can make, and in what form.
- [Where your work is saved](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/where-your-work-is-saved/): where each deliverable ends up, and how to keep it.
- [Sheets](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/sheets/): the aged receivables sheet.
- [Docs](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/docs/): the one-page memo.
- [Slides](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/slides/): the five slides.
- [One job, three deliverables](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/one-job-three-deliverables/): the pattern this step follows, and the book's version of this step.
- [Data](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/data/): working with a table of data, and, under "Going further", a dashboard connected to practice data (paid plan): the book's place to connect a data source.
- [Design](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/design/) and [Whiteboard](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/whiteboard/): optional: two more forms a deliverable can take.
- [Check yourself](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/check-yourself/): the final round, with a score for each exam domain. Do it on your own, without AI help, when you finish the step: your submission checklist asks for its scores.

## Why this step matters

In step 3 the AI gave you a table and a page of text. Real work arrives in other shapes: a spreadsheet someone sorts and filters, a document someone signs, slides someone presents. Claude can now make all three as **artifacts**: a live sheet, doc or deck that stays in your Claude account and that you, and Claude, keep editing. A file you save from an artifact is only a copy: it doesn't change when the artifact does, so you save copies last, once the work is final. The skill is not "make slides". It is keeping one set of facts true in every shape: if the sheet says customers owe one amount and the slides say another, the bank stops trusting all of it.

An **aged receivables report** sorts what customers owe by how late it is. It is one of the first things an owner, an auditor or a bank asks for, so it is worth getting exactly right.

## What you will learn

- How to ask for a deliverable in the form its reader needs: a sheet, a document or a deck.
- How to make three deliverables from one set of figures, so they agree.
- The difference between an artifact you keep editing and a file you save from it, and how to keep a copy in your folder.
- Four ways to improve a doc: type in it yourself, ask Claude about some selected words, leave a comment for Claude, or ask in the chat. A sheet and a deck change in the same ways: type in them, ask Claude about a part, or ask in the chat.
- How to check who can open an artifact before anyone else sees it.
- How to check a deliverable's numbers against its sources, not against each other.
- Optional, on a paid plan: when a connector to your data beats uploading a file.

## What you will make

Three artifacts in Claude, which stay in its **Artifacts** tab, and a copy of each in this step's `work/` folder:

- The sheet **Copperleaf aged receivables**, saved as `work/claude/aged-receivables.xlsx`: every open invoice with its customer, due date, days overdue and age band, and a summary of totals by band and by customer
- The doc **Overdue accounts memo**, saved as `work/claude/overdue-memo.docx`: a one-page memo to Amira on the accounts most overdue, with what the policy says to do about each
- The slides **Monday meeting**, saved as `work/claude/monday-slides.pptx`: five slides for Amira's Monday meeting
- `work/claude/figures.csv`: the checked figures every later step uses
- Optional: `work/chatgpt/`, the same files made in ChatGPT
- `work/my-checks.md`: the total and the age you worked out by hand, the result of every check, and whether all three deliverables agree
- Optional, on a paid plan: `work/dashboard-note.md`, on the same view built as a dashboard through a connector
- `NOTES.md`: the name of each artifact and where its copy is saved, one line for each of the four ways you improved the memo, one line for each of the three ways you changed the slides, and (if you used ChatGPT) how the two apps compared

## Key concepts

- **Aged receivables:** what customers owe, sorted into age bands by how many days each invoice is past its due date.
- **Age band:** a range of days overdue, here: not yet due, 1 to 30 days, 31 to 60, 61 to 90 and over 90.
- **Days overdue:** the number of days from an invoice's due date to the report date. Copperleaf's report date is Monday 2 November 2026.
- **Deliverable:** a finished piece of work in the form its reader uses, such as a sheet, a document or a deck.
- **Artifact:** a live doc, deck or sheet that you keep editing. It is kept in your Claude account, in the Artifacts tab and in the chat that made it, and it starts private.
- **Copy:** a file saved or exported from an artifact, such as a Word or Excel file. It doesn't update when the artifact changes.
- **Connector:** a link that lets the app read from another service, such as Google Drive, instead of a file you upload.

## Do it with Claude

> 🛠️ **Work with the [Panaversity AI Method](../docs/panaversity-ai-method.md).** Read Copperleaf's ask and the submission checklist first, use the prompts below as your brief (changing or writing them where this step says so), then improve your work with the [prompt for anything you write](../docs/panaversity-ai-method.md#a-prompt-for-anything-you-write), and check and keep it as **Check it** and **Keep it** say.

**1. Sync and open your project.** Sync your fork and pull in GitHub Desktop, as in step 3. Then open your Claude project's main chat for this step.

**2. Check that Claude can make artifacts and files.** In Claude Desktop, **Settings → Capabilities** must have **Create and edit files** turned on (Step 00, A6). Without it, Claude can describe a spreadsheet but can't make one. Then find the **Artifacts** tab in Claude's sidebar: the sheet, doc and slides you make in this step will stay there.

> 🆓 **On the free route:** docs and slides work on every plan, but sheets need a paid plan. Make the book's free-plan version instead: in instruction 5, ask for a doc called "Aged receivables sheet" that holds only the two tables, and in instruction 8 save it as a Word copy, `work/claude/aged-receivables.docx`. Its totals are Claude's own arithmetic, not formulas, so add the band totals up yourself in [Check it](#check-it). Without a project on your folder, download each copy from the chat and move it into `work/claude/` yourself (Step 00, A9).

**3. Settle the figures first.** One set of figures, then three shapes. First, Rosa has read your step 03 summary and decided on the eight payments that need a person: apply three as the files show, and hold the other five (Riverside's until Ben confirms it with the customer, which you do in step 09). Her decisions are written down for you in [`start/rosas-decisions.md`](start/rosas-decisions.md). Read it once; you don't need to copy it anywhere. Then paste:

```text
I'm doing Step 04 of the bootcamp. First, settle the figures, and make no deliverables yet.

Start from copperleaf/invoices.csv (the ledger before last week's payments) and apply last week's payments using my checked matches in step-03-first-whole-job/work/claude/payment-matches.csv: apply the rows marked "matched" (with any correction I noted in step-03-first-whole-job/work/my-checks.md), and the three payments Rosa approved in step-04-three-deliverables/start/rosas-decisions.md, exactly as she approved them. Leave every other "needs a person" payment unapplied, and give me the total left unallocated.

Then, as of Monday 2 November 2026, list every invoice still open, with customer, invoice date, due date, amount still open, days overdue (2 November minus the due date) and age band: not yet due, 1-30, 31-60, 61-90, over 90. Keep disputed invoices out of the bands and show them on their own line.

Save it as step-04-three-deliverables/work/claude/figures.csv and tell me: the total still open, the total in each band, the disputed total, and the five customers who owe most. Don't change anything in the copperleaf folder. Never commit or push.
```

**4. Check the figures before anything else.** Do the first three checks in [Check it](#check-it) now. A mistake here would be copied into all three deliverables.

**5. Make the sheet.** Paste:

```text
Using only step-04-three-deliverables/work/claude/figures.csv, make a sheet called "Copperleaf aged receivables" with two tabs:
1. "Invoices": every row, with a filter on the header row, sorted by days overdue, oldest first.
2. "Summary": the total in each age band and the disputed total, using formulas that add up the Invoices tab (not typed numbers), then one row per customer with its total and its oldest days overdue.
Tell me which cell holds the grand total. Don't save a file yet.
```

Open the sheet and click the grand total: it should show a formula, not a typed number.

**➕ 5a. Work in the sheet yourself (about 10 minutes).** A sheet is live too: you and Claude edit the same cells ([Sheets](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/sheets/)). On the free route, your table is in a doc, so skip this and go on to instruction 6.

1. **Ask Claude about some cells.** On the Summary tab, select one band total, right-click and choose **Ask Claude**. Ask which rows of the Invoices tab it adds up, and check the answer against the formula you see.
2. **Type in it yourself.** In an empty cell, type your own SUM of the open amounts on the Invoices tab. It should equal the grand total. Then delete your cell.
3. **Look at the version history.** Open **Version history** and see the versions Claude and you have made. Don't restore one: restoring an old version also removes every edit made after it.

**6. Make the memo.** Paste:

```text
Using the same figures and copperleaf/policies/credit-and-collections-policy.md, write a one-page doc to Amira called "Overdue accounts memo". Don't save a file yet. Cover: the total owed, how much is overdue, and the accounts with any invoice more than 30 days overdue. For each of those accounts, say what the policy's reminder schedule (section 5) and hold rule (section 4) call for now, citing the section. Recommend nothing the policy doesn't support, and mark anything that needs Rosa's or Amira's decision.
```

**➕ 6a. Improve the memo together (about 20 minutes).** A doc is live: you and Claude both work on it. Open the memo and improve it once in each of the book's four ways ([Docs](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/docs/)):

1. **Type in it yourself,** for a small fix, such as a heading or a word you would put differently.
2. **Select some words and click Edit with Claude** (your app may show **Ask Claude**), to change only those words, for example to make one paragraph shorter.
3. **Select some words and click Comment,** for a change you want explained. **@Claude** is already in the comment box: write what you want changed, for example `cite the policy section for this hold`, and send it with **Send to Claude** ticked. Claude makes the change and says why.
4. **Ask in the chat,** for a big change. Paste:

   ```text
   In the Overdue accounts memo, put the decisions that need Rosa or Amira in a short list at the top. Keep every figure exactly as it is in figures.csv, and tell me what you changed.
   ```

After each change, check that no figure moved. In `NOTES.md`, write one line for each way: what you asked for and what Claude did. Grading a piece of work in rounds and getting a second AI's review is the [Dr. Gilsdorf method](../step-06-second-opinion/README.md#the-dr-gilsdorf-method), which you learn in step 06.

**7. Make the slides.** Paste:

```text
Turn the Overdue accounts memo into five slides for Amira's Monday meeting, called "Monday meeting": 1) title and report date, 2) total owed and how much is overdue, 3) a bar chart of the age bands, 4) the five largest balances, 5) what needs a decision this week. Every number must come from figures.csv. Put the source file and date in a small footer on slides 2 to 5. Don't save a file yet.
```

Then change the deck once in each of the book's three ways ([Slides](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/slides/)), and check after each change that no figure moved:

1. **Type in it yourself,** for a small fix, such as a shorter slide title.
2. **Leave a comment for Claude.** Click **Comment**, click a slide or a box on it, write the change you want, and send it with **Send to Claude** ticked.
3. **Ask in the chat,** for a big change. Paste:

   ```text
   In the Monday meeting slides, show the amount on each bar of the age-band chart on slide 3, exactly as in figures.csv, with no rounding. Tell me what you changed.
   ```

Present the deck as Amira would see it: click **Present**, press **F** for full screen, and move through it with the arrow keys. Press **Escape** to end.

**➕ 7a. Check who can open them.** A new artifact is private: only you can open it until you share it. Open **Share** on the sheet, the memo and the slides, and confirm that each one is still open only to you. Don't share them: nothing goes to anyone before the checks are done and the right person has signed. And open artifacts other people share with you only if you trust them: a page can hide instructions that try to trick an AI.

**8. Save a copy of each, last.** A copy doesn't change when its artifact does, so save the copies only now that all three are final. Paste:

```text
Save a copy of each artifact in step-04-three-deliverables/work/claude/: the "Copperleaf aged receivables" sheet as aged-receivables.xlsx, the "Overdue accounts memo" doc as overdue-memo.docx and the "Monday meeting" slides as monday-slides.pptx. Don't change the artifacts. Never commit or push.
```

If saving into the folder fails, export each one yourself (for the doc, the arrow beside its name, then **Export**) and move the file into `work/claude/`. Then open each copy in its app (Excel, Numbers or Google Sheets for the sheet; Word or Pages for the memo; PowerPoint or Keynote for the slides). If one won't open, tell Claude which one and what you saw.

See for yourself that a copy is only a copy: type one word into the memo artifact, open `overdue-memo.docx` again and see that the word isn't there, then delete the word from the artifact. If you change an artifact later, save its copy again.

**9. Check them.** Do the rest of [Check it](#check-it), and write your results in `work/my-checks.md`.

**➕ 10. Optional, on a paid plan: a dashboard through a connector.** Put your checked `step-04-three-deliverables/work/claude/figures.csv` in a folder in your own Google Drive and open it as a Google Sheet. (Use `figures.csv`, not `copperleaf/invoices.csv`: the invoices file is from before last week's payments, so its total can't match your sheet.) In Claude, connect Google Drive, and Google Sheets if your app lists it separately (**Settings → Plugins**). Then ask for the age bands and the five largest balances as a Claude Data dashboard that reads from that Google Sheet. Check it the way the book's [Data](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/data/) page says: open the query behind the total owed and answer three questions (what is counted, which dates, what is left out), then check that the total is the same as your sheet's grand total. (The book's "Going further" does the same with a BigQuery practice dataset.) In `work/dashboard-note.md`, write what the query showed, when a connector beats an upload (for example, data that changes every week) and when it doesn't (a one-off job, or data that must not leave your computer).

**➕ 11. Optional: one more kind of artifact.** The book shows three more forms a piece of work can take: [Data](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/data/), [Design](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/design/) and [Whiteboard](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/whiteboard/). Try one with the same figures, for example a whiteboard that plans Monday's chase-up calls (Whiteboards need a paid plan), or a one-page printable handout of the age bands. In `NOTES.md`, write which reader it would suit better than the sheet, the doc or the slides, and why.

## Optional: repeat it in ChatGPT

> **Optional.** We recommend doing all the work in Claude, so you can skip this part. Repeating the job in ChatGPT is extra practice in a second app and earns no extra points. If you skip it, go on to [Check it](#check-it).

1. In your ChatGPT project (or, without one, a new chat with the same files attached), attach `copperleaf/invoices.csv`, `copperleaf/policies/credit-and-collections-policy.md` and your checked `step-03-first-whole-job/work/claude/payment-matches.csv` (or your `work/chatgpt/` copy, if you work only in ChatGPT).
2. Paste the prompts from instructions 3, 5, 6 and 7 in turn, changing `work/claude/` to `work/chatgpt/` and asking for each one as a file to download. (ChatGPT's own pages and slides live in **Space**, on Pro, Business and Enterprise plans; a file to download works on every plan.)
3. Download the files into `work/chatgpt/`, open each one, and run the same checks.
4. In `NOTES.md`, compare: did both apps get the same band totals? Which made the better sheet, memo and slides, and why? Where did each app save the files before you downloaded them?

> 💡 Working only in ChatGPT? Later steps read files you made here, such as `step-04-three-deliverables/work/claude/figures.csv`. Wherever a step names a file in a `work/claude/` folder, use your copy in the matching `work/chatgpt/` folder instead (and the other way round if you work only in Claude).

## Check it

- [ ] **The grand total, by hand.** In `figures.csv`, add up the open amounts yourself. It must equal the total Claude reported in instruction 3, and the grand total in the sheet.
- [ ] **One age, by hand, and the rule behind the rest.** Pick the oldest invoice and work out its days overdue yourself, from its due date to 2 November 2026 (a date calculator on the web is fine), and check its band. Then ask Claude how it worked out days overdue and the bands, and check that its rule is the one your prompt gave. One checked example plus the right rule covers every row.
- [ ] **The payments really were applied.** Pick one invoice that a matched payment paid last week, and INV-4197, which Rosa's decision cleared. Neither should appear as open.
- [ ] **The disputed invoice is on its own line,** and is not counted as overdue in the bands.
- [ ] **The sheet uses formulas.** In the sheet artifact, click a band total on the Summary tab. It shows a formula, not a typed number. (On the free route, your table in a doc has no formulas: add each band total up yourself instead.)
- [ ] **All three agree.** The total owed and the overdue total are the same in the sheet, the memo and the slides.
- [ ] **No rounded figures.** The slides show each figure exactly as the sheet does, such as 36,878.25, not "36.9k": a rounded number can hide a mistake.
- [ ] **All three are still private.** On each artifact, **Share** shows that only you can open it.
- [ ] **The copies match.** Each copy in `work/claude/` shows the same total owed as its artifact, and the memo copy has the changes you made in instruction 6a.
- [ ] **The policy claims in the memo are right.** Ask Claude to list every policy section the memo cites, each with the sentence from the policy it relies on. Open the policy at two of them and check that the sentence is there and says that. If either is wrong, check the rest the same way.

<details>
<summary>Check your answer (open it only after your own checks)</summary>

With Rosa's three decisions applied and the other five payments held, so that **2,413.22** is unallocated, your figures as of 2 November 2026 should be:

| Band | Amount |
| --- | --- |
| Not yet due | 18,028.55 |
| 1 to 30 days | 12,441.91 |
| 31 to 60 days | 3,908.97 |
| 61 to 90 days | 1,414.76 |
| Over 90 days | 0.00 |
| Disputed (INV-4199, on its own line) | 1,084.06 |
| **Total still open** | **36,878.25** |

The overdue total (1 to 90 days) is **17,765.64**. If your total is **40,048.40**, the run applied only the exact matches and left out Rosa's decisions; if it is 36,382.79, it applied Riverside's payment, which nobody has confirmed yet. The sheet, the memo and the slides must all show the same figures.

</details>

## Practice questions

> 📝 **Practice in the CCAO-F 1.1 style.** Seventeen short work scenarios, written like the exam's: each says how many answers to choose. Answer on your own, without AI, in about two minutes each, then check all seventeen against the answers at the end. They are practice written for this bootcamp, not the exam's own questions, and they aren't graded. If you miss one, read the section it names.

**1.** A sales director wants the quarter's pipeline as something she can sort and filter, plus a one-page note for the board. Which pair of deliverables fits each reader? *Choose one.*

- **A.** A sorted table in a long chat reply, which both readers can copy from
- **B.** One slide deck for both, with the detailed figures in an appendix
- **C.** A spreadsheet for the director and a short document for the board
- **D.** A document for the director and a spreadsheet the board can filter

**2.** Claude builds an aged receivables sheet and a memo from it. The memo says 12,400 is over 90 days overdue; the sheet's over-90 column totals 11,900. What should the reviewer do? *Choose one.*

- **A.** Trust the memo: it was written after the sheet was checked
- **B.** Change the sheet's column to 12,400, so the memo and the sheet agree
- **C.** Ask Claude which figure is right and fix the other one to match
- **D.** Recompute the over-90 total from the invoices; fix the wrong one

**3.** An accountant saved a Word copy of a doc artifact for the auditor, then fixed a wrong total in the artifact. What is true of the Word copy? *Choose one.*

- **A.** It updated with the artifact, since both are kept in her Claude account
- **B.** It still shows the old total, so she saves a new copy and replaces it
- **C.** It updates the next time the auditor opens it from the shared folder
- **D.** It now shows both totals, with the fix marked as a tracked change

**4.** A team wants Claude to answer questions from sales figures that live in a shared Google Drive folder and change daily. What is the better approach? *Choose one.*

- **A.** Connect the Drive folder, so Claude reads the current files each time
- **B.** Upload the files to a project once, so every chat can read them
- **C.** Download the files and upload them to each new chat every morning
- **D.** Save the key figures to memory and update them at the end of each week

**5.** A finance team wants an aged-debt report its CFO can filter and its board can skim. Which request asks for the right deliverables? *Choose one.*

- **A.** "Write a full aged-debt report that suits both the CFO and the board."
- **B.** "Make a sheet with age bands for the CFO and a one-page memo for the board."
- **C.** "Make a slide deck on aged debt, with detail slides the CFO can study closely."
- **D.** "Summarise aged debt in chat, with a table the CFO can copy into a spreadsheet."

**6.** Claude's five-slide deck repeats the memo word for word. The audience is a busy board. What should change? *Choose one.*

- **A.** Switch to a cleaner template so the slides look less like the memo
- **B.** Add more slides, so each paragraph of the memo gets its own slide and space
- **C.** Brief the slides for the board: one point each, figures matching the sheet
- **D.** Remove the figures from the slides so the board can focus on the main message

**7.** An analyst asks Claude to compute days overdue for 300 invoices. What makes the result trustworthy? *Choose one.*

- **A.** Claude computes them with code in a sheet, and she spot-checks a few
- **B.** Claude works them out in its reply and lists the dates for each invoice
- **C.** She trusts the totals row: the sheet's formulas were built by Claude
- **D.** She asks Claude to check its answers twice and review where they differ

**8.** A memo built from a sheet says the total overdue is 18,000; the sheet says 17,800. Which TWO steps are right? *Choose two.*

- **A.** Recompute the total from the source data
- **B.** Ask Claude which of the two figures is correct
- **C.** Change the memo to 17,800 to match the sheet
- **D.** Fix whichever is wrong, then check the other figures they share

**9.** A user wants Claude to read figures from a spreadsheet that updates hourly in her company's drive, without uploading it each time. What does she need? *Choose one.*

- **A.** A bigger context window, so the whole sheet fits in one chat
- **B.** A connector to that drive, so Claude reads the current file
- **C.** Memory turned on, so Claude keeps the figures between chats
- **D.** A project with the sheet uploaded once as project knowledge

**10.** A memo for the board is ready. Which question best tests whether it is fit for its reader? *Choose one.*

- **A.** Does it include every figure from the sheet, so nothing is left out?
- **B.** Does it follow the company's memo template and house style?
- **C.** Is it at least two pages, so the board sees the full analysis?
- **D.** Can a board member find the decision and key figure in a minute?

**11.** A school office wants a printable one-page notice for parents, in the school's own colors and fonts. Which approach fits best? *Choose one.*

- **A.** A whiteboard, so the office staff can group their ideas before deciding anything
- **B.** A spreadsheet with the notice text in its cells and the school colors applied
- **C.** A long chat answer that describes the layout, for a designer to build later on
- **D.** Claude Design, using the saved brand, then a check at real size of every word

**12.** A team has an approved poster in Claude Design and wants to try a very different layout. What should it do first? *Choose one.*

- **A.** Nothing: Design keeps every earlier version, so the team can restore one later
- **B.** Export a PDF copy, because Design doesn't keep old versions of a design yet
- **C.** Leave a comment on the canvas with Send to Claude unticked, as a saved marker
- **D.** Ask Claude to remember the approved layout in memory before it changes it

**13.** A team is choosing between three ways to run a new returns process and has only rough notes. Which tool fits this stage? *Choose one.*

- **A.** A slide deck for the managers, so the decision can be presented right away
- **B.** A spreadsheet that totals the cost of each option from the team's estimates
- **C.** A whiteboard, to group the ideas, order the steps and show what depends on what
- **D.** A printable one-page design that shows the chosen option to every member of staff

**14.** A team asks Claude what is missing from its whiteboard, and Claude adds six new risks. What should the team do next? *Choose one.*

- **A.** Decide for each of Claude's ideas whether to keep, change or remove it
- **B.** Keep all six of them, since Claude adds ideas to the board only when asked
- **C.** Delete the board and start the plan again from scratch in a doc
- **D.** Ask Claude to label its own ideas as reviewed, then carry on

**15.** An analyst asks Claude for a spreadsheet, but it answers only with text in the chat. Which setting should she check first? *Choose one.*

- **A.** That memory is turned on, so Claude remembers it can make files for her
- **B.** That the chat isn't incognito, since incognito chats can't produce files
- **C.** That Create and edit files is turned on in Settings, under Capabilities
- **D.** That Research is turned on, so Claude can look up how to build a sheet

**16.** An analyst's doc artifact has one wrong sentence in a long section. She wants only those words changed, and the rest left exactly as it is. Which way fits best? *Choose one.*

- **A.** Ask Claude in the chat to rewrite the section with the sentence corrected
- **B.** Select the sentence, click Ask Claude, and type the change she wants
- **C.** Export the doc to Word, fix the sentence there, and upload it again
- **D.** Ask Claude for a new version of the whole doc with the sentence put right

**17.** A manager wants the board to read a Claude doc before Friday, but not change it. What should she check before sending anyone the link? *Choose one.*

- **A.** That the doc is exported as a PDF first, since any shared link allows editing
- **B.** Nothing: a doc artifact is shared with the whole company when it is made
- **C.** That each board member has signed in to Claude once, so the doc appears
- **D.** What her Share button offers, and that board members get Viewer, not Editor

### Answers

<details>
<summary>Open the answers only after you have answered all seventeen</summary>

**1. C.** Pick the form the next reader uses: a sheet for someone who sorts and filters, a document for a board that reads a note. One form for both (A, B) or the forms swapped (D) ignores the readers. *Domain 2: Output Evaluation and Quality Control. Read:* [One job, three deliverables](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/one-job-three-deliverables/)

**2. D.** When two outputs disagree, go back to the source and recompute, then fix the one that's wrong. Trusting the later one (A), forcing a match (B) or asking the AI (C) guesses instead of checking. *Domain 2: Output Evaluation and Quality Control. Read:* [Sheets](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/sheets/)

**3. B.** A file saved from an artifact is only a copy: it doesn't change when the artifact does, so after any change you save a new copy. A and C treat the copy as live, and D describes something a copy doesn't do. *Domain 5: Configuration and Knowledge Management. Read:* [Where your work is saved](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/where-your-work-is-saved/)

**4. A.** A connector lets Claude read the live source instead of a copy. A one-time upload (B) goes stale as the figures change, daily uploads (C) are slow and drift, and memory (D) isn't for data. *Domain 3: Capability, Model, and Context Selection. Read:* [Data](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/data/)

**5. B.** Name each deliverable for its reader. One report for both (A), slides (C) or a chat table (D) fit neither a CFO who filters nor a board that skims. *Domain 1: Task Definition and Prompting. Read:* [One job, three deliverables](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/one-job-three-deliverables/)

**6. C.** Brief the output for its reader and keep the figures consistent with the source. A template (A) changes looks, more slides (B) keep the copying, and dropping the figures (D) removes what the board needs. *Domain 1: Task Definition and Prompting. Read:* [Slides](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/slides/)

**7. A.** Use code for exact figures and spot-check against the source. Working in a reply (B) is estimation, and an unchecked totals row (C) or Claude checking itself twice (D) is no evidence. *Domain 3: Capability, Model, and Context Selection. Read:* [Sheets](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/sheets/)

**8. A, D.** Recompute and fix, then compare the other facts the outputs share. Asking the AI (B) isn't a check, and matching the memo to the sheet (C) assumes the sheet is right. *Domain 2: Output Evaluation and Quality Control. Read:* [One job, three deliverables](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/one-job-three-deliverables/)

**9. B.** A connector lets Claude read the live source. A context window (A) and memory (C) don't reach the drive, and a one-time upload (D) is stale within the hour. *Domain 3: Capability, Model, and Context Selection. Read:* [Data](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/data/)

**10. D.** Fit for purpose means the reader can use it. Every figure (A) or a longer memo (C) buries the point, and a template (B) is form, not fitness. *Domain 2: Output Evaluation and Quality Control. Read:* [Docs](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/docs/)

**11. D.** Claude Design makes things people look at, such as posters and handouts, and uses a saved design system for the brand; you still check it at real size and read every word. A whiteboard (A) is for thinking before the answer is known, a sheet (B) is for figures, and a description (C) isn't the notice. *Domain 3: Capability, Model, and Context Selection. Read:* [Design](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/design/)

**12. B.** Design does not keep old versions yet, so save a PDF before a big change; to go back, you redo the changes. You can also tell Claude "Save what we have and try a completely different approach", and it saves the current design and says where. A (version history) is wrong, a comment (C) saves nothing of the layout, and memory (D) is not a copy of the design. *Domain 4: Workflow Design and Integration. Read:* [Design](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/design/)

**13. C.** A whiteboard is for thinking before the final answer is known: grouping ideas, ordering steps and drawing dependencies. When the plan is clear, turn the board into a doc or a deck. Slides (A) and a design (D) present an answer not yet reached, and a sheet (B) handles figures, not the options' shape. *Domain 3: Capability, Model, and Context Selection. Read:* [Whiteboard](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/whiteboard/)

**14. A.** On the board, Claude's ideas look just like the team's, so a person decides on each one. Keeping them all (B) trusts them unchecked, starting over (C) loses the team's work, and Claude labelling its own ideas (D) is not a review. *Domain 2: Output Evaluation and Quality Control. Read:* [Whiteboard](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/whiteboard/)

**15. C.** Making files and artifacts needs Create and edit files turned on under Settings, Capabilities (on Team and Enterprise plans, an owner turns it on). Memory (A), incognito (B) and Research (D) don't decide whether Claude can create a file. *Domain 3: Capability, Model, and Context Selection. Read:* [Build Something](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/overview/)

**16. B.** Selecting words and using Ask Claude changes only those words. Asking in the chat (A) or for a new version (D) invites changes elsewhere, and a Word round trip (C) leaves a copy that no longer matches the artifact. Typing the fix herself would also work for one sentence. *Domain 4: Workflow Design and Integration. Read:* [Docs](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/docs/)

**17. D.** An artifact starts private, and the owner chooses who sees it and at what level: a Viewer can read, an Editor can also change it. So check what Share offers on her plan and give Viewer. Links don't always allow editing (A), docs aren't shared automatically (B), and an account alone (C) doesn't set the access level. *Domain 6: Responsible Use, Data Protection, and Governance. Read:* [Docs](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/docs/#share-it-and-save-a-copy)

</details>


## Keep it

Do this last, after the checks and your notes. Every step ends this way: you, not the AI, decide what is kept.

1. In GitHub Desktop, open **Changes** and read each changed file. Only files in this step's folder should have changed.
2. Type the summary `step-04: three deliverables` and click **Commit to main**.
3. In **History**, right-click that commit, choose **Create Tag…**, type `step-04-done` and click **Create Tag**.
4. Click **Push origin**. Your work and its tag are now in your fork on GitHub.

## Submission checklist

- [ ] `work/claude/` with `figures.csv` and a copy of each artifact: `aged-receivables.xlsx` (`aged-receivables.docx` on the free route), `overdue-memo.docx` and `monday-slides.pptx`
- [ ] Optional: `work/chatgpt/` with ChatGPT's files
- [ ] `work/my-checks.md` with your hand-worked total and age and the result of every check
- [ ] **Checked:** the grand total and one age worked out by you, Claude's rule for the rest checked, and the same figures in all three deliverables
- [ ] `NOTES.md`: the name of each artifact, one line for each of the four ways you improved the memo, and one line for each of the three ways you changed the slides
- [ ] `NOTES.md`: how the apps compared (if you did the optional ChatGPT part), and where each kept its work
- [ ] `NOTES.md`: how many hours the step took you (it helps us correct the time estimates)
- [ ] Optional: `work/dashboard-note.md`
- [ ] **Check yourself:** you did the book's [Check yourself](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/check-yourself/) round on your own, without AI help, and `NOTES.md` records your score in each exam domain, with the book sections you will re-read for any domain under 70 percent ([Step 25](../step-25-know-the-exam/) brings these scores together)
- [ ] **[Reflection](../docs/take-charge-of-your-own-learning.md#after-each-step-reflect):** `NOTES.md` ends with three lines in your own words: what you learned, what was hard and how you got past it, and what you will learn next on your own
- [ ] Committed, tagged `step-04-done` and pushed

> 🎉 **Your first win.** When steps 1 to 4 have passed, about 15 to 20 hours in, Step 00 included, you have done something most people who use AI never do: you handed an AI a whole job, checked what came back against its sources instead of trusting it, and turned one set of checked figures into a sheet, a memo and slides for real readers. That skill is useful at work tomorrow, in any job. It is not a level or a certificate, just a good moment to notice how far you have come, and to tell someone. The first finish line, AI Work Practitioner, is at step 12 ([Three finish lines](../README.md#milestones-and-pacing)).

## References

- [Build Something](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/overview/) and [One job, three deliverables](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/one-job-three-deliverables/)
- [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) (Anthropic): how Claude makes sheets, documents and slides
- Copperleaf's [credit and collections policy](../copperleaf/policies/credit-and-collections-policy.md), sections 4 and 5

---

[← Step 03: Your First Whole Job](../step-03-first-whole-job/) · [Roadmap](../README.md#roadmap) · [Step 05: Behind the Screen: A Safe Desk for the Work →](../step-05-behind-the-screen/)
