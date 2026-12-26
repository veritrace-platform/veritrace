# ADR-0025: Door state and the recent trend in excursion warnings

- **Status:** Accepted
- **Date:** 2026-12-26
- **Amends:** [ADR-0023](0023-predictive-excursion-warnings.md)

## Context

The first evaluation of the excursion warnings ([ADR-0023](0023-predictive-excursion-warnings.md)) replayed three
synthetic journeys: 90 episodes, 40 hours, 55 breaches. It showed two weaknesses:

- **Door openings caused most false alarms.** 26 of the 29 warnings that came to nothing were raised while a door was
  open for loading. To the temperature sensor, an open door looks like a failing reefer, until it is closed again. The
  forecast cannot tell the two apart from temperatures alone.
- **The predicted excursion time was late by 151 seconds on average.** When a load starts to warm, the 2-minute window
  still holds mostly steady readings. They flatten the fitted line, and a flat line reaches the bound late.

Refrigerated trucks commonly have a door contact, and many trackers report it next to the temperature.

## Decision

- **Devices may report the door.** The payload of a reading has an optional boolean `door_open`. It is stored with the
  reading and is `null` for devices without a door sensor, whose warnings work as before.
- **An open door shortens the horizon from 10 minutes to 1 minute.** When a reading of the last 2 minutes reports the
  door open and the temperature rises, a warning is raised only if the bound is at most a minute away. A door that is
  closed in time no longer warns; a door that is left open still does, early enough to close it.
- **The warning says why.** It records `door_open`, so that the applications can say "close the door" instead of
  "check the reefer".
- **The excursion time comes from the recent trend:** the line through the readings of the last minute, where it is
  steep enough and reaches the bound sooner than the line through the whole window. Whether to warn is still decided
  on the 2-minute window, whose significance test keeps noise from raising warnings.

## Result

The same journeys through the whole pipeline (MQTT, Kafka, detector), before and after:

| | ADR-0023 | Recent trend, no door sensor | Recent trend and door sensor |
| --- | --- | --- | --- |
| Warnings issued | 75 | 75 | 60 |
| Precision | 61.3 % | 61.3 % | **76.7 %** |
| Recall | 83.6 % | 83.6 % | 83.6 % |
| Median lead time | 180 s | 173 s | 173 s |
| Mean error of the excursion time | 151 s | **28 s** | **28 s** |
| False alarms from door openings | 26 | 26 | 12 |

The 9 breaches without a warning are sudden failures in both cases. In the 12 door openings that still warn, the
temperature came within a minute of the bound before the door was closed.

A second generator, in which the load follows Newton's law of cooling instead of straight lines, guards against tuning
to the first one. Over 10 seeds it gives the same picture: with the door sensor precision rises from 63.7 % to 71.0 %
at an unchanged recall of 76.4 %, and the mean error is about 70 s. The tests of the forecast package hold both
generators to minimum values.

## Alternatives considered

- **No warning while the door is open:** removes every false alarm of this kind, but also every warning about a door
  that was left open, a cause of breaches that the driver can remove at once.
- **A shorter window for everything:** would follow a starting rise as quickly, but the slope of a shorter
  line is noisier, and that noise would then decide whether to warn.
- **A curve instead of a line** (quadratic or exponential): follows the bend of a starting rise, but extrapolating a
  curve fitted to two minutes of noisy readings is unstable.
- **Inferring the door from the temperature:** the shapes of a door opening and of a failing reefer overlap in the
  first minutes, which are the ones that matter.

## Consequences

- Fleets with door sensors get about half as many false alarms. Others lose nothing.
- Two warnings about the same temperatures can differ between a truck with and one without a door sensor. The
  recorded `door_open` explains the difference.
- A sudden failure still becomes a breach without a warning. No trend precedes it.
- A sensor stuck at "open" would hold back early warnings of a failing reefer until a minute before the bound. The
  breach rule does not depend on the door.
