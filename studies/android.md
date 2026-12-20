[← Project overview](../README.md) · 02 / Android clients

# A TV box that thinks it is a phone

A TV user can see a button perfectly and still have no way to press it. Reports about missing navigation and inaccessible player controls led me to treat remote navigation as a separate input problem.

## Choosing the layout

Some boxes report device capabilities that suggest touch input. Relying entirely on those signals could put mobile navigation on a living-room screen. I made the dedicated TV build select the TV experience explicitly. The phone and tablet experience keeps its bottom navigation. Both use Kotlin and Jetpack Compose.

| Decision | Phone and tablet | Dedicated TV edition |
| --- | --- | --- |
| Primary navigation | Bottom edge, close to the thumb | Left rail with directional navigation |
| Selecting a control | Tap the target directly | Move focus, check the highlight, then confirm |
| Checking a subtitle adjustment | Keep the video visible while changing timing | Keep the video visible and the selected control identifiable |

That choice puts a responsibility on release engineering. The update system must preserve the installed edition. A newer phone package is still the wrong update for a TV.

I used emulator checks for navigation and billing in the direct release. My physical-device acceptance test would start with a remote alone, open the player, change a server, select subtitles, adjust timing and return to playback. Every step needs an obvious focus target, including the step back out of a menu. A successful emulator run cannot establish that every vendor remote sends the same inputs.

## When the end of the list is a network error

A catalog stopped growing as users scrolled. Two separate problems could produce that symptom. A client could discard later results after a device-specific limit, or a failed page request could look like the end of the collection.

The merge policy keeps distinct titles across pages. The loading policy distinguishes a retryable failure from a valid empty result. I wanted the same behavior for English, Arabic and Arabic-dubbed Turkish collections.

| Regression fixture | Expected behavior |
| --- | --- |
| 70 pages with 24 new items each, plus a repeated item at each join | Retain 1,680 distinct items, including the final one. |
| Empty result after a network or parsing failure | Allow another attempt. |
| Successful empty page at the end of a collection | Stop requesting subsequent pages. |

The figures describe synthetic inputs. Keeping more results in memory has a cost on smaller TV boxes. Before increasing prefetch, I would profile memory during a long browse, then start playback and check how much memory the player can still use.

## A subtitle can be on time and still be wrong

For season 1, episode 1, a subtitle for episode 10 may look like a close text match. Changing its timing will never fix it. The matching tests reject an explicit season or episode conflict before ranking alternatives. They also cover regional language labels such as Brazilian Portuguese.

The distinction helps triage a report of “bad subtitles.” I first check whether the track belongs to the right episode, then check the requested language, and only then investigate a constant offset or drift over time.

[Verification record](../verification.md) · [Next study on delivery →](delivery.md)
