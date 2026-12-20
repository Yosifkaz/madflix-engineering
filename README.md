![MADFLIX, an Android and TV engineering case study by Yosif Al-khazaali](visuals/cover.png)

# Shipping MADFLIX on Android and Android TV

**[Yosif Al-khazaali](https://github.com/Yosifkaz)** · Product owner and developer · [One-page project brief (PDF)](MADFLIX-brief.pdf)

I built MADFLIX for people who switch between watching on a phone, a tablet and a TV. I own the product decisions, test the releases and follow up when users tell me something is broken. Here’s how I handled four problems across Android releases **4.1.16 and 4.1.17** and the download reporting system I added afterward.

While testing the phone release, I found a subscription button that appeared to do nothing. I could open checkout once, but after I closed the browser, tapping the same plan again failed to reopen it. Even restarting the app didn't help.

## The fix that changed how I handle retries

I wanted a second tap to reopen the same purchase. That meant distinguishing three things that look similar on a phone screen. The browser can be closed, a payment can be pending, or a checkout session can be expired. Each calls for a different response.

I made a valid, unfinished checkout reusable across app restarts. When the saved link expires, the same tap can request a fresh one. The backend still decides whether a payment grants access.

| What I checked | Result |
| --- | --- |
| Ten immediate requests for the same plan | All ten returned the original unpaid checkout session. |
| Six browser launches on an Android emulator | The same link reopened, including after a forced restart. |
| A change from monthly to annual | The previous unpaid session expired and the new selection reopened successfully. |

[Read the checkout investigation and see the measured timings →](studies/checkout.md)

## Three more engineering decisions

| Problem | Decision | Evidence |
| --- | --- | --- |
| A TV box can identify itself as a touch device. | Give the TV edition an explicit navigation mode. | [Device behavior, pagination and subtitle matching](studies/android.md) |
| A download can resume halfway through a stored file. | Serve one continuous byte range across multiple parts. | [The 16-byte test at a storage boundary](studies/delivery.md) |
| A cached file can bypass analytics. | Count the website handoff and deduplicate retries. | [Twenty concurrent attempts, one recorded start](studies/measurement.md) |

## How the pieces fit

![System overview showing the Android clients, billing service, distribution path and private reporting](visuals/system.png)

| Area | Tools and responsibilities |
| --- | --- |
| Android | Kotlin, Jetpack Compose, Media3, WorkManager, Android Custom Tabs |
| Services | Cloudflare Workers, D1, Stripe Checkout, webhooks and subscription state |
| Delivery | Cloudflare Pages, signed releases, HTTP range requests and SHA-256 verification |
| Operations | C# desktop reporting, Windows account protection and aggregate download analytics |

[Review the verification record](verification.md) for test environments, limits and what I would measure next.

This is a public engineering write-up. The source, release binaries, production configuration and customer records remain private. All illustrations were created for this case study.
