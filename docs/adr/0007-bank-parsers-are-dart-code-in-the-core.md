# 7. Bank parsers are Dart code in the core

- **Status:** accepted
- **Date:** 2026-12-06
- **Supersedes:** none

## Context

Payments are recorded from supported banks' SMS alerts, email alerts and
statements (F1 to F3), and recorded again once an update reads them better
(F4). Only alerts are kept (B10), each with its raw text (B11), and failed
or declined payments are not recorded (B3). Banks change their alerts'
wording without notice, and each new bank is new parsing.

[ADR 1](0001-flutter-with-a-pure-dart-core.md) puts parsing in the core,
written once for every platform. The local-only build talks to no server
but the mailbox's (Q5). Real bank messages are never committed, so tests
use anonymised copies ([brief](../product/brief.md#security)).

## Decision

- **Each supported bank's messages are read by parsers written in Dart in
  the core,** one for each bank and kind of message: SMS, email or
  statement. Each knows its bank's SMS headers and email senders, and is
  tested on anonymised copies, another sender among them.
- **A parser places each message under its bank's header** as an alert,
  as one of the bank's other messages, such as a one-time password or an
  offer, or as one it can't place. Only alerts are kept (B10); the ones it
  can't place are counted, so a bank's new wording shows on the phone
  before payments go missing for long.
- **Parsers ship with the app:** a parser changes in a release.
- **Each source is kept with its raw text and the version of the parser
  that read it,** so F4 reads again the sources an update's parsers read
  better.

## Options considered

- **Dart code in the core.** Chosen. Tested like the rest of the core, on a
  development machine, and reused by the iPhone version.
- **Rules as data files, such as patterns for each bank, read by one
  generic reader.** Rejected: banks differ in more than one pattern
  language covers, such as amounts, dates, card and UPI forms, and the
  wording of failed and declined payments; and the files would still ship
  with a release.
- **Rules downloaded between releases.** Rejected: a server besides the
  mailbox's, against Q5.
- **Parsers in the Android host, in Kotlin.** Rejected: ADR 1 writes
  parsing once, in the core.

## Consequences

- **Adding a bank is a change in the `capture` district** and its tests.
- **A fix to a parser waits for a release,** and the stored raw text lets it
  record the missed payments again (F4).
- **Anonymised copies of each bank's messages** are kept as test data.
