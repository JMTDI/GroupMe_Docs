# GroupMe_Docs

Unofficial API documentation for the **GroupMe Android app**, extracted by
static analysis of the decompiled APK. Built for people writing third-party
GroupMe clients who want to know exactly what the official app sends and
expects.

> **Current reference:** GroupMe Android **16.42.3**
> → [`GroupMe_16.42.3_API_Reference.md`](GroupMe_16.42.3_API_Reference.md)

*Not affiliated with GroupMe. Everything here was recovered from the public
APK; use at your own risk and respect the [GroupMe Terms of Service](https://groupme.com/en-US/terms).*

## What's in the reference

| | |
|---|---|
| **306 HTTP request classes** | Every first-party request in the app, cataloged from the Volley `BaseRequest` hierarchy plus call-site recovery |
| **13 appendix classes** | Non-request helper/notification models with no directly recoverable HTTP evidence |
| **All first-party hosts** | `api.groupme.com` (v3/v4/v1), legacy `v2.groupme.com`, staging `api.groupme-b.com`, image/video/document upload services, Bayeux/Faye realtime push, CDN/media hosts |
| **Non-Volley HTTP surfaces** | Direct OkHttp / `HttpURLConnection` / WebSocket paths that bypass the main catalog (uploaders, Faye client, sync adapters) |
| **Third-party services** | Analytics, crash reporting and other external hosts found in the dex, with the referencing code |
| **Request catalog by feature area** | Chats, groups, messages, reactions, polls, events, topics, gallery, join requests, bans, mutes, calls, Copilot, auth, upload, push — each with method, URL, headers, body fields (names, types, where values come from), and known response shapes |
| **Response formats & endpoint clarifications** | Hand-verified notes on response parsing, undocumented fields, client-side constants and fallbacks (mute durations, poll/event timing defaults, unread-count behavior, …) |

## How it was made

1. `GroupMe_16.42.3.apk` decompiled with **jadx** (Java sources) and **baksmali** (smali cross-checks).
2. A custom Python extractor walks every Volley `BaseRequest` subclass in the
   decompiled sources, recovering HTTP method, URL template, headers, and
   request-body fields (including field names only visible at call sites).
3. Response handling, constants, and fallbacks were then verified by hand
   against the decompiled code; the clarifications section records what is
   observed vs. inferred.

Nothing is captured from live traffic — everything is from the binary.

## Notes on accuracy

- URL templates use `{var}` placeholders for path/query segments recovered
  from call sites.
- Values the app computes client-side (defaults, clamps, forced constants)
  are called out explicitly, e.g. the DM-request unread badge forced to `1`
  and the local unread-count mechanism.
- Where the server contract can't be confirmed from the APK alone, the docs
  say so rather than guessing.

## Files

| File | Description |
|---|---|
| `GroupMe_16.42.3_API_Reference.md` | The full reference (start here) |
| `request_bodies_report.md` | Same document, alternate filename |

## Versioning

Each reference file is pinned to the APK version it was extracted from. When
a new GroupMe version is analyzed it will be added as a new
`GroupMe_<version>_API_Reference.md` so diffs between app versions stay
easy to spot.
