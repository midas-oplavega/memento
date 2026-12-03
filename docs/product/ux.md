# Memento: UX design

How users meet Memento: where they can be, what they can do there, and
where each action leads. It serves the capabilities in its
[requirements](requirements.md).

## Who and where

The users are the brief's: someone in India with an Android phone, several
bank accounts, cards and UPI, who pays for friends and is paid back. They
meet Memento in three situations:
- **just after paying,** on the move, with one hand and a few seconds: a
  prompt asks what the payment was for;
- **when they choose,** for a minute: the payments whose prompts they
  skipped, waiting quietly in Later; with prompts off, a daily summary
  asks instead;
- **around the turn of the month,** for a few minutes: where the money
  went, and the plan for the next month.

The platform is an Android phone. Memento follows Material Design 3, and
its light and dark themes follow the phone's setting.

## The map

A bar at the bottom holds Month, Payments, Friends and More. Memento opens
on Month. A notification opens the place it names. Names and amounts in
quotes are made-up examples.

```
Setup, at first launch, in three steps       F1 (not built), F5 (not built), F26 (not built); B15, B16
  1. SMS: what Memento reads, what it keeps and where, the privacy policy
  - "Allow"                                  → Android's SMS permission, then step 2
  - "Not now"                                → step 2
  - "Moving from another phone?"             → Import from a file
  2. Notifications: prompts need them
  - "Allow"                                  → Android's notification permission, then step 3
  - "Not now"                                → step 3
  3. Looking back: "Here's what I found in the last 30 days:
     63 payments, ₹41,200 spent." Payments found this way get no prompt
     and are not marked later: they wait in Payments, counted with no
     category
  - "Show me"                                → Month
  - "Add email alerts"                       → Mailbox
  states: step 3, with nothing found or no SMS permission, says so in a
    sentence and offers "Add email alerts" and "Import a statement"

Month, the home                              F11 (not built), F19 (not built), F28 (not built)
  - the headline: the month's spending, and what is left of its category
    budgets together: "₹18,200 spent in December, ₹6,800 left in your plan"
  - "3 for later", only while any payment is marked later
                                             → Later
  - the shelf: a gullak for each budget, its name and amounts under it
  - a gullak                                 → Payments, narrowed to its
                                               category or account and month
  - "Set budgets"                            → Budgets
  - "Where did it go?"                       → Month, answered in a sentence:
                                               "Mostly food (₹6,200) and
                                               that flight (₹9,800)"
  - income and spending by category and by account
  - a category or an account                 → Payments, narrowed
  - "Earlier months"                         → Mementos
  states: with no budget, the headline gives the spending alone, and the
    shelf is one line with "Set budgets"; the first open of a month shows
    the month just ended as its memento, then the gullaks full again

Later                                        F6 (not built), F28 (not built)
  - the payments marked later, newest first; a payment leaves the list
    once it is answered, as the requirements' term Marked later says
  - asked by its prompt: the words and buttons of a prompt
  - listed in a daily summary: the categories in a row, with "Note" and
    "Split"; only a category answers it
  - "Category"                               → Category list
  - a category, on a row from a summary      → Later, the payment gone
  - "Note"                                   → Later, with a field for the
                                               note
  - "Split"                                  → Split
  - a payment                                → Payment
  states: empty, it says nothing is waiting; answering the last payment
    stamps the list "all done"

Mementos                                     F11 (not built), F19 (not built), F23 (not built)
  - a card for each month ended, newest first, its story in plain
    sentences: "December: ₹38,400 spent, most of it on food (₹12,600).
    You split 9 bills and settled all but Asha's."
  - a card                                   → Month, for that month
  states: empty until the first month ends, saying when that will be

Budgets                                      F18 (not built)
  - an amount for each category and each account, for this month or
    one to come
  - "Save"                                   → Month

Payments                                     F10 (not built), F15 (not built)
  - every payment, newest first, grouped by day
  - filters: account, category, kind, friend, date
  - "12 with no category"                    → Payments, narrowed to them
  - "Add a payment"                          → Payment, new
  - a payment                                → Payment

Payment                                      F8 (not built), F9 (not built), F13 (not built), F14 (not built), F24 (not built)
  - amount, kind, account, date, who, category, note
  - category, note                           → Payment, changed in place
  - "Edit"                                   → Payment, with kind, amount,
                                               account and date editable
  - "Split"                                  → Split
  - "Make it a settlement", when proposed    → Payment
  - "Sources"                                → Payment, with its alerts and
                                               statement lines
  - "Not this payment", on a source          → Payment, the source separated
  - "Join with another payment"              → Payments, to pick it
  - "Delete"                                 → where the user came from,
                                               with "Done. Oops?"

Split                                        F22 (not built), F27 (not built)
  - who paid; the friends in it; each share
  - "Save"                                   → Payment
  - "Share with friends who use Memento", in the cloud build only
                                             → Split, shared
  states: shares that don't add up to the amount say by how much, and
    "Save" waits (B6)

Friends                                      F21 (not built), F23 (not built)
  - the board: a sticky note for each friend with a balance:
    "Asha owes you ₹1,200", "You owe Ravi ₹300"
  - under it, the friends with no balance
  - a note or a friend                       → Friend
  - "Add a friend"                           → Friends, the name typed in place

Friend                                       F21 (not built), F23 (not built), F24 (not built)
  - the balance in a sentence, and the splits and settlements behind it
  - "Record a settlement"                    → Payment, a new settlement
                                               of any amount; settling all
                                               peels the note off the board
  - "Rename"                                 → Friend
  - "Remove"                                 → Friends

More, a list; each item opens a screen of its own
  - "Accounts": name each, add one such as cash  F12 (not built)
  - "Categories": add, rename, remove            F17 (not built)
  - "Prompts": as notifications, as sticky       F7 (not built)
    notes, or off, with a daily summary instead
  - "Mailbox": its disclosure, connect, when it  F2 (not built)
    last checked, disconnect
  - "Import a statement"                         F3 (not built)
  - "Read alerts and statements again"          F4 (not built)
  - "Recent actions", each with "Oops?"          F16 (not built)
  - "Where your data is"                         F29 (not built)
  - "Export", "Import from a file"               F26 (not built)
  - "Delete all data", after its dialog          F25 (not built)
  - "Diagnostic report": what it holds, then     F30 (not built); Q10
    "Send", to Android's share sheet
  - "Privacy policy", in the browser             B16

Where your data is                           F29 (not built); B14, B16, Q5, Q10
  - "Right here on this phone." Then what leaves it, only when the user
    does it: a file they export, a new phone set up from this one, a
    diagnostic report they send; and, in the local-only build, the one
    server Memento talks to: their mailbox's, once connected
  - "Privacy policy"                         → the policy, in the browser

Prompt, a notification                       F5 (not built), F7 (not built)
  - "₹450 at Chai Point. What was that?", and the account
  - "Category"                               → Category list
  - "Note"                                   → Prompt, with a field for the
                                               note; sending it saves the
                                               note, and the prompt goes
  - "Split"                                  → Split
  - the prompt                               → Payment
  - swiped away, meaning "later"             → where the user was; the
                                               payment stays marked later,
                                               with no reminder (B18)
  states: a transfer offers "Note" only; once its payment is answered
    anywhere, the prompt goes

Sticky note, a prompt over the screen        F5 (not built), F7 (not built)
  - slides onto the screen with the prompt's words and buttons; "Note"
    is typed on the sticky note
  - swiped away, meaning "later"             → where the user was; the
                                               payment stays marked later,
                                               with no reminder (B18)

Category list, over the screen               F5 (not built), F13 (not built), F28 (not built)
  - the categories
  - a category                               → where the user was, the
                                               prompt gone, or the payment
                                               off Later

Daily summary, a notification, only with prompts off   F6 (not built), F7 (not built)
  - the payments recorded since the last summary, or since prompts were
    switched off, and still without a category: the first few, and how
    many more
  - the notification                         → Later
  states: not sent on a day with none

Budget warning, a notification               F20 (not built)
  - "Food: ₹600 left of ₹8,000 for December", or "Food is ₹1,200 over
    its ₹8,000 budget for December"
  - the notification                         → Month
```

