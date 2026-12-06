# 4. One Android host, in Kotlin

- **Status:** accepted
- **Date:** 2026-12-06
- **Supersedes:** none

## Context

Capture and prompts need Android functions that Flutter doesn't provide:
receiving and reading SMS, running work on a timer while Memento is closed,
notifications whose buttons work without opening the app, the keystore, and
windows over other apps. [ADR 1](0001-flutter-with-a-pure-dart-core.md)
puts the SMS part in Kotlin, and says it must start the Dart core in the
background, the most delicate platform code in the project.

Three requirements shape how: a prompt within 10 seconds of an SMS with
Memento closed (Q1), no SMS alert missed (Q3), and under 2% of the battery
a day (Q9). [ADR 2](0002-sqlite-on-the-device-through-drift.md) adds that a
write from a background engine doesn't refresh the app's screens by
itself.

## Decision

One Kotlin part of the app, the Android host, holds all of Memento's
Android code, using only Android's own functions: the SMS broadcast and
inbox, the job scheduler, notifications with buttons and typed replies, the
keystore, windows over other apps, the share sheet and file picker, and the
backup and transfer rules.
- **One background entry point.** For every event while Memento is closed,
  and for capture and long work at any time, the host starts one headless
  Dart engine, or hands the event to the one running, through one entry
  point. Events go in order of urgency: an SMS first, then a prompt's
  answer, then a timer's work.
- **Long work doesn't hold an SMS:** it runs in a Dart isolate of its own
  in the background engine, with its own database connection.
- **Each run is kept alive by Android's own means:** an SMS's run by the
  receiver holding its broadcast open, then by an expedited job; long work
  by a foreground service with its progress notification; timers by
  periodic jobs persisted across restarts.
- **One channel** carries every call between Dart and Kotlin.
- **The host tells the app engine** when the background engine has written,
  so its screens refresh.
- **Windows over the screen,** the category list and the sticky note, are
  drawn with Android's own views, from what the prompt carries, so
  answering one needs no engine to start before it shows.
- **The host gives the database's path** in the app's own storage, so the
  storage adapter opens it with drift and its `sqlite3` package, and
  drift's Flutter package, which brings in the `path_provider` plugin to
  find that path, is not used.

It adds no dependency.

## Options considered

- **One Kotlin host using Android's own functions.** Chosen. One background
  path, whose timing can be measured and kept short for Q1 and Q9, and
  nothing to approve or keep up to date.
- **Flutter plugins from pub.dev for the same work:** another_telephony
  (MIT) for SMS, workmanager (MIT) for timers, flutter_local_notifications
  (BSD-3-Clause) for notifications and flutter_secure_storage
  (BSD-3-Clause) for the sign-in, as pub.dev showed them on 2026-12-05.
  Rejected: four dependencies to approve and keep up to date; plugins that
  run Dart in the background each start an engine of their own, with their
  own entry point and database connection, as flutter_local_notifications'
  page says of its buttons ("the plugin will start a separate Flutter
  Engine"), which makes Q1 and the screens' refresh harder to get right;
  the SMS plugin's last release was 20 months old; and the sticky note
  would still need Kotlin or another plugin.
- **The windows over the screen drawn by Flutter,** in a see-through
  screen of the app engine. Rejected: the app engine would have to start
  before the category list or the sticky note could show, which a prompt's
  answer shouldn't wait on.

## Consequences

- **More Kotlin to write,** tested on an emulator or a phone, since it needs
  Android.
- **One place to measure Q1 and Q9:** the host's start of the background
  engine.
- **Capture has one path,** in the background engine, whether or not the
  app is open.
- **The windows over the screen are Android views,** apart from the
  Flutter screens, so their look and words follow the UX design on their
  own.
- **The iPhone version needs a host of its own,** in Swift, behind the same
  channel.
