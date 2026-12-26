# ADR-0026: Durable ingest subscription

- **Status:** Accepted
- **Date:** 2026-12-26
- **Amends:** [ADR-0011](0011-messaging-topology.md)

## Context

[ADR-0011](0011-messaging-topology.md) reads device telemetry through an MQTT shared subscription, so that several
ingest instances can split the load. Ingestion was meant to lose nothing across restarts: the broker keeps the session
of the ingest service and redelivers what the service has not acknowledged.

That holds when the ingest service restarts, but not when the broker does. Mosquitto stores the persistent sessions
with their ordinary subscriptions, but not their shared ones. After a broker restart it accepts and acknowledges
readings while nobody is subscribed, and drops them, until the ingest service has connected again. The MQTT client
waited 10 seconds between connection attempts, so about 10 seconds of readings of every vehicle were lost. A device
cannot notice: with QoS 1 the broker has acknowledged the reading.

One ingest instance is enough for the target load: it handled 3 000 readings per second on a workstation.

## Decision

- The ingest service subscribes to `veritrace/v1/devices/+/telemetry` with an **ordinary subscription** in its
  persistent session. The broker stores that subscription and queues readings for it while the service is away,
  whichever of the two restarted.
- The broker stores its sessions every 10 seconds (`autosave_interval 10`) in addition to when it exits, so a crash
  keeps the subscription too. Its default is 30 minutes.
- The MQTT client reconnects after 0.1 to 0.5 seconds, backing off to 5 seconds.
- Running **several ingest instances** stays possible: `MQTT_SHARED_SUBSCRIPTION=true` makes an instance join the
  shared subscription, and it accepts the loss described above. A session that changes its kind drops the other
  subscription.

## Alternatives considered

- **A shared subscription and only a faster reconnect:** makes the gap shorter, not zero, and a deployment that starts
  the broker before the ingest service would still lose readings.
- **Every instance with an ordinary subscription:** loses nothing, but every instance would forward every reading.
  Duplicates are stored once, so this is a way to run a hot standby, not to spread the load.
- **Another broker (EMQX, HiveMQ, VerneMQ):** they store shared subscriptions, at the price of a heavier component than
  the platform needs.

## Consequences

- No reading that the broker has acknowledged is lost when the broker or the ingest service restarts, which an
  integration test checks for both.
- A crash of the broker can still lose readings that it acknowledged within the last seconds and had not yet delivered.
  While the ingest service is connected, readings are delivered within milliseconds.
- Scaling ingestion out is a configuration change with a documented trade-off instead of the default.
