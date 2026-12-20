[← Project overview](README.md)

# Verification record

This is a summary of the October 2026 release work. The records are first-party engineering observations. I kept raw logs, source files, payment identifiers, credentials and binaries out of this public repository.

## What ran

| Area | Environment | Observation | Limit |
| --- | --- | --- | --- |
| Subscription lifecycle, 4.1.16 | Stripe sandbox and isolated database | Checkout, webhook delivery, renewal, cancellation, refund revocation and device limits were exercised. | Sandbox transactions cannot establish live payment conversion. |
| [Checkout recovery](studies/checkout.md), 4.1.17 | Backend regression suite and Android unit tests | Release notes recorded 27 backend checks and three Android checkout tests passing. | These cover selected cases, with no claim of complete coverage. |
| Checkout retries, 4.1.17 | Live service, unpaid sessions | All ten immediate retries returned the original order and link. Switching plans replaced the prior unpaid session. | No real card charge. One sequential run. |
| Browser launch, 4.1.17 | Android emulator | Six launches retained the same checkout across reopens and restart. | Browser onboarding prevented full page verification in this run. |
| [Package delivery](studies/delivery.md), 4.1.17 | Public download service | Both full-file hashes matched, six byte ranges matched, both earlier links redirected and both file lengths matched. | The network paths sampled cannot represent every device or ISP. |
| [Download counting](studies/measurement.md) | Local SQLite concurrency test | Twenty attempts for one synthetic key produced one daily and one hourly increment. | This exercises duplicate handling, not sustained traffic capacity. |
| Reporting integration | Deployed service and Windows client | Protected report access worked. Excluded test events counted once per edition and stayed out of the dashboard. | Geographic accuracy depends on the network. |

## What I would check during a technical review

These are illustrative acceptance cases drawn from the Android test design. They are separate from the recorded runs above.

| Input or interruption | Expected decision |
| --- | --- |
| A connection fails while fetching another catalog page. | Keep earlier items and allow retry. |
| An overlapping page repeats its predecessor's last title. | Retain one copy and keep the new titles in order. |
| A subtitle names the wrong season. | Reject it before attempting timing adjustments. |
| A phone receives an update intended for the TV edition. | Refuse the mismatched release. |
| A user returns to an already finished purchase. | Recover the result without reopening a stale payment page. |

## Reading the numbers

The catalog fixture measures the behavior of a list merge. The checkout sample measures the time to receive and parse a service response. The download report measures deduplicated requests. None of these is a user count, revenue figure or service-level guarantee.

[Read the Android study](studies/android.md) · [Open the one-page brief](MADFLIX-brief.pdf)
