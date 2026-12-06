# 3. A double-entry ledger in the core

- **Status:** accepted
- **Date:** 2026-12-06
- **Supersedes:** none

## Context

Memento's numbers are what the user plans with, so every total and balance
must add up: integrity is in the smallest set of its
[architecture](../product/architecture.md#characteristics). The
[requirements](../product/requirements.md) ask for:
- transfers and settlements counted as neither spending nor income, and a
  refund reducing the spending in its category (B4);
- a split payment counted as the user's spending by their share alone (B5),
  with shares that add up exactly to its amount (B6);
- a balance with each friend that is exactly its splits and settlements
  (B7);
- exact amounts, never added across currencies (B9);
- an account's budget counting all money paid out of it, less refunds, but
  not transfers (B17);
- a kind the user can correct (F14);
- a payment's amount, direction, accounts and date taken from its sources
  until the user corrects them (B2), and kept unchanged when its sources
  are recorded again (F4, Q8).

What is stored is in Memento's public interface: every release opens what
any earlier one stored (Q8). The shape of a payment is therefore hard to
change once the first release is out.

## Decision

The core keeps a double-entry ledger.
- **Accounts** are the user's own accounts (bank accounts, cards, cash),
  each category, of spending or of income, each friend, and an account for
  spending and one for income not yet given a category.
- **A payment** is a set of entries, each an account and a signed amount in
  one currency. A payment's entries sum to zero in each currency, and the
  ledger refuses to save one whose entries don't.
- **A payment's kind follows from the accounts its entries touch:** a
  user's account and a spending category for spending; an income category
  and a user's account for income; two of the user's accounts for a
  transfer; money back from a spending category for a refund; a user's
  account and a friend for a settlement. Correcting the kind rewrites the
  entries.
- **A split** puts the user's share in the category, and each friend's
  share in that friend's account; when a friend paid, the user's share is
  owed to that friend.
- **Totals and balances are sums of entries,** computed when read, never
  stored as running sums.
- **Sources stay apart from payments:** one payment can have several
  sources (B1), each kept with its raw text (B11).
- **A payment keeps which of its values the user set:** its amount,
  direction, accounts, date and kind, each marked when the user corrects
  it (F14). Recording its sources again (F4) rewrites only the values the
  user hasn't set.

## Options considered

- **A double-entry ledger.** Chosen. Each rule above is a sum over entries,
  transfers, refunds, splits and settlements need no special case, and the
  zero sum catches a broken write.
- **A record for each payment with its kind and the fields each kind
  needs,** such as from, to, category and shares. Rejected: it is closer
  to the requirements' words, but each kind's effect on totals and balances
  becomes a rule written again in each query, and nothing in the data shows
  a broken write.
- **Running totals and balances stored as they change.** Rejected: they
  drift from the payments they sum, while B7 asks for exactly what the
  splits and settlements add up to.

## Consequences

- **Every total is a query over entries,** so entries are indexed by date
  and account, and Q4 (a month within a second at 25,000 payments) is
  measured on them.
- **The screens show payments, not entries.** The ledger maps between the
  two, and the requirements' terms stay the user's words.
- **Correcting a payment rewrites its entries** in one transaction, and
  marks the values the user set, so recording again keeps them.
- **The entries' shape is part of the stored data,** so changing it is a
  migration, tested as Q8 asks.
