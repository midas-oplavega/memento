# Memento: architecture

How Memento is built, and why: the characteristics that shape it, its parts
and how they talk, the rules its structure holds, and where its data goes.
It serves the [requirements](requirements.md) and the [UX design](ux.md).
Each decision is an ADR in [`docs/adr/`](../adr/).

No code exists yet: every part, link and check below is marked
*(not built)*, and the change that builds one takes its mark off.

## Characteristics

| Characteristic | Source |
|---|---|
| Responsiveness: a prompt within seconds of an SMS alert, with Memento closed | Q1 |
| Freshness: an email alert recorded within the hour | Q2 |
| Reliability: no SMS alert missed | Q3 |
| Performance: years of data stay quick | Q4 |
| Privacy: the local-only build talks only to the user's mail server | Q5 |
| Security: only Memento can read a mailbox sign-in | Q6 |
| Privacy: nothing personal in the system log | Q7 |
| Durability: an update loses nothing | Q8 |
| Battery: Memento costs little power | Q9 |
| Supportability: the user can share a recent log with nothing personal | Q10 |
| Integrity: amounts are exact, and every total and balance adds up | Implicit: the user plans their money on these numbers, and a total that doesn't add up can't be trusted again. B6, B7 and B9 state it for shares, balances and currencies. |
| Changeability of bank parsers | Implicit: banks change their alerts' wording without notice, and each new bank is new parsing, so parsers change often, and each alone. |
| Portability to the iPhone | Implicit: the brief's iPhone version comes after Android and reuses the core ([ADR 1](../adr/0001-flutter-with-a-pure-dart-core.md)). |

**The smallest set:** responsiveness (Q1, with Q3), privacy (Q5 to Q7) and
integrity (with Q8). The trade-offs between them and the rest:
- **Responsiveness against battery (Q9).** Android pushes an SMS, so a
  prompt costs one short background run. Email is pulled, so its freshness
  is bought with a fetch about every half hour, not a connection held open
  ([ADR 5](../adr/0005-email-alerts-over-imap-with-a-password.md)).
- **Privacy against supportability and reach.** Nothing is sent to the
  developer, so a fault on a user's phone is seen only in a diagnostic
  report the user chooses to send (Q10). No sign-in goes through Google or
  Microsoft, so Outlook.com is not read (ADR 5).
- **Integrity against speed.** Every payment is a set of ledger entries
  ([ADR 3](../adr/0003-a-double-entry-ledger-in-the-core.md)), more rows to
  read than one record a payment. Q4 is met with indexes by date and
  account.
- **Responsiveness against building effort.** All of Memento's Android code
  is its own ([ADR 4](../adr/0004-one-android-host-in-kotlin.md)): more to
  write than plugins, for one background path whose timing the
  architecture controls.

The others are met within this structure, each shaping one decision: Q2
and Q9 that email is fetched on a timer (ADR 5); the changeability of
parsers that they are code in the core
([ADR 7](../adr/0007-bank-parsers-are-dart-code-in-the-core.md)); and
portability the pure Dart core with its Android host (ADRs 1 and 4).

## How to read the diagrams

Memento uses three levels of the C4 model: context, containers, and the
components of its Dart code and of its Kotlin code. It adds none.

Districts, which `AGENTS.md` lists, are not a level. A district is a view
of the product, not a boundary: each component is in one, as the component
tables say, and districts share code through `base`.

- A rounded box is a person. A box is a part of Memento. A box marked
  [external system] is outside Memento. A cylinder is stored data. A box
  drawn around others is the app or package they run in.
- An arrow points from the part that acts to the part it uses or sends to.
  Its number has a row in the table under the diagram.
- An arrow from the core to an adapter goes through an interface the core
  defines and the adapter implements
  ([ADR 1](../adr/0001-flutter-with-a-pure-dart-core.md)).
- A dashed box or arrow belongs to the cloud build only.
- A sequence diagram numbers its messages; its table explains the steps
  that need words.

## Context

```mermaid
flowchart TB
    user(["Memento's user<br/>[person]"])
    bank["A bank<br/>[external system]"]
    memento["Memento<br/>[software system: an Android app]<br/>(not built)"]
    android["Android<br/>[external system: the phone's system]"]
    mail["The user's mail server<br/>[external system]"]
    server["Memento's server, cloud build only<br/>[software system]<br/>(not built)"]
    friend(["A friend who uses Memento<br/>[person]"])
    play["Google Play<br/>[external system]"]
    developer(["Memento's developer<br/>[person]"])
    bank -->|"1"| android
    bank -->|"2"| mail
    user -->|"3"| memento
    memento -->|"4"| android
    memento -->|"5"| mail
    memento -.->|"6"| server
    friend -.->|"7"| server
    play -->|"8"| android
    user -->|"9"| developer
    classDef cloud stroke-dasharray: 5 5
    class server,friend cloud
```

| # | From | To | What is used |
|---|---|---|---|
| 1 | A bank | Android | SMS alerts, into the phone's SMS inbox. |
| 2 | A bank | The user's mail server | Email alerts, into the user's mailbox. |
| 3 | Memento's user | Memento | Its screens and prompts: payments, answers, budgets, splits, statements to import, and moving their data. *(not built)* |
| 4 | Memento | Android | Receiving and reading SMS alerts; notifications; work on a timer; the keystore; backup and transfer by Memento's rules; the share sheet and the file picker. *(not built)* |
| 5 | Memento | The user's mail server | Email alerts, read over IMAP with TLS, signed in with the user's password (ADR 5). The only server the local-only build talks to (Q5). *(not built)* |
| 6 | Memento | Memento's server | A split shared with friends, and its settlements (F27). Cloud build only. *(not built)* |
| 7 | A friend who uses Memento | Memento's server | The splits they are in, and settling up (F27). Cloud build only. *(not built)* |
| 8 | Google Play | Android | Installing Memento, and each update. |
| 9 | Memento's user | Memento's developer | A diagnostic report, sent through an app the user chooses, when they choose (F30); not one of Memento's own connections (Q5). *(not built)* |

