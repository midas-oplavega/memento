# Memento: requirements

What Memento does and the qualities it must have, serving the goals in its
[brief](brief.md). Each requirement has an ID that never passes to another:
a removed one stays as its ID alone, marked *(removed)*. A test that proves
a requirement names its ID.

## Terms

- **Account:** where the user's money is held or owed: a bank account, a
  credit or debit card, or cash.
- **Alert:** an SMS or email a bank sends the user about money moving into
  or out of one of their accounts.
- **Balance:** what a friend owes the user, or the user owes a friend.
- **Bank:** a bank or card issuer that sends the user alerts or statements.
- **Budget:** the amount the user plans to spend in one category, or to pay
  out of one account, in one month.
- **Build:** the local-only build, which has no server, or the cloud build,
  which adds splits shared through a server.
- **Category:** what spending, income or a refund was for, such as
  groceries or rent: one of Memento's predefined categories, or one the user
  adds.
- **Daily summary:** a notification, once a day, for a user who has
  switched prompts off, listing the spending, income and refunds recorded
  since the one before, or since prompts were switched off, and still
  without a category.
- **Diagnostic report:** a file Memento makes for the user to send its
  developer when something goes wrong.
- **Friend:** a person the user splits with, known to Memento by a name only
  the user sees.
- **Income:** money the user receives to keep, such as a salary; not a
  refund, a transfer or a settlement.
- **Kind:** what a payment counts as: spending, income, a transfer, a refund
  or a settlement.
- **Mailbox sign-in:** what lets Memento read the user's mailbox, such as an
  app password.
- **Marked later:** said of a payment Memento has asked about that has no
  answer yet: after its prompt, no note, category or split; after a daily
  summary, no category.
- **Note:** free text the user adds to a payment.
- **Payment:** one movement of money that Memento records: into or out of
  one of the user's accounts, between two of them, or paid by a friend for
  something the user shares.
- **Prompt:** a notification, or a small window over the screen if the user
  chooses, asking the user about a payment as soon as it is recorded.
- **Refund:** money returned for earlier spending, a reversal included.
- **Settlement:** a payment between the user and a friend, of any amount,
  that changes their balance.
- **Share:** the part of a split payment that one person bears.
- **Source:** what reported a payment: an alert or a statement line.
- **Spending:** money paid for something of the user's own, whoever paid it:
  a whole payment, or the user's share of a split one.
- **Split:** a payment divided into shares between the user and one or more
  friends.
- **Statement:** a bank's file listing an account's payments over a period.
- **Supported bank:** a bank whose alerts or statements Memento reads.
- **Transfer:** a payment between two of the user's own accounts, such as a
  credit card bill paid from a bank account. Its debit and its credit are
  one transfer.

## Business requirements

### Nothing to type

- **F1. A user can have payments recorded from a supported bank's SMS
  alerts as each SMS arrives.** *(not built)*
- **F2. A user can connect their mailbox, and have payments recorded from
  the email alerts of supported banks that reach it; and can disconnect
  it.** *(not built)*
- **F3. A user can import a supported bank's statement, and have recorded
  the payments in it that no alert reported.** *(not built)*
- **F4. A user can have their stored sources recorded again, once an update
  reads them better.** *(not built)*

### Asked while they remember

- **F5. A user can answer a prompt about each payment recorded from an
  alert, adding a note, a category or a split.** *(not built)*
- **F6. A user can give a category to each payment in the daily summary,
  from the summary.** *(not built)*
- **F7. A user can choose whether prompts come as notifications or as small
  windows over the screen, or switch them off and have a daily summary
  instead.** *(not built)*
- **F28. A user can see the payments marked later, and answer each
  there.** *(not built)*

### Each payment once

- **F8. A user can see the sources of each payment.** *(not built)*
- **F9. A user can separate a payment that Memento recorded from the sources
  of different payments, and join payments that are one.** *(not built)*

### A true picture

- **F10. A user can see all their payments, across their accounts, in one
  list, and narrow it by account, category, kind, friend and date.**
  *(not built)*
