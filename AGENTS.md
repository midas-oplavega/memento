# AGENTS.md

Rules for agents working on Memento, beyond the framework's core
rules. Memento is an open source, privacy-first personal finance app that
records money in and out from bank SMS and email alerts; the README says
more.

Names of these kinds stay private, as `securing-a-product` says: the
owner's other private repositories and projects, and other people's names
and accounts.

Framework version: 0.6.0

## Critical paths

A change to one is large. Each has a sequence diagram in the
architecture.
- [An SMS alert becomes a payment and its prompt](docs/product/architecture.md#an-sms-alert-becomes-a-payment-and-its-prompt):
  F1, F5, Q1, Q3.
- [An email alert becomes a payment](docs/product/architecture.md#an-email-alert-becomes-a-payment):
  F2, Q2, B12.
- [An update opens what an earlier release stored](docs/product/architecture.md#an-update-opens-what-an-earlier-release-stored):
  Q8.
- [Moving to a new phone](docs/product/architecture.md#moving-to-a-new-phone),
  by Android's transfer or by export and import: F26, B14.

## Public interface

What users' phones and Memento's later releases rely on. Memento's
versions are measured against it.
- **The stored data:** what the database holds, as the storage adapter's
  migrations shape it. Every release opens what any earlier one stored
  ([Q8](docs/product/architecture.md#an-update-opens-what-an-earlier-release-stored)).
- **The export file's format:** a file from any release imports into that
  release or a later one
  ([F26](docs/product/architecture.md#moving-to-a-new-phone)).
- **The app's identity:** its Android application ID and the key it is
  signed with. An update installs over an earlier release, keeping its
  data, only with both unchanged
  ([Containers](docs/product/architecture.md#containers),
  [the signing key](docs/product/architecture.md#technical-risks)).
- **The addresses each release has built in:** the privacy policy's (B16),
  which Google Play also asks for, and the one Memento names for sending
  diagnostic reports (F30). Moving either breaks the releases that hold
  it.

## Districts

A district is a view of Memento, not a wall: the districts share code
through `base`, which holds the shared core (the ledger, money and the
interfaces the rest use), storage, the Android host and the app's shell.
The map is in [`.gitattributes`](.gitattributes), and the architecture's
[components](docs/product/architecture.md#components) are each in one.

- `capture`: records payments from bank SMS, email alerts and statements, each payment once. Builds on `base`.
  Health: Q2 and Q3, and [its measures](docs/product/architecture.md#watching-in-production).
- `prompts`: asks the user about each new payment while they remember it, or once a day in a summary. Builds on `base`.
  Health: Q1, and [its measures](docs/product/architecture.md#watching-in-production).
- `payments`: lets the user read and correct their payments, accounts and categories, and undo changes. Builds on `base`.
  Health: Q4 and B4, in the [requirements](docs/product/requirements.md).
- `budgets`: shows a month's spending against the user's budgets, with warnings and the mementos of past months. Builds on `base`.
  Health: Q4 and B17, in the [requirements](docs/product/requirements.md).
- `splits`: splits payments with friends, keeps each balance and records settling up. Builds on `base`.
  Health: B5 to B8, in the [requirements](docs/product/requirements.md).
- `data`: shows where the user's data is, moves it to a new phone, deletes it and makes the diagnostic report. Builds on `base`.
  Health: Q10 and B14, and [its measures](docs/product/architecture.md#watching-in-production).
- `base`: the shared core, storage, the Android host and the app's shell, with the build and test harness. Builds on none.
  Health: Q8 and Q9, and [its measures](docs/product/architecture.md#watching-in-production).
- `project`: the repository's own documents, and the files nothing builds on. Builds on none.
  Health: `checks/links`.