The cloud build's server is drawn here alone: the change that builds F27
adds its containers, and the sharing adapter that talks to it.

## Containers

Memento is one Android app, whose parts run separately.

```mermaid
flowchart TB
    user(["Memento's user<br/>[person]"])
    android["Android<br/>[external system]"]
    mail["The user's mail server<br/>[external system]"]
    subgraph app["Memento, one Android app"]
        host["Android host<br/>[Kotlin]<br/>(not built)"]
        ui["App engine<br/>[Flutter, Dart]<br/>(not built)"]
        bg["Background engine<br/>[Dart, headless]<br/>(not built)"]
        db[("Database<br/>[SQLite, through drift]<br/>(not built)")]
        signin[("Sign-in store<br/>[a file encrypted with a keystore key]<br/>(not built)")]
    end
    user -->|"1"| ui
    user -->|"2"| host
    android -->|"3"| host
    host -->|"4"| bg
    host -->|"5"| ui
    ui -->|"6"| host
    bg -->|"7"| host
    ui -->|"8"| db
    bg -->|"9"| db
    bg -->|"10"| mail
    host -->|"11"| signin
    host -->|"12"| android
```

| # | From | To | What is used |
|---|---|---|---|
| 1 | Memento's user | App engine | Memento's screens. *(not built)* |
| 2 | Memento's user | Android host | A prompt's buttons and typed note, the sticky note and the category list over the screen. *(not built)* |
| 3 | Android | Android host | An SMS received; a timer due: fetching mail, the daily summary, catching up on the SMS inbox; a notification's button. *(not built)* |
| 4 | Android host | Background engine | Starts it, or reuses it while it runs, and hands it each event through one entry point, an SMS ahead of any other (ADR 4). *(not built)* |
| 5 | Android host | App engine | Word that the background engine wrote, so its screens refresh ([ADR 2](../adr/0002-sqlite-on-the-device-through-drift.md)); the result of the first fetch after a mailbox is connected; a notification tapped, to open its place. *(not built)* |
| 6 | App engine | Android host | Permissions; the share sheet and the file picker; saving a mailbox sign-in, and its first fetch; setting timers; notifications, such as removing a prompt answered in Later, or a budget warning after a payment added in the app; long work handed to the background engine; the database's path. *(not built)* |
| 7 | Background engine | Android host | Notifications, reading the SMS inbox, reading the mailbox sign-in, the database's path. *(not built)* |
| 8 | App engine | Database | Reads, and writes the user's changes. *(not built)* |
| 9 | Background engine | Database | Writes what capture records, prompts' answers, and long work. *(not built)* |
| 10 | Background engine | The user's mail server | IMAP over TLS (ADR 5). *(not built)* |
| 11 | Android host | Sign-in store | Saves, reads and deletes the mailbox sign-in, encrypted with a key that never leaves the keystore (Q6). *(not built)* |
| 12 | Android host | Android | The SMS broadcast and inbox, notifications, the job scheduler, the keystore, windows over other apps, the share sheet and the file picker. *(not built)* |

- **Capture runs only in the background engine,** whether the app is open
  or not, so an alert has one path. Events reach it in order of urgency:
  an SMS first, then a prompt's answer, then a timer's work.
- **Long work runs apart from capture:** importing a statement, reading
  sources again (F4), and exporting or importing a file (F26) run in the
  background engine, in a Dart isolate of their own with their own
  database connection. Reading sources again writes in short
  transactions, so an SMS's run waits for one of them at most. Importing a
  statement or a file writes in one transaction once every record is
  checked, and an SMS that arrives during that write waits for it
  (Technical risks).
