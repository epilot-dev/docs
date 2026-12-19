---
sidebar_position: 4.5
title: Event Debounce
description: "Debounce publishes an event with an entity trigger once per burst of changes to an entity, with the latest data, instead of once per change."
---

# Event Debounce

Debounce makes an event with an entity trigger wait until the entity stops changing, then publishes the event **once, with the latest data**. It works for [core events](./core-events.md) and [custom events](./custom-events.md), and you switch it on per event for your organization.

## Why debounce

One business change is often written as several entity updates. A journey automation that maps a customer's email address, phone number and landline in three separate entity mapping actions updates the contact three times, about 1.5 seconds apart. An event that watches these attributes matches every one of those updates and is published three times:

- Every consumer (a webhook, an Automation Flow, an ERP through the [Integration Toolkit](/docs/integrations/integration-toolkit/overview)) receives three events for one change.
- The first two events carry an incomplete state: the new email address with the old phone number, then the new phone number with the old landline.

With debounce, the event waits until the third update has settled and is published once, carrying all three new values.

## How it works

The first matching change to an entity starts a **burst**. Every further matching change to the same entity joins the burst and restarts the quiet period. The event is published when one of these happens first:

| `fired_by` | When |
|---|---|
| `quiet_period` | No matching change arrived for the quiet period (`quiet_period_seconds`) after the last one. |
| `max_wait` | The maximum wait (`max_wait_seconds`) has passed since the first change of the burst. An entity that keeps changing cannot hold the event back indefinitely. |
| `automations_finished` | With [`wait_for_automations`](#wait-for-automations), the automation runs that made the burst's changes have all finished, and the quiet period has passed. |
| `settings_changed` | The event's debounce setting was changed while the burst was waiting and published it at once: debounce was turned off, or the new setting published it earlier than the previous setting would have. See [Changing the setting](#changing-the-setting). |

A burst belongs to one event and one entity: the entity that triggers the event, the root of its entity graph. Changes to different entities debounce independently, and so do different events watching the same entity. Only changes that match the event's trigger join a burst: the watched attributes, attribute values and purposes still apply to every change. An attribute value filter matches the value a change sets.

For a quiet period of 10 seconds, the example above plays out as follows:

| Time | What happens |
|---|---|
| 0 s | The automation updates `email`. A burst starts and the event is due at 10 s. |
| 1.5 s | The automation updates `phone`. The event is now due at 11.5 s. |
| 3 s | The automation updates the landline. The event is now due at 13 s. |
| 13 s | The quiet period has passed. The event is published once, with `_debounce.changes: 3`. |

### What the published event carries

The event carries what it would carry for the **last** change of the burst, with the entity graph loaded when the event is published, so every node holds the latest data. Two fields differ from an event published immediately:

- `operation` is `createEntity` when the burst began with the creation of the entity, even if updates followed. Consumers that react to new entities never miss one. Otherwise it is the operation of the last change.
- `_event_time` is the time the event is published, not the time of a change. The change times are in [`_debounce`](#the-_debounce-metadata).

The [automation chain](/docs/automation/event-catalog-trigger#loop-prevention) of the event combines the chains of all changes in the burst, so loop prevention keeps working when several automations changed the entity.

### Wait for automations

A quiet period is an estimate of how long the changes of one business change take. An automation with slow actions in between, such as a webhook call before the next entity mapping, can exceed it, and the event is then published before the automation has finished.

With `wait_for_automations: true`, the burst also stays open while the automation runs that made its changes are in progress. Entity changes reach the event catalog seconds after they are written, so a run can finish before its last changes arrive. Once the last of the runs has finished, the quiet period therefore counts from at least 30 seconds after its end, or from later when its changes took longer to arrive. The event is published no sooner than 30 seconds plus the quiet period after the last run finished. A run counts as finished when it succeeds, fails, is cancelled or is paused, for example to wait for a manual task or a schedule. A change the run makes after such a pause starts a new burst. The maximum wait still applies, so a long-running automation cannot hold the event back beyond it.

Changes made outside an automation, such as edits in epilot 360 or calls to the Entity API, use the quiet period only.

## Configure debounce

Debounce can be set on any event with an entity trigger (`entity_operation`) that can fire, built-in or custom: the trigger has to list at least one entity schema and at least one operation. It is part of the organization's activation settings of the event, next to `enabled` and `auto_trigger`, so it can be changed on a published custom event as well.

On a custom event, debounce can only be set or removed while the event is **published**. A draft or a deprecated custom event answers `409 Conflict`, also to `"debounce": null`. Publish the draft first, then set debounce.

### In epilot 360

Open **Event Catalog**, open the event, and set up debounce in the **Trigger** card: the quiet period, the maximum wait, and whether to wait for the automations that caused the changes.

### With the API

Set `debounce` with `PATCH /v1/events/{event_name}`:

```bash
curl -X PATCH https://event-catalog.sls.epilot.io/v1/events/CustomerDetailsUpdated \
  -H "Authorization: Bearer $EPILOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "debounce": {
      "quiet_period_seconds": 10,
      "max_wait_seconds": 60,
      "wait_for_automations": true
    }
  }'
```

| Field | Required | Values | Default | Meaning |
|---|---|---|---|---|
| `quiet_period_seconds` | Yes | 1–900 | | Publish this long after the last matching change. |
| `max_wait_seconds` | No | 1–3600, at least `quiet_period_seconds` | 5 × `quiet_period_seconds`, at most 900 | Publish at the latest this long after the first change of the burst. |
| `wait_for_automations` | No | `true` / `false` | `false` | Also wait for the automation runs that made the changes. See [Wait for automations](#wait-for-automations). |

The `debounce` object is set as a whole: fields you leave out take their defaults. Reading the event (`GET /v1/events/{event_name}`) returns the stored object with `max_wait_seconds` filled in. For a quiet period of 10 seconds, the default maximum wait is 50 seconds; from a quiet period of 180 seconds on, it is 900 seconds.

To switch debounce off, set it to `null`:

```json
{ "debounce": null }
```

`null` is accepted on every event, so debounce can always be switched off. A `debounce` object is rejected with `400` and an `issues` list (`path` and `message` per rejected value) when:

- the event has no entity trigger (the issue is on `debounce`),
- its entity trigger lists no entity schema or no operation, so it can never fire (the issue is on `entity_operation.schema` or `entity_operation.operation`),
- a value is outside its range, or `max_wait_seconds` is shorter than `quiet_period_seconds` (the issue is on the field, for example `debounce.quiet_period_seconds`).

```json
{
  "status": 400,
  "error": "Invalid debounce setting: entity_operation.schema is empty, so the trigger never fires: debounce needs at least one entity schema; entity_operation.operation is empty, so the trigger never fires: debounce needs at least one operation",
  "issues": [
    {
      "path": "entity_operation.schema",
      "message": "is empty, so the trigger never fires: debounce needs at least one entity schema"
    },
    {
      "path": "entity_operation.operation",
      "message": "is empty, so the trigger never fires: debounce needs at least one operation"
    }
  ]
}
```

### Changing the setting

A changed debounce setting applies to the bursts that are already waiting, at once:

- Turning debounce off publishes every waiting burst now, as one event.
- A shorter quiet period or maximum wait publishes a burst as soon as it has passed. The maximum wait still counts from the first change of the burst.
- A longer quiet period or maximum wait makes a burst wait longer.
- Switching `wait_for_automations` off stops waiting for running automations.

Every burst published because debounce was turned off carries `_debounce.fired_by: settings_changed`. After any other change, a burst that the change publishes right away, earlier than the previous setting would have, carries `settings_changed`. A burst that was due anyway keeps the reason that made it due (`quiet_period`, `max_wait` or `automations_finished`), and so does a burst published later by the new setting.

## The `_debounce` metadata

A debounced event carries a `_debounce` object next to the [common event fields](./core-events.md#common-event-fields). Events published immediately do not have it, so its presence tells a consumer that the event merged a burst of changes.

```json
{
  "_org_id": "739224",
  "_event_time": "2026-12-10T20:36:03.312Z",
  "_event_id": "01JEX4M2Q8R7T6Y5W4V3N2S1A0",
  "_event_name": "CustomerDetailsUpdated",
  "_event_version": "1.1",
  "_event_source": "entity",
  "_debounce": {
    "changes": 3,
    "first_change_at": "2026-12-10T20:35:50.239Z",
    "last_change_at": "2026-12-10T20:35:53.271Z",
    "fired_by": "quiet_period"
  },
  "operation": "updateEntity",
  "...": "..."
}
```

| Field | Meaning |
|---|---|
| `changes` | Number of matching changes merged into this event. |
| `first_change_at` | Time of the first change of the burst (ISO 8601). |
| `last_change_at` | Time of the last change of the burst (ISO 8601). |
| `fired_by` | Why the event was published: `quiet_period`, `max_wait`, `automations_finished` or `settings_changed`. See [How it works](#how-it-works). |

## Things to know

- **Only automatic entity triggers are debounced.** The **Trigger Event** action of an automation and explicit triggers through `POST /v1/events/{event_name}:trigger` publish immediately, also for an event that has debounce set. They do not affect a pending debounced event, so both are published.
- **Events arrive later.** A debounced event is published at the earliest a quiet period after the last change, and at the latest a maximum wait after the first one. Choose the shortest times that cover your bursts when consumers need the change quickly.
- **A failed publication can delay the event beyond the maximum wait.** When publishing a debounced event fails, for example because its entity graph cannot be loaded, it is retried for up to about 15 minutes. The event then arrives later than the maximum wait. Further changes to the entity in that time wait for it and are published right after it as the next event, with their own `first_change_at`.
- **Intermediate states are not published.** A consumer receives the state at the end of the burst only. Do not debounce an event whose consumers need every single change, for example to keep an audit trail.
- **A change that arrives while the event is being published is not lost.** It starts the next burst, which can produce one more event than the burst strictly needed.
- **The entity is checked when the event is due.** When the entity is deleted, is still in the trash, or can no longer be loaded at the time the event is due, no event is published for the burst. When the entity was moved to the trash during the burst and restored before the event is due, the event is published as usual, with the entity's data at that time.
- **Attribute values are checked again when the event is due.** For an event whose trigger filters attribute values, the burst is published when one of its changes matched through a watched attribute without a value filter, or when an attribute one of its changes set to an allowed value still holds an allowed value. Otherwise nothing is published, so a value that is set and reset within the quiet period produces no event.
- **Settings are read when the event is due.** When the event is disabled or its automatic trigger is switched off during a burst, the pending event is dropped.
- **A changed debounce setting applies to waiting bursts at once.** Turning debounce off publishes every waiting burst now as one event, with `fired_by: settings_changed`. See [Changing the setting](#changing-the-setting).
