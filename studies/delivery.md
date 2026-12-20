[← Project overview](../README.md) · 03 / Release engineering

# The 16 bytes that test a 130 MiB download

The Android installer needs a single signed file. The website stores each release in smaller parts. I wanted a TV download manager to be able to pause and resume without knowing anything about that storage layout.

## The boundary case

Imagine a download stops eight bytes before the first 16 MiB boundary. The client asks for those eight bytes and the first eight bytes of the next part in one request. The positions below start at zero, and the end of an HTTP byte range is inclusive.

| Position | Byte offset |
| --- | ---: |
| Requested start | 16,777,208 |
| Last byte in the first part | 16,777,215 |
| First byte in the second part | 16,777,216 |
| Requested end | 16,777,223 |

The correct answer has **16 bytes**. An implementation can send the right length and still duplicate one byte or skip another. The verification client compared the returned bytes with the corresponding slice of the complete, verified file.

## What the delivery service does

1. Read the release manifest, validate part sizes and determine which parts intersect the request.
2. Read those parts sequentially, skip the leading bytes outside the requested range and stop after the requested length.
3. Return the correct length and range metadata so the client knows what it received. Cancel further reads when the client disconnects.

The Worker can start sending bytes without assembling the entire package in memory. The cost is more logic around offsets and cancellation. A tiny range near the end of a part may still require reading through earlier bytes of that part.

## Release checks

The October 6 release verification downloaded both public files and compared them with their expected SHA-256 digests. It checked the first 16 bytes, the cross-boundary range and the final 16 bytes in each edition.

| Edition | Full transfer size | Digest | Range comparisons | Previous release link |
| --- | ---: | --- | --- | --- |
| Phone and tablet | 136,664,686 bytes | Matched | 3 of 3 passed | Redirected to the phone update |
| Android TV | 136,614,582 bytes | Matched | 3 of 3 passed | Redirected to the TV update |

Both metadata-only requests reported the expected length. Separate release checks verified the application signatures. A matching digest tells me the downloaded bytes agree with the manifest. Android signing continuity addresses a different question about whether an installed copy can accept the update.

## The migration constraint

Direct releases signed with the same certificate can update one another. A store installation signed with a different certificate can require a reinstall, with possible loss of local data. The installation guidance called that out before users started the migration.

The next delivery check I would add is a resume attempt with a stale file validator after a release changes. It should never splice the beginning of one version onto the end of another.

[Verification record](../verification.md) · [Next study on download analytics →](measurement.md)