- **What keeps each run alive.** Once a receiver returns, Android may stop
  a process that hosts nothing else, and a receiver that holds its
  broadcast open with `goAsync()` is expected to finish "under 10
  seconds"
  ([Android's broadcasts page](https://developer.android.com/develop/background-work/background-tasks/broadcasts),
  read on 2026-12-06). So:
  - **an SMS:** the receiver holds the broadcast open while it hands the
    SMS over, a window as long as Q1's, and schedules an expedited job,
    which Android runs "as soon as possible", to keep the run alive past
    it;
  - **long work:** a foreground service, with its progress notification,
    started while the user is in the app, as the UX design's States ask;
  - **timers:** periodic jobs persisted across restarts, which needs
    Android's `RECEIVE_BOOT_COMPLETED` permission
    ([`JobInfo.Builder`](https://developer.android.com/reference/android/app/job/JobInfo.Builder),
    read on 2026-12-06).
- **The two engines run the same Dart code,** the core and its adapters;
  only the app engine draws screens. Each has its own connection to the
  database file, in SQLite's WAL mode with a busy timeout, so a write
  waits for the other engine's to finish rather than failing.
- **The database is opened by drift with the `sqlite3` package,** drift's
  own dependency (MIT on pub.dev, read on 2026-12-06), which bundles
  SQLite, at a path the host gives through the channel. drift's Flutter
  package is not used: it brings in a plugin, `path_provider`, to find
  that path.
- **The app's identity,** its application ID and the key it is
  signed with, lets an update install over an earlier release and keep its
  data. `AGENTS.md` names it in the public interface.

## Components

### The Dart code

Each engine runs this code; only the app engine runs the screens.

```mermaid
flowchart TB
    host["Android host<br/>[Kotlin]"]
    db[("Database<br/>[SQLite]")]
    mail["The user's mail server<br/>[external system]"]
    subgraph dart["Dart code"]
        screens["Screens<br/>[Flutter]<br/>(not built)"]
        entry["Background entry point<br/>(not built)"]
        subgraph core["Core [pure Dart package]"]
            recording["Recording<br/>(not built)"]
            parsers["Bank parsers<br/>(not built)"]
            asking["Asking<br/>(not built)"]
            features["Sources, payments, budgets, splits, your data<br/>(not built)"]
            ledger["Ledger<br/>(not built)"]
        end
        storage["Storage adapter<br/>[drift]<br/>(not built)"]
        mailad["Mail adapter<br/>[IMAP over TLS]<br/>(not built)"]
        statements["Statement reader<br/>(not built)"]
        channel["Host channel<br/>(not built)"]
    end
    host -->|"1"| entry
    entry -->|"2"| recording
    entry -->|"3"| asking
    entry -->|"4"| features
    screens -->|"5"| features
    screens -->|"6"| asking
    screens -->|"7"| channel
    recording -->|"8"| parsers
    recording -->|"9"| ledger
    asking -->|"10"| ledger
    features -->|"11"| ledger
    core -->|"12"| storage
    recording -->|"13"| mailad
    recording -->|"14"| statements
    core -->|"15"| channel
    storage -->|"16"| db
    mailad -->|"17"| mail
    channel -->|"18"| host
    mailad -->|"19"| channel
```

| # | From | To | What is used |
|---|---|---|---|
| 1 | Android host | Background entry point | Each event, one at a time. *(not built)* |
| 2 | Background entry point | Recording | An SMS; mail or the SMS inbox due; a statement to import; sources to read again (F4). *(not built)* |
| 3 | Background entry point | Asking | Each payment recorded from an alert; a prompt's answer; the daily summary due. *(not built)* |
| 4 | Background entry point | Sources, payments, budgets, splits, your data | Each payment recorded, for budget warnings (F20); exporting and importing (F26). *(not built)* |
| 5 | Screens | Sources, payments, budgets, splits, your data | What each place shows and changes. *(not built)* |
| 6 | Screens | Asking | Later (F28), and the choice of prompts (F7). *(not built)* |
| 7 | Screens | Host channel | Permissions; the file picker; saving a mailbox sign-in and starting its first fetch, whose result the Mailbox place shows, such as a refused sign-in next to its field; notifications; and long work handed to the background engine. *(not built)* |
| 8 | Recording | Bank parsers | The raw text of each alert or statement line ([ADR 7](../adr/0007-bank-parsers-are-dart-code-in-the-core.md)). *(not built)* |
| 9 | Recording | Ledger | A payment recorded, or a source joined to one (B1). *(not built)* |
| 10 | Asking | Ledger | An answer's note and category. *(not built)* |
| 11 | Sources, payments, budgets, splits, your data | Ledger | Sources, payments, accounts, categories, budgets, splits and settlements, read and changed. *(not built)* |
| 12 | Core | Storage adapter | Storing and querying everything, through the core's Store interface. *(not built)* |
| 13 | Recording | Mail adapter | New messages from banks' senders, through the core's Mailbox interface. *(not built)* |
| 14 | Recording | Statement reader | A statement file's lines, through the core's Statement interface. *(not built)* |
| 15 | Core | Host channel | The SMS inbox, notifications, files and the database's path, through the core's interfaces for them. *(not built)* |
| 16 | Storage adapter | Database | SQL through drift (ADR 2). *(not built)* |
| 17 | Mail adapter | The user's mail server | IMAP over TLS (ADR 5). *(not built)* |
| 18 | Host channel | Android host | The one channel between Dart and Kotlin (ADR 4). *(not built)* |
| 19 | Mail adapter | Host channel | The mailbox sign-in, decrypted by the Android host for each fetch. *(not built)* |

| Component | District | What it does |
|---|---|---|
| Ledger | `base` | Accounts, categories, friends and payments, each payment a set of entries that sum to zero (ADR 3); money as a whole number of the currency's smallest unit (B9). *(not built)* |
| The core's interfaces | `base` | What the core needs from outside: Store, Mailbox, Statement, SMS inbox, Notifier, Files, Clock and Log (ADR 1). *(not built)* |
| Log | `base` | Memento's own log: event codes, counts, timings and kinds of error, kept 7 days (Q10). *(not built)* |
| Recording | `capture` | Turns sources into payments: keeps a supported bank's alerts only, with their raw text (B10, B11), drops failed and declined payments (B3), joins the sources of one payment (B1), checks an email's sender (B12), and reads statements (F3) and stored sources again (F4). *(not built)* |
| Bank parsers | `capture` | One for each bank and kind of message; each places a message under its bank's header as an alert, as one of the bank's other messages, or as one it can't place (ADR 7). *(not built)* |
| Sources | `capture` | A payment's sources (F8); separating a source from a payment, and joining payments that are one (F9), through the ledger. *(not built)* |
| Asking | `prompts` | Which payments are asked about, and how (B18, F7); Later (F28); the daily summary (F6); saving answers (F5). *(not built)* |
| Payments | `payments` | Listing and narrowing payments, correcting, adding and deleting them; accounts and categories; the record of recent actions, for undo (F16). *(not built)* |
| Budgets | `budgets` | A month's totals (F11), budgets (F18, F19, B17), warnings (F20) and mementos. *(not built)* |
| Splits | `splits` | Shares (B5, B6), balances (B7), settlements, and payments proposed as one (B8). *(not built)* |
| Your data | `data` | Export and import (F26), deleting all data (F25), where the data is (F29), and the diagnostic report (F30, Q10). *(not built)* |
| Screens | Each place's district; the shell, navigation and theme in `base` | The UX design's places. How a place draws its data, such as a budget as a gullak, is the screen's alone: the core holds no drawing. *(not built)* |
| Background entry point | `base` | The one Dart entry point the host starts; hands each event to the core. *(not built)* |
| Storage adapter | `base` | The schema, its migrations (Q8) and its queries, through drift and its `sqlite3` package (ADR 2), at the path the host gives. *(not built)* |
| Mail adapter | `capture` | Reads new messages from banks' senders over IMAP with TLS (ADR 5), with the authentication result the mailbox's provider recorded. *(not built)* |
| Statement reader | `capture` | Reads a statement file the user picks into lines for the parsers. *(not built)* |
| Host channel | `base` | The Dart side of the one channel to the Android host (ADR 4). *(not built)* |

### The Kotlin code

The Android host holds all of Memento's Android code, and uses only
Android's own functions (ADR 4).

```mermaid
flowchart TB
    android["Android<br/>[external system]"]
    bg["Background engine<br/>[Dart]"]
    ui["App engine<br/>[Flutter, Dart]"]
    subgraph host["Android host [Kotlin]"]
        sms["SMS receiver and inbox reader<br/>(not built)"]
        starter["Engine starter<br/>(not built)"]
        channel["Channel<br/>(not built)"]
        timers["Timers<br/>(not built)"]
        notifier["Notifier<br/>(not built)"]
        windows["Windows over the screen<br/>(not built)"]
        signin["Sign-in store<br/>(not built)"]
        files["Files<br/>(not built)"]
        backup["Backup rules<br/>(not built)"]
    end
    android -->|"1"| sms
    android -->|"2"| timers
    android -->|"3"| notifier
    android -->|"4"| backup
    sms -->|"5"| starter
    timers -->|"6"| starter
    notifier -->|"7"| starter
    notifier -->|"8"| windows
    windows -->|"9"| starter
    starter -->|"10"| bg
    bg -->|"11"| channel
    ui -->|"12"| channel
    channel -->|"13"| notifier
    channel -->|"14"| sms
    channel -->|"15"| signin
    channel -->|"16"| files
    channel -->|"17"| timers
    channel -->|"18"| ui
    signin -->|"19"| android
```

| # | From | To | What is used |
|---|---|---|---|
| 1 | Android | SMS receiver and inbox reader | The SMS broadcast, from holders of `BROADCAST_SMS` only. *(not built)* |
| 2 | Android | Timers | A job due: fetching mail, the daily summary, catching up on the SMS inbox. *(not built)* |
| 3 | Android | Notifier | A notification's button pressed, or its typed note sent. *(not built)* |
| 4 | Android | Backup rules | What a cloud backup or a transfer to a new phone may copy (B14). *(not built)* |
| 5 | SMS receiver and inbox reader | Engine starter | The SMS, ahead of any other event. *(not built)* |
| 6 | Timers | Engine starter | The work due. *(not built)* |
| 7 | Notifier | Engine starter | A prompt's answer: a note, or Split. *(not built)* |
| 8 | Notifier | Windows over the screen | Category pressed: the category list, with the categories the prompt carries. *(not built)* |
| 9 | Windows over the screen | Engine starter | The category chosen, or the sticky note's answer. *(not built)* |
| 10 | Engine starter | Background engine | Starts it, or reuses it, and hands it each event in order of urgency. *(not built)* |
| 11 | Background engine | Channel | Its calls on Android's functions. *(not built)* |
| 12 | App engine | Channel | Its calls on Android's functions. *(not built)* |
| 13 | Channel | Notifier | A notification posted or removed; a sticky note shown, with what it asks and the categories to offer. *(not built)* |
| 14 | Channel | SMS receiver and inbox reader | The inbox read since the last message read (Q3). *(not built)* |
| 15 | Channel | Sign-in store | The mailbox sign-in saved, read or deleted. *(not built)* |
| 16 | Channel | Files | The share sheet and the file picker; the database's path. *(not built)* |
| 17 | Channel | Timers | Timers set or cancelled. *(not built)* |
| 18 | Channel | App engine | Word that the background engine wrote; the first fetch's result; a notification tapped. *(not built)* |
| 19 | Sign-in store | Android | The keystore's key, which never leaves it (Q6). *(not built)* |

| Component | District | What it does |
|---|---|---|
| Engine starter | `base` | Starts the background engine for an event, or hands the event to the one running, an SMS ahead of any other; keeps the run alive as the Containers section says. *(not built)* |
| Channel | `base` | The Kotlin side of the one channel. *(not built)* |
| Timers | `base` | Android's job scheduler: fetching mail, the daily summary and catching up on the SMS inbox. *(not built)* |
| Notifier | `base` | Notification channels, and the UX design's notifications, private on the lock screen. *(not built)* |
| Files | `base` | The share sheet, for exports and diagnostic reports, and the file picker, for imports and statements; the database's path in the app's own storage. *(not built)* |
| Backup rules | `base` | Android's backup and transfer rules (B14). *(not built)* |
| SMS receiver and inbox reader | `capture` | Takes each SMS as it arrives, from Android's SMS broadcast only; reads the inbox since the last message read (Q3). *(not built)* |
| Sign-in store | `capture` | Encrypts the mailbox sign-in with a key the keystore holds; deletes both when the mailbox is disconnected (B13). *(not built)* |
| Windows over the screen | `prompts` | The category list, a see-through screen opened from a prompt's button, and the sticky note, a window over other apps (F7). Drawn with Android's own views, from what the prompt carries: the payment's words and the categories to offer. *(not built)* |

### Where the code lives

`core/` is the pure Dart package (ADR 1). `app/` is the Flutter app, with
the Android host in `app/android/`. In each, a folder named after a
district, at any depth, holds that district's code or tests, and no other
folder takes a district's name: test data, such as the anonymised messages
the parsers are tested on, goes in folders named `fixtures`. This is not
enforced. The rest of `core/` and `app/` is `base`. The map in
[`.gitattributes`](../../.gitattributes) follows this.

## Critical paths

`AGENTS.md` names these four.

### An SMS alert becomes a payment and its prompt

```mermaid
sequenceDiagram
    autonumber
    participant A as Android
    participant H as Android host
    participant E as Background entry point
    participant R as Recording and parsers
    participant L as Ledger and storage
    participant K as Asking
    actor U as User
    A->>H: an SMS received
    H->>E: start or reuse the engine, and hand over the SMS ahead of any other event
    E->>R: an SMS arrived
    R->>R: parse it, and stop if it is no supported alert, or a failed or declined payment
    R->>L: keep the source with its raw text, and join it to its payment or record a new one
    R-->>E: the payments recorded
    E->>K: a payment recorded from an alert
    K->>H: its prompt, unless it was asked about already
    H->>A: the notification, or the sticky note
    H->>H: tell the app engine to refresh, if it runs
    opt then, at each run
        E->>R: catch up on the SMS inbox
        R->>H: messages since the last one read
        H-->>R: the messages, each recorded as from step 4
    end
    U->>H: Category, Note or Split
    H->>E: the answer
    E->>K: save the answer
    K->>L: the note or the category
```

| Step | What happens |
|---|---|
| 1 | Android still delivers the SMS broadcast to a receiver an app declares in its manifest, whatever Android version the app targets ([Android's broadcast exceptions](https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions), read on 2026-12-06), so it reaches Memento while Memento is closed. Q1's 10 seconds start here, and the receiver keeps the run alive as the Containers section says. |
| 2 | The SMS goes ahead of any other event. Long work runs in an isolate of its own, so it doesn't hold the SMS (Containers). |
| 4 | Nothing but a supported bank's alert is kept (B10); a failed or declined payment is not recorded (B3). A message under the bank's header that its parser can't place is counted, for the check in Watching in production. |
| 5 | The source is matched to a payment already recorded from another source, by account, amount, time and reference (B1), or a new payment is recorded. |
| 8 | Asking follows the user's choice (F7): a notification, a sticky note, or nothing, with prompts off, for the daily summary. It asks once (B18). |
| 11 to 13 | Q3: once the prompt is posted, an alert that arrived while the phone was off, or Memento was stopped, is recorded. A message already kept is skipped. |
| 14 to 17 | Category opens the category list over the screen, drawn by the host from the categories the prompt carries; Note takes the typed note in the notification; Split opens the app's Split place. |

### An email alert becomes a payment

```mermaid
sequenceDiagram
    autonumber
    participant A as Android
    participant H as Android host
    participant E as Background entry point
    participant R as Recording and parsers
    participant M as Mail adapter
    participant S as The user's mail server
    participant L as Ledger and storage
    A->>H: the mail timer is due, with a network
    H->>E: hand over mail due
    E->>R: fetch mail
    R->>M: new messages from banks' senders since the last one read
    M->>H: the mailbox sign-in
    H-->>M: the sign-in, decrypted with the keystore's key
    M->>S: IMAP over TLS, sign in, search and fetch
    S-->>M: the messages
    M-->>R: each message's text and the provider's authentication result
    R->>R: check the sender, then parse as for an SMS
    R->>L: keep the source, and join it to its payment or record a new one
    R-->>E: the payments recorded
```

| Step | What happens |
|---|---|
| 1 | About every 30 minutes, and when Memento opens (ADR 5). Q2's hour runs from the email's arrival in the mailbox. |
| 7 | Over TLS from the first byte, never upgraded from plain text (structural rules). When the mailbox refuses the sign-in, the host posts the notification for a problem that stops payments being recorded, and Month shows its banner, as the UX design's States say. With no network, the next timer tries again. |
| 10 | An email is trusted as a bank's alert only when the `Authentication-Results` field that carries the mailbox provider's own identifier says it passes for the bank's domain (B12). Every other such field is ignored, since a sender can write one into its message ([RFC 8601](https://www.rfc-editor.org/rfc/rfc8601), sections 2.5, 4.1 and 5). |
| 12 | From here, prompts follow steps 7 to 10 and 14 to 17 of the SMS path. |

### An update opens what an earlier release stored

```mermaid
sequenceDiagram
    autonumber
    participant P as Google Play
    participant A as Android
    participant G as The first engine to start
    participant D as Storage adapter
    participant F as Database
    P->>A: the new release, with the same application ID and signing key
    A->>A: replace the app and keep its files
    A->>G: start, for the next event or when the user opens Memento
    G->>D: open the database
    D->>F: take the write lock, with BEGIN IMMEDIATE
    D->>F: read the schema's version
    D->>F: each migration from that version to this release's, then commit
    alt a migration fails
        F-->>D: roll back, leaving the data as the earlier release stored it
        D-->>G: the error, logged, and nothing written
    end
```

| Step | What happens |
|---|---|
| 1 | An update installs over the earlier release only with the app's identity unchanged. |
| 5 to 7 | Q8: each migration is tested from each released version's stored data. The version is read inside the lock, so the other engine, starting meanwhile, waits for the lock, then finds the new version and has nothing to migrate. |

### Moving to a new phone

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant O as Memento on the old phone
    participant A as Android
    participant N as Memento on the new phone
    alt Android's transfer, while the new phone is set up
        A->>O: copy Memento's files, by its transfer rules
        O-->>A: the database, without the sign-in store or the log
        A->>N: the database, in place before Memento first starts
    else export and import
        U->>O: Export
        O->>O: the background engine writes all the data but the sign-in, with the format's version
        O->>A: the share sheet
        A-->>U: the file, where the user saves or sends it
        U->>N: Import from a file
        N->>A: the file picker
        A-->>N: the file
        N->>N: check the version and every record against the ledger's rules, then write all in one transaction, or nothing
    end
```

| Step | What happens |
|---|---|
| 1 to 3 | B14: Android's cloud backup holds none of Memento's data; a transfer to a new phone holds the data but no mailbox sign-in, so the user connects the mailbox again. |
| 4 to 11 | F26. The export file's format is in the public interface: a file from any release imports into that release or a later one. It is not encrypted, a threat the owner accepted (Technical risks). |

## Structural rules

- **The core imports no Flutter, platform, storage or network library**
  (ADR 1). A test over `core/`'s imports and its `pubspec.yaml`.
  *(not built)*
- **Only the mail adapter opens a network connection, and only over TLS
  from the first byte, never upgraded from plain text, with the server's
  certificate checked** (Q5, Q6). A test that fails on a network import
  outside the mail adapter, in the Dart and in the Kotlin code; tests
  against a server with a bad certificate and one that offers no TLS; Q5's
  "Where data goes" suite at qualification. *(not built)*
- **Android's functions are reached only through the Android host, and the
  host only through the one channel** (ADR 4). A test that Flutter's
  generated list of the app's plugins is empty, and that the Android
  build's dependencies are Flutter's own. *(not built)*
- **One build setting leaves out the SMS receiver and the inbox reader,**
  for a build without SMS (Technical risks). The build without them passes
  its tests, and its merged Android manifest asks for no SMS permission.
  *(not built)*
- **Capture runs only in the background engine:** recording is reached
  only from the background entry point. A test that no file under
  `app/lib/` but the entry point imports recording. *(not built)*
- **The SMS receiver is open only to holders of Android's `BROADCAST_SMS`
  permission, and no other part of the host is open to other apps but the
  one that opens Memento from the launcher.** A test of the merged Android
  manifest. *(not built)*
- **Nothing goes to Android's system log in a release build, and Memento's
  own log takes only event codes, counts, timings and kinds of error:
  never alert text, an amount, an account number, a name or a note** (Q7,
  Q10). Flutter's default error handlers write errors to the device's log
  ([Handling errors in Flutter](https://docs.flutter.dev/testing/errors),
  read on 2026-12-06), and an error's message can hold the text it failed
  on, so both engines replace `FlutterError.onError` and
  `PlatformDispatcher.onError` with handlers that write only an error's
  kind to Memento's log, and the host sets its own handler for uncaught
  exceptions. Checked by the log's interface, which takes no free text; a
  test that fails on a print or an Android log call outside the log; a
  test that an uncaught error carrying alert text leaves nothing in the
  system log; and Q7's and Q10's own measures. *(not built)*
- **Money is a whole number of its currency's smallest unit, with its
  currency, and amounts in different currencies are never added** (B9,
  ADR 2). The ledger's money type and its tests. *(not built)*
- **A payment's entries sum to zero in each currency** (ADR 3). The ledger
  refuses to save a payment whose entries don't, with its tests.
  *(not built)*
- **Each change to the shape of the stored data comes with a migration**
  (Q8). drift's schema tests, and Q8's test from each released version's
  stored data. *(not built)*

## Data and trust

- **Stored:** everything Memento keeps is on the phone, in its own app
  storage, which only Memento can read and which Android encrypts: the
  database, the sign-in store and Memento's log. The database holds the
  sources, payments, accounts, categories, budgets, friends, splits,
  settlements and the record of recent actions. An export file or a
  diagnostic report, once made, waits in the app's cache for the app the
  user sends it through, until the next one replaces it or Android clears
  the cache.
- **Personal data:**

  | Data | Why | How long | How it is deleted |
  |---|---|---|---|
  | Alerts' and statement lines' raw text | Recording payments, and recording them again (F4) | As long as the payment recorded from it (B11) | With its payment, once the deletion can't be undone; with all data (F25); by uninstalling |
  | Payments, accounts, notes, categories, budgets | The user's record and plan | Until the user deletes them (B13) | As above |
  | Friends' names, splits and settlements | Splitting and settling up | Until the user deletes them (B13) | As above |
  | Mailbox address and sign-in | Fetching email alerts | Until the mailbox is disconnected, or all data deleted (B13) | The sign-in store's file and its keystore key are deleted |
  | Record of recent actions | Undo (F16) | While each action can be undone (B13) | Dropped when it can no longer be undone |
  | Memento's log | Tracing a fault (Q10) | 7 days (B13) | Older entries dropped as new ones are written |
  | A diagnostic report and the sender's address, as the developer receives them | Tracing the fault the user reports (Q10) | The owner's decision, asked on 2026-12-06 | The owner's decision, asked on 2026-12-06 |

- **Leaving,** as Q5, B14 and Q10 state:
  - the mailbox sign-in, to the user's own mail server, each time Memento
    signs in to read alerts, once the user has connected the mailbox
    (ADR 5);
  - an export file, with all the data but the sign-in, wherever the user
    saves or sends it (F26), not encrypted (Technical risks);
  - the database, to a new phone set up from this one, by Android's
    transfer (B14);
  - a diagnostic report, through an app the user chooses, to the
    developer, who receives the sender's address with it. It holds
    Memento's and Android's versions and 7 days of Memento's log: no alert
    text, amount, account number, name or note (Q10), but which banks'
    messages were read, and when.

  Nothing else leaves: Memento takes in no analytics, crash reporter,
  advertising, AI service or update check, and Android's cloud backup
  holds none of its data (B14). The cloud build adds shared splits, which
  the change that builds F27 adds here.
- **Outside input:**
  - **SMS:** from any sender. A header doesn't prove who sent it
    ([TRAI's rules](../research/indian-law.md#5-trai-commercial-sms-headers-dlt-and-suffixes)),
    so a parser takes an alert only from its bank's headers and in its
    bank's form; anything else is dropped unstored (B10).
  - **Email:** trusted as an alert only when its sender checks out (B12),
    by the `Authentication-Results` field carrying the mailbox provider's
    own identifier; any other such field is the sender's own and is
    ignored (ADR 5). The mail adapter reads the message's text; it never
    renders HTML or loads anything a message links.
  - **Statement files and import files:** files the user picks. Each is
    checked against the ledger's rules before anything is written, in one
    transaction, or not written at all.
  - **Notification replies:** the typed note, stored as the user's note.
- **Secrets:** the one secret Memento holds is the user's mailbox sign-in,
  in the sign-in store, encrypted with a key that never leaves the
  keystore (Q6). The build's own secrets, such as the signing key, never
  enter the repository; the operations document lists them by name once a
  build exists.
- **What can go wrong:**

  | Threat | Response |
  |---|---|
  | An SMS from a header that isn't its bank's, posing as the bank, records a payment that never happened. | Fixed: a parser takes an alert only from its bank's headers, and anything else is dropped unstored (B10), tested with another sender for each parser (ADR 7). |
  | An SMS sent by someone else under a bank's own header, in the bank's form, records a payment that never happened: a header doesn't prove who sent it. | The owner's decision, asked on 2026-12-06. |
  | A forged email posing as a bank records a payment. | Fixed by B12, with its test, which includes an email carrying a forged `Authentication-Results` field that says it passed. |
  | Another app sends Memento a fake SMS broadcast. | Fixed by the structural rule on the SMS receiver, with its test. |
  | Someone between the phone and the mail server reads the sign-in. | Fixed by the structural rule on TLS, with its test (Q6). |
  | The sign-in is read from Memento's files or the system log. | Fixed by Q6, with its test. |
  | Alert text, amounts or names reach the system log or a diagnostic report. | Fixed by Q7 and Q10, with their tests, and the structural rule on the system log, with its test of an uncaught error. |
  | A diagnostic report shows which banks the user has and when they paid, linked to their address. | Handed to the user: Memento shows what the report holds before it can be sent (F30, Q10), and it leaves only if the user sends it. |
  | Memento's data reaches Android's cloud backup. | Fixed by B14, checked by a person on a release build. |
  | Amounts show on the lock screen. | Handed to Android: notifications showing amounts are private on the lock screen, as the UX design says, so the phone's own setting decides. |
  | Prompts reach apps the user has given access to notifications, and watches paired with the phone. | Handed to Android and the user: only the apps and devices the user has allowed see them. |
  | A crafted statement or import file writes broken records. | Fixed: each file is checked against the ledger's rules and written in one transaction, or not at all, tested with broken files by the changes that build F3 and F26. |
  | Android, or a phone maker's battery saver, stops capture and an alert is missed. | Fixed by Q3, with its test: the inbox is read again at the next run. |
  | Anyone who gets an export file reads the whole money history. | Accepted by the owner on 2026-12-06 (Technical risks). |
  | Anyone who can read the phone's storage outside Android's protection reads the database. | Accepted by the owner on 2026-12-06 (Technical risks). |
  | Anyone holding the unlocked phone opens Memento and reads the whole money history. | Accepted by the owner on 2026-12-06 (Technical risks). |

## Watching in production

Memento has no server and sends nothing to its developer (Q5), so nothing
reaches the developer on its own. What stands in:
- **Common health,** read in Memento's log on the owner's phone, from a
  diagnostic report made each week, so four cover the month Q1 and Q2 are
  measured over:
  - an SMS alert becomes a payment and its prompt: alerts recorded a day
    (traffic), messages under a supported bank's header that its parser
    can't place (errors), time from SMS to prompt, an SMS that arrived
    during long work included (latency, Q1);
  - an email alert becomes a payment: fetches run and failed (traffic,
    errors), time from the email to its payment (latency, Q2);
  - an update opens what an earlier release stored: migrations run and
    failed (errors);
  - moving to a new phone: exports and imports run and failed (errors);
  - for all four: battery used a day (saturation, Q9), read in Android's
    battery settings.
- **Heartbeat:** none leaves the phone. The check on the phone below
  stands in for the one that matters most, capture stopping.
- **Where measures are kept:** in Memento's log on the phone, as counters
  and timings with no label per payment, for 7 days (Q10).
- **The checker:** on the phone, Memento itself. When a supported bank's
  parser can't place three messages under its header within a week, or
  the mailbox refuses the sign-in, it raises the UX design's notification
  for a problem that stops payments being recorded, and Month's banner
  (the UX design's States), on any user's phone; nothing leaves it.
  Beyond the phone, the owner reads their own phone's reports, and faults
  on other users' phones arrive as diagnostic reports they choose to send,
  and as issues.
- **Districts:** the SMS path's measures fall in `capture`, `prompts` and
  `base`; the email path's in `capture` and `base`; the update's in
  `base`; moving's in `data` and `base`; battery in `base`.

## Technical risks

- **The 10-second prompt (Q1).** Starting the background engine, a phone
  maker's battery saver, or an SMS that arrives while a statement or a
  file is being written in one transaction, may hold a prompt past 10
  seconds, which is also about how long Android lets the receiver hold its
  broadcast. Shown first by the prototype the brief's seventh risk asks
  for, on the owner's phone with Memento closed, before the change that
  builds F1; then by Q1's month, whose measure includes an SMS during long
  work. Done: an SMS goes ahead of every other event; long work runs in an
  isolate of its own; an expedited job keeps the run alive past the
  receiver; and the run posts the prompt before it catches up on the
  inbox.
- **The hour for email (Q2).** Android's Doze and app standby can put off
  the mail timer past an hour. Shown by Q2's month. Done: mail is also
  fetched when Memento opens (ADR 5).
- **Battery (Q9).** Fetching mail every half hour, and an engine start for
  each SMS, may cost more than 2% a day. Shown by Q9's week. Done: a
  fetch reads only new messages from banks' senders, and holds no
  connection open.
- **Years of data (Q4).** Summing ledger entries for a month at 25,000
  payments may pass a second. Shown by Q4's test. Done: indexes by date and
  account.
- **Two engines writing at once.** The app engine and the background
  engine write the same file, and may wait on each other, or both try to
  migrate it after an update. Shown by tests that write and start from
  both, and by errors in the log. Done: WAL mode and a busy timeout on each
  connection, short transactions, capture in the background engine alone,
  and migrations under `BEGIN IMMEDIATE`.
- **Bank alerts change their wording.** A parser can't place a bank's new
  alerts, so they are dropped unstored (B10) and payments are missed.
  Shown by the check on the phone (Watching in production), and by the
  owner's month checked against statements. Done: an update whose parsers
  read more reads the SMS inbox and the mailbox again, back to when that
  bank's alerts were last recorded, and records what it missed, as Q3
  asks of any alert in the inbox; messages already kept are skipped. An
  alert read wrongly, rather than not at all, is read again from its kept
  raw text (B11, F4).
- **A mailbox that records no authentication result.** Its alerts can't be
  trusted (B12), so none is recorded. Shown when a mailbox is connected.
  Done: the change that builds F2 names the providers whose result it
  reads.
- **App passwords withdrawn** (the brief's fourth risk). Google discourages
  them, and revokes them when the account's password changes. Shown by
  Google's announcements, and by a mailbox refusing the sign-in, which
  raises the UX design's notification. Done: the user makes a new app
  password; if Google withdraws them, reading Gmail is a new decision that
  revisits Q5 (ADR 5).
- **Google refuses the SMS exception** (the brief's first risk). Shown by
  Google's answer to the declaration. Done: one build setting leaves out
  the SMS receiver and the inbox reader (structural rules), and that build
  records from email, statements and typing. A build that keeps them,
  installed from outside Google Play, needs Android's developer
  verification
  ([the brief](brief.md#outside-rules)).
- **The signing key.** An update installs over an earlier install only
  when both are signed with the same key, so a lost key, or one that
  differs between the Google Play build and a build from elsewhere, leaves
  users unable to update. Shown before the first upload to Google Play.
  Done: the owner chooses, before that upload, which key signs Memento on
  Google Play and outside it; the public interface in `AGENTS.md` names
  the app's identity.
- **Android versions differ** in their backup and transfer rules (B14),
  the notification permission and the limits on background work. Shown by
  Q1's, Q3's and B14's checks on each version supported. Done: the first
  change with code names the oldest Android version Memento supports, and
  a reference phone for Q4.
- **The sticky note (F7).** A window over other apps needs Android's
  "display over other apps" setting, and may not show over the lock screen.
  Shown by the tests of the change that builds F7, which sets what happens
  then; a prompt as a notification always works.
- **Faults on users' phones are seen late.** Nothing is sent (Q5), so a
  fault is seen only when a user sends a diagnostic report. Done: the
  report holds what tracing needs (Q10).
- **Accepted, 2026-12-06: the export file and the database rely on what
  the user and Android protect.** Anyone who gets an export file reads the
  whole money history, and the database relies on Android's own encryption
  ([ADR 6](../adr/0006-no-encryption-beyond-androids.md)). The owner: "for
  the first version I think this is fine. Encryption can come as later
  enhancement".
- **Accepted, 2026-12-06: no app lock.** Anyone holding the unlocked phone
  can open Memento and read the whole money history. The owner: "first
  version can skip the app lock and it can come as an enhancement."

## Decisions

The ADRs in force. None adds a dependency beyond those ADRs 1 and 2
chose: Flutter, drift with its `sqlite3` package, and SQLite.

- [1. Flutter with a pure Dart core](../adr/0001-flutter-with-a-pure-dart-core.md)
- [2. SQLite on the device, through drift](../adr/0002-sqlite-on-the-device-through-drift.md)
- [3. A double-entry ledger in the core](../adr/0003-a-double-entry-ledger-in-the-core.md)
- [4. One Android host, in Kotlin](../adr/0004-one-android-host-in-kotlin.md)
- [5. Email alerts over IMAP, with a password](../adr/0005-email-alerts-over-imap-with-a-password.md)
- [6. No encryption beyond Android's](../adr/0006-no-encryption-beyond-androids.md)
- [7. Bank parsers are Dart code in the core](../adr/0007-bank-parsers-are-dart-code-in-the-core.md)