## Conventions

### Character

**Plain in what it does, playful in how it says it.** What the user does
works as in any Android app, so there is nothing to learn. The character is
in Memento's voice, its look and a few signature moments. Every place keeps
these guardrails:
- **Amounts, dates and errors are never jokes.** They are stated plainly
  and exactly, however the words around them play.
- **Memento never shames spending.** A budget passed is a fact with its
  amount ("₹1,200 over"), never a judgement. There are no streaks, and
  missing a day costs nothing.
- **Navigation, back and notifications behave like any Android app.**
- **Every animation stops when Android's Remove animations setting is
  on,** and the moment's end shows at once.
- **Screen readers get plain words:** what a playful line means, such as
  "Undo" for "Oops?", and what a drawing shows, such as "Food budget,
  ₹2,300 left of ₹8,000" for a gullak.

**The voice:** Memento speaks as "I", in short, warm sentences ("Here's
what I found"). Buttons name their action plainly; "Oops?" for undo is the
one exception.

**The signature moments:**
- **The gullaks.** A gullak is the round clay money pot of Indian homes.
  Each budget is one: full when its month starts, losing coins as money is
  spent from its category or paid out of its account (B17), empty when the
  budget is used, and cracked once it is passed. The drawing works without
  the word, and its name and amounts are always written under it.
- **The memento of each month:** when a month ends, it becomes a card
  telling its story in plain sentences, kept on a shelf, so a year is
  twelve keepsakes.
- **Clearing Later:** answering the last payment marked later stamps the
  list "all done".
- **Sticky notes:** the prompt over the screen, and the friends' balances
  on a board, a note peeled off when its balance is settled.
- **"Done. Oops?"** for undo.

### States

| State | How a place shows it |
|---|---|
| First use and empty | One sentence on what will fill the place, and the action that fills it. No tour. |
| Loading | None for the data, which is on the phone (Q4). Long work, such as importing a statement, reading alerts and statements again or exporting, shows its progress, goes on if the user leaves, and says by notification when it is done. |
| Error | Next to the field or the action it concerns. A lasting problem in the background, such as the SMS permission withdrawn or a mailbox sign-in refused, is a banner on Month until it is fixed, and also a notification only when it stops payments being recorded. |
| Offline | Everything works but fetching mail and, in the cloud build, sharing splits. Mailbox says when it last checked; no other place mentions it. |
| Not allowed | A missing permission (SMS, notifications, or showing over other apps for the sticky note) is named in the place that needs it, with "Allow". "Allow" leads to Android's dialog for SMS, through its disclosure (B15), and for notifications; to Android's settings screen for showing over other apps, which has no dialog; and to Android's settings for any permission once Android stops asking. |
| Too much to show at once | Lists load as the user scrolls, grouped by day. A notification shows its first few payments and how many more. The shelf scrolls sideways. |

### Words

- **Language:** English, with Indian digit grouping and the rupee sign
  (₹1,25,000.50). Money out has a minus sign, money in a plus, and a
  transfer neither, with its two accounts. Colour is never the only sign.
  An amount in another currency shows with its own sign and is never
  added to rupees (B9): the headline, the gullaks and the mementos count
  rupees only.
- **Terms:** those of the [requirements](requirements.md#terms), as users
  see them. "Gullak" is a word of the voice, never the only name for
  anything.
- **Errors** say what happened, then what the user can do, in their words:
  "Your mailbox refused the app password. Make a new one and paste it
  here."
- **Confirmations:** an action that can be undone is done at once, and the
  undo bar reads "Done. Oops?", where "Oops?" undoes it (F16); older
  actions are in Recent actions. Only an action that can't be undone asks
  first, in a dialog whose buttons name the action: deleting all data
  (F25), and disconnecting a mailbox, which deletes its sign-in (B13).
- **Settings:** a setting whose effect isn't plain from its name has one
  line under it saying what it does.
- **Disclosures** (B15) come before Android's dialog for the SMS
  permission, and before a mailbox sign-in is asked for. Each is a screen
  of its own in the normal path, in the voice and complete: what Memento
  reads, what for, what it keeps and where, and what Memento sends off
  the phone: nothing, for SMS; for a mailbox, only its sign-in, to the
  mailbox's own server (Q5). Each links the privacy policy (B16). "I'll read your
  bank SMS to record your payments. I keep only the bank alerts, on this
  phone, and send them nowhere." Only "Allow" goes on; "Not now" and Back
  ask nothing. They are written for Google Play's
  [prominent disclosure rule](../research/store-and-platform-rules.md#2-google-play-data-safety-section-and-privacy-policy).
- **What Memento claims about its connections,** on Where your data is and
  in the disclosures, is only what Q5, B14 and Q10 state, which their
  checks measure.

### Kinds of place

- **Screens,** for the places of the bottom bar and those they lead to.
  Back goes where Android's back goes.
- **Notifications:** the prompt, the daily summary, a budget warning, long
  work done, and a problem that stops payments being recorded. Memento
  asks about a payment once (B18): a prompt with no answer is never
  repeated, and nothing reminds the user of Later. Each kind has its own
  notification channel, which the user can turn off in
  Android's settings. Those that show amounts are private on the lock
  screen, with a version that says only "Payment recorded", so the phone's
  settings decide whether amounts show there.
- **Windows over the screen:** the category list, opened from a prompt
  or from Later, and the sticky note when the user chooses it (F7).
- **The undo bar,** Android's message at the bottom of a screen, after any
  change that can be undone.
- **Dialogs,** only before an action that can't be undone.
- **A banner** on Month, only for a lasting problem.
- **No tour and no tips:** help is in context, as Help and documentation
  says.

### Accessibility

To Android's accessibility guidelines:
- a TalkBack label for every control and drawing, in plain words, and no
  animation while Remove animations is on, as Character says;
- text contrast of at least 4.5:1, or 3:1 for text of 18sp and over, or
  14sp bold and over;
- text up to Android's 200% font size without being cut off, and amounts
  never cut;
- touch targets of at least 48dp by 48dp.

## Help and documentation

- **Help inside Memento,** in context: the sentence on an empty place, the
  disclosures, and a line under a setting, as the conventions say.
- **The privacy policy:** `docs/guide/privacy.md`, linked from the
  disclosures, Where your data is and More (B16).
- **How-to guide pages** in `docs/guide/`, with an index the README links,
  for tasks done partly outside Memento, such as making an app password or
  saving a statement, each linked from the place that needs it.

Each page is written by the change that first needs it.

## Flows

Each capability's flows are written here by the change that builds it.
