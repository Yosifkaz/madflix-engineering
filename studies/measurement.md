[← Project overview](../README.md) · 04 / Analytics and operations

# How many people downloaded the app?

The website could answer a narrower question reliably. How many download requests did visitors initiate through the official buttons, after combining likely retries?

## Choosing where to count

A cache hit can serve the package without running the application handler. During verification, a cached response still had earlier headers while an uncached request showed the new behavior. Counting only inside the file handler would miss activity.

I kept caching for the large packages. The website buttons now go through a small redirect that identifies the current edition and release, schedules the statistics write and sends the browser to the cached package. The file handler can also observe eligible requests that reach it. Both paths share the same deduplication rule.

| Measurement choice | What it buys | What it misses |
| --- | --- | --- |
| Count the download handoff | Works even when the next response is cached. | The visitor can cancel before transferring the file. |
| Combine retries within a UTC day | Resumes and repeated taps are less likely to inflate totals. | A shared network and identical browsers can combine two people. |
| Use approximate location | Supports country, region and city comparisons without GPS. | A VPN or mobile gateway can change the apparent city. |
| Write asynchronously | A database slowdown need not delay the download. | A failed write can undercount requests. |

## Keeping the report private

The service derives a short-lived, keyed value from network and browser information, the day and the release. The statistics database retains the opaque value for retry detection. A database trigger updates totals and clears the event's location fields within the same transaction. The database does not retain raw IP addresses or browser strings.

I used aggregate location reports because the operational question was where downloads originated. Reporting is restricted to a desktop client with read-only report access protected by the Windows account. The C# application shows daily trends and breakdowns by geography, edition and release, with an option to export a report.

## Testing concurrency

A separate read followed by an increment would let overlapping requests race. I used database uniqueness to decide which insert can update the totals.

| Check | Observed result |
| --- | --- |
| Local SQLite test with 20 insert attempts through eight workers for the same synthetic key | One daily start and one hourly start. |
| Separate synthetic TV key | The TV request counted independently. |
| Repeated live verification requests for both editions | One excluded test start per edition. Customer-facing totals excluded both. |
| Read the report without valid authorization | Access denied. |

**How I would use this report.** If TV starts fell sharply in one region, I would check the download path and compare usage of direct links before interpreting the change. Cached direct links and TV Downloader codes can bypass the website buttons. An installation count would require a separate measurement inside the app.

[Verification record →](../verification.md)
