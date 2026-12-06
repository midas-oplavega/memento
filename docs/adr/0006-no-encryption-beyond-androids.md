# 6. No encryption beyond Android's

- **Status:** accepted
- **Date:** 2026-12-06
- **Supersedes:** none

## Context

The phone holds the user's whole money history, with the raw text of their
bank alerts ([brief](../product/brief.md#security)). Android keeps other
apps out of Memento's files and encrypts the phone's storage. The brief
already asks for the mailbox sign-in to be encrypted with a key the
keystore holds, and kept out of backups; that is the sign-in store of
[ADR 4](0004-one-android-host-in-kotlin.md).

Two things could be encrypted by Memento as well: the database
([ADR 2](0002-sqlite-on-the-device-through-drift.md) leaves it open), and
the export file a user makes to move to another phone (F26), which holds
their whole history and goes wherever they save or send it.

## Decision

Memento encrypts neither its database nor its export file itself. The
database relies on Android's own encryption and its separation of apps;
the export file is as private as the place the user keeps it. The mailbox
sign-in stays encrypted with a keystore key.

The owner accepted both threats on 2026-12-06, for the first version, with
encryption as a later enhancement; the architecture's
[technical risks](../product/architecture.md#technical-risks) record them.

## Options considered

- **Neither.** Chosen. No new dependency and no extra step.
- **The export file, with a passphrase the user sets when exporting and
  types when importing.** Rejected for now: a passphrase step on Export and
  on Import, and a forgotten passphrase makes the file useless.
- **The export file, and the database with SQLCipher, its key in the
  keystore.** Rejected: a native dependency whose licence, which its
  publisher calls "a BSD-style license", gives no SPDX identifier and would
  need checking with the library it is built with; slower queries, against
  Q4; and little gained, since background capture opens the database while
  the phone is locked, so its key would have to be usable whenever Android
  has unlocked the files.

## Consequences

- **Anyone who gets an export file reads the whole money history.**
- **Anyone who can read the phone's storage outside Android's protection
  reads the database.**
- **Encrypting the export file later** is a new version of its format, in
  the public interface, which the import keeps reading. **Encrypting the
  database later** converts the existing one, as ADR 2 says.
