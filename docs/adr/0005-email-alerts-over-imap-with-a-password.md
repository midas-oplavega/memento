# 5. Email alerts over IMAP, with a password

- **Status:** accepted
- **Date:** 2026-12-06
- **Supersedes:** none

## Context

A user can connect their mailbox and have payments recorded from the email
alerts of supported banks (F2), within the hour (Q2), at under 2% of the
battery a day (Q9). The local-only build talks to no server but the
mailbox's (Q5), only Memento can read the sign-in (Q6), and an email that
claims to come from a bank but wasn't sent by it is never recorded (B12).

The [brief](../product/brief.md#constraints) records that reading Gmail
through Google's sign-in needs Google's verification for a public release,
and perhaps a yearly security assessment, while IMAP with an app password
needs neither; that Google discourages app passwords and revokes them when
the account's password changes; and that Outlook.com asks for OAuth2 for
IMAP.

## Decision

- **Memento reads mail over IMAP with TLS from the first byte,** never
  upgraded from plain text, signed in with a password the user gives it,
  such as a Gmail app password. It signs in through no
  Google or Microsoft service, which would mean talking to a server besides
  the mailbox's, against Q5. So Outlook.com is not read.
- **The background engine fetches on a timer,** about every 30 minutes when
  a network is there, and when Memento opens. It holds no connection open.
- **Each fetch reads only what is new,** since the last message read, from
  the senders the bank parsers know.
- **The sender is checked** from the authentication result the mailbox's
  provider recorded in the message: the email is trusted as an alert only
  when it passes for the bank's domain (B12). Only the
  `Authentication-Results` field that carries the provider's own
  identifier is read: a sender can write such a field into its message,
  and a reader interprets one only when its identifier is one it trusts
  ([RFC 8601](https://www.rfc-editor.org/rfc/rfc8601), sections 2.5, 4.1 and 5,
  read on 2026-12-06). B12's test includes an email carrying a forged
  field that says it passed.

The IMAP library is chosen by the change that builds F2, as a dependency on
the owner's word.

## Options considered

- **IMAP with a password, fetched on a timer.** Chosen. No server but the
  mailbox's, no verification by Google, and a short run every half hour.
- **IMAP with a connection held open (IDLE).** Rejected: it needs a service
  running in the foreground, with its standing notification, and the
  battery that costs, for a freshness Q2 doesn't ask.
- **Google's or Microsoft's sign-in (OAuth), or the Gmail API.** Rejected:
  a second server, against Q5, and Google's verification for a public
  release.

## Consequences

- **Outlook.com, and mailboxes that allow no password for IMAP, can't be
  connected.** Reading them is a change that revisits Q5.
- **If Google withdraws app passwords** (the brief's fourth risk), reading
  Gmail needs a new decision, which revisits Q5.
- **A mailbox whose provider records no authentication result** gives no
  trusted alerts.
- **Q2 rests on Android running the timer.** Doze and app standby can put it
  off; Memento opening fetches as well.
