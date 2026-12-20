[← Project overview](../README.md) · 01 / Checkout recovery

# What should happen on the second tap?

I closed the browser before paying, returned to the subscription screen and found that selecting the same plan did nothing. Restarting the app didn't help. Testing only the first tap had missed the failure.

I used one acceptance criterion for the fix. **A customer who has yet to pay should be able to return to the same valid checkout in one tap, even after the Android process dies.**

## Separating the browser from the purchase

The previous flow restricted repeated attempts. A server request limit also made rapid retries fragile. Shortening the delay alone would still have tied every reopen to another network request.

I split the decision between the app and the service. The app can remember where to continue. The service checks ownership, payment status and entitlement. Closing the browser gives the app no reliable evidence about the outcome of a payment.

| Situation | Behavior | Reason |
| --- | --- | --- |
| Same plan, usable saved link | Reopen in a Custom Tab. | Avoid another round trip to create checkout. |
| Link close to expiry or unusable | Refresh during the same action. | A link can expire between the tap and browser navigation. |
| Different plan, prior order still unpaid | Replace only the caller's eligible unpaid session. | Keep the displayed plan and the session in agreement. |
| Payment already in progress or completed | Preserve the purchase recovery path. | A lost return to the app must not cost the buyer access. |
| Saved destination fails validation | Refuse to launch it. | A locally saved address still needs validation. |

The trade-off is more state on the device. That makes restart recovery possible, but it introduces stale links. I kept the right to reopen a page separate from the right to remove ads.

## A measured retry sequence

![One initial request took 1,114 ms. Ten same-plan server retries took between 229 and 307 ms.](../visuals/retries.png)

On October 6, 2026, a verification client issued an initial checkout request followed by ten sequential retries for the same plan. The client timed each HTTP request through reading the JSON response. It compared both the order identifier and the checkout URL on each retry.

| Sample | Round-trip time in milliseconds |
| --- | --- |
| Initial request | 1,114 |
| Retries, in order | 297, 307, 293, 264, 257, 272, 267, 235, 248, 229 |
| Median of the ten retries | 265.5 |

Every retry returned the original session. A separate plan-change check confirmed that the replaced unpaid checkout expired.

The strongest result is **session identity**. The first observation is a sample of one. It cannot establish a speedup. These requests deliberately exercised the backend. The local reuse path can skip that request altogether. Neither measurement covers the time for Stripe's page to become interactive.

## Checking the other half

The Android emulator launched the browser six times and retained the same link across a force-stop and restart. Chrome paused at its first-run screen, so that run verified navigation only. No live payment was attempted. Separate sandbox checks covered renewals, cancellation, refunds and access on multiple devices.

My next test would interrupt the network just after payment, deliver the same webhook twice and then reopen the app. The expected outcome is one active subscription with the original device allowance and a clear recovery message while the app waits.

[Verification record](../verification.md) · [Next study on Android behavior →](android.md)