- **F11. A user can see a month's income and spending, by category and by
  account.** *(not built)*
- **F12. A user can see the accounts their alerts and statements name, name
  each, and add one that no source names, such as cash.** *(not built)*
- **F13. A user can give a payment a category and a note.** *(not built)*
- **F14. A user can correct a payment's kind, amount, account or date, and
  delete a payment.** *(not built)*
- **F15. A user can add a payment that no source reported, such as one in
  cash or one a friend paid.** *(not built)*
- **F16. A user can undo their recent actions, such as importing the wrong
  statement or adding a payment by mistake.** *(not built)*

### A plan to spend against

- **F17. A user can add, rename and remove categories of their own.**
  *(not built)*
- **F18. A user can set a budget for each category of spending and for each
  account, for the current month or a month to come.** *(not built)*
- **F19. A user can see each budget against what the month has used of it
  so far: the spending in its category, or what was paid out of its
  account.** *(not built)*
- **F20. A user can be warned as a budget is nearly used, and when it is
  passed.** *(not built)*

### Splitting built in

- **F21. A user can add, rename and remove friends.** *(not built)*
- **F22. A user can split a payment, theirs or one a friend paid, between
  themselves and friends, in shares they set.** *(not built)*
- **F23. A user can see their balance with each friend, and the splits and
  settlements behind it.** *(not built)*
- **F24. A user can record a settlement of any amount with a friend, from a
  payment Memento proposes as one or by adding it.** *(not built)*

### Private

- **F25. A user can delete all of Memento's data from the phone.**
  *(not built)*
- **F26. A user can export all their data to a file, and import it into
  Memento on another phone.** *(not built)*
- **F29. A user can see where their data is kept, and when it leaves the
  phone.** *(not built)*
- **F30. A user can make a diagnostic report, see what it holds, and send
  it through an app they choose.** *(not built)*

### Later, splits shared with friends

- **F27. A user of the cloud build can share a split with friends who also
  use Memento, who see it and settle up with each other.** *(not built)*

## Business rules

- **B1. A payment is recorded once, however many sources report it.**
- **B2. A payment's amount, direction, accounts and date are each one its
  sources give, until the user corrects them.**
- **B3. A failed or declined payment is not recorded.**
- **B4. Transfers and settlements count as neither spending nor income. A
  refund is not income: it reduces the spending in its category, in the
  month it arrives.**
- **B5. A split payment is the user's spending only by the user's own
  share.** The other shares are owed to the user, or, when a friend paid,
  the user's share is owed to that friend.
- **B6. A split's shares add up exactly to its amount.**
- **B7. A balance is exactly what the splits and settlements between the
  user and that friend add up to.**
- **B8. Memento only proposes a payment as a settlement: the user makes it
  one.**
- **B9. Amounts are exact to the smallest unit of their currency, such as
  the paisa, and amounts in different currencies are never added
  together.**
- **B10. Of the user's messages, Memento stores alerts only.** It keeps no
  other SMS or email, a bank's one-time passwords and offers included.
- **B11. Each source is kept with its raw text for as long as the payment
  recorded from it.**
- **B12. An email that claims to come from a bank but was not sent by it is
  never recorded as an alert.**
- **B13. Memento keeps everything it stores until the user deletes it or
  uninstalls Memento,** apart from its record of recent actions, kept while
  they can be undone (F16), and its log, kept for 7 days (Q10). A deleted
  payment and its sources are gone once the deletion can no longer be
  undone. Deleting all data (F25) can't be undone, and disconnecting a
  mailbox deletes its sign-in.
