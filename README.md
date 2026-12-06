# Memento

Memento is an open source, privacy-first personal finance app. It reads bank
SMS and email alerts to record the money coming into and going out of your
accounts automatically, and lets you split expenses with friends in the same
app.

**Status:** design stage. There is no code yet, and contributions are not
being accepted at this stage.

## The problem

Money moves through many channels: several bank accounts, credit and debit
cards, UPI. Nothing shows in one place what came in and what went out.
Working that out usually means going through statements months later, when
nobody remembers what half the transactions were for.

Shared expenses are one part of this. They are often entered into a
splitting app months after they were paid, by which time everyone has
forgotten the details.

## Goals

- **Automatic capture.** Detect transactions from bank SMS and email alerts,
  so nothing has to be typed in.
- **A prompt at the moment of spending.** Notify as soon as a transaction is
  detected, with one tap to add a note or split it, or once a day, for those
  who prefer it.
- **Multiple sources without duplicates.** Recognise when an SMS, an email
  and a statement line describe the same transaction.
- **A plan to spend against.** Set a budget for each category of spending
  and each account, and see what has been spent against it as payments arrive.
- **Splitting built in.** Split any transaction with friends, track balances
  and settle up, including partial settlements.
- **Private by default.** The first release is local-only: your data stays
  on the phone, and moves only to a new phone set up from it.

The first target is Android, with banks, cards and UPI in India.

## Privacy

The first release is local-only.

- Raw messages, transactions and account details stay on the phone, and
  move only to a new phone set up from it.
- Splits use local names for friends, and nothing is synced.

The design leaves room for a later cloud release, which is not scheduled. It
would be a separate, optional build that adds an account, sync between your
own devices, a website and splits shared with friends.

## Documents

- [Product brief](docs/product/brief.md): the problem Memento solves, for
  whom, its goals, and the rules it works within.
- [Product requirements](docs/product/requirements.md): what Memento does
  and the qualities it must have.
- [UX design](docs/product/ux.md): how users meet Memento, its places,
  and the conventions every screen follows.
- [Architecture](docs/product/architecture.md): how Memento is built, its
  parts, the rules its structure holds, and where its data goes.
- [Research](docs/research/): the sources behind the brief, each with the
  date it was read.
- [Architecture decisions](docs/adr/): each choice that shapes the app, with
  its reasons.
- [AGENTS.md](AGENTS.md): the rules for agents working on Memento.

## Help

Questions and ideas go in this repository's
[issues](https://github.com/midas-oplavega/memento/issues). Never post real
bank messages or account details there.

## Licence

AGPL-3.0-or-later. Copyright (C) 2026 Midas Oplavega. See [LICENSE](LICENSE).