- **B14. Memento's data is left out of Android's backup to Google Drive.**
  It leaves the phone only in a transfer to a new phone set up from this
  one, or in a file the user exports (F26), and neither holds the mailbox
  sign-in. A diagnostic report holds none of it (Q10). Checked by a person
  on a release build, with the cloud backup and device-to-device tests of
  Android's
  [Test backup and restore](https://developer.android.com/identity/data/testingbackup)
  guide: after the backup is restored, Memento holds none of its data;
  after the transfer, it holds its data but no mailbox sign-in.
- **B15. Before Memento asks for the SMS permission or a mailbox sign-in,
  it tells the user what it will read, what it keeps, and where it keeps
  it.**
- **B16. Memento links its privacy policy.**
- **B17. An account's budget counts all money paid out of that account in
  the month, friends' shares included, less refunds paid back into it.**
  Transfers between the user's own accounts don't count.
- **B18. Memento asks about a payment once:** by its prompt, or, with
  prompts switched off, in one daily summary. A payment marked later gets
  no reminder.

## Internal requirements

- **Q1. Speed: a prompt comes within seconds.** Given prompts switched on as
  notifications, Memento closed and the phone locked, when SMS alerts from
  a supported bank arrive, then at least 19 in 20 of their prompts show
  within 10 seconds of the SMS. Measured over a month on the owner's phone,
  where real alerts arrive.
- **Q2. Freshness: an email alert is recorded within the hour.** Given a
  connected mailbox and a network connection, when email alerts reach the
  mailbox, then at least 19 in 20 of their payments are recorded within an
  hour. Measured over a month on the owner's phone.
- **Q3. Reliability: no SMS alert is missed.** Given an SMS alert from a
  supported bank in the phone's inbox, one that arrived while the phone was
  off or Memento was stopped included, when Memento next runs, then the
  alert is stored. Measured by an automated test on an emulator, and over a
  month of the owner's use by comparing the inbox with what Memento stored.
- **Q4. Speed: years of data stay quick.** Given 25,000 payments, when the
  user opens a month's payments or budgets, then they show within one
  second. Measured by an automated test on the owner's phone.
- **Q5. Privacy: the local-only build talks only to the user's mail
  server.** Given a day of use with a mailbox connected, when the build's
  network traffic is recorded, then the only server Memento connects to is
  that mailbox's. Looking up that server's address, pages Memento opens in
  the user's browser, such as its privacy policy, and files the user sends
  through another app, such as a diagnostic report, are not Memento's
  connections. Measured by qualification's "Where data goes" suite.
- **Q6. Security: only Memento can read a mailbox sign-in.** Given a
  connected mailbox, when Memento's files and the system log are read, then
  neither holds the sign-in in a form that can be read. Measured by an
  automated test and at qualification.
- **Q7. Privacy: nothing personal in the system log.** Given a day of use,
  when the phone's system log is read, then it holds no alert text, amount,
  account number, name or note from Memento. Measured at qualification.
- **Q8. Durability: an update loses nothing.** Given data stored by any
  earlier release, when Memento is updated, then every source, account,
  category, friend, payment, note, split, settlement and budget is still
  there, unchanged unless the user changes it or has its sources recorded
  again (F4). Measured by an automated test from each released version's
  stored data.
- **Q9. Battery: Memento costs little power.** Given a day of use with a
  mailbox connected, when Android's battery usage is read at its end, then
  Memento has used under 2% of the battery. Measured over a week on the
  owner's phone.
- **Q10. Supportability: the user can share Memento's recent log, and
  nothing personal.** Given 7 days of use, when the user asks for a
  diagnostic report, then it holds Memento's version, Android's version and
  Memento's log of those 7 days: what it was doing, and each error and
  where it arose. It holds no alert text, amount, account number, name or
  note; the user sees what it holds; and it leaves the phone only if the
  user sends it through an app they choose. Measured by an automated test
  of the report, and at qualification.

### Not measured

- How many payments are recorded without typing, how soon they are given
  a category and split, and whether next month's budgets are set in time:
  these are the brief's [success criteria](brief.md#success-criteria),
  which the owner checks after a month of use.

## Left out

- **A backup to Google Drive or any server.** The brief keeps everything on
  the phone: a user who wants a copy exports it (F26).
- **Tags.** Categories serve budgets and the picture of where money went; no
  goal needs a second way to group payments.
- **Reports beyond a month's totals,** such as charts, trends and
  forecasts: no goal needs them.
- **Bills, loans and reminders:** no goal needs them.
- **Converting between currencies.** A payment in another currency stays in
  that currency (B9).
