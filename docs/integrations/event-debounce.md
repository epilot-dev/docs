---
sidebar_position: 4.5
title: Bundle rapid entity changes (debounce)
sidebar_label: Event Debounce
description: "Configure Bundle rapid changes in epilot 360 or set debounce through the Event Catalog API. Check what triggered publication in Event History."
---

# Bundle rapid entity changes (debounce)

Use **Bundle rapid changes** to send one event with the latest data when several updates belong to the same business change. The Event Catalog API calls this setting `debounce`.

For example, a journey automation updates a contact's email address, phone number and salutation in three steps. Without bundling, a webhook subscribed to `CustomerDetailsUpdated` receives three events. If the updates arrive within three seconds and you set a 10-second quiet period, the webhook receives one event with all three new values.

Leave bundling off if consumers need every intermediate state, for example for an audit trail.

## Configure bundling in epilot 360

You can bundle automatic entity changes for a [core event](./core-events.md) or a published [custom event](./custom-events.md). The setting applies to that event in your organization.

1. Open **Event Catalog**, select the event and go to **Details → Trigger**.
2. Make sure the event and **System trigger** are on.
3. Turn on **Bundle rapid changes**. This immediately sets **Quiet period** to 10 seconds and **Maximum wait** to 50 seconds. **Wait for running automations** is off.
4. To change these settings, enter whole seconds or minutes, choose whether to [wait for automations](#wait-for-automations) and select **Save**.

To verify the result, open **Event History**. After the three contact updates, look for **3 changes bundled**. Expand the row to see when the first and last changes arrived and why the event fired.

## When does the event fire?

A **burst** is a group of matching changes to the same entity. Event Catalog tracks each triggering entity and event separately. Only changes that match the trigger's operations, attributes, values and purposes count.

- The **quiet period** is how long to wait after the last matching change. Each new match restarts it.
- The **maximum wait** limits how long the burst stays open. It starts with the first match and never restarts within the burst.

With the default settings in epilot 360, the first timer to expire triggers publication. Here’s how the contact example works.

| Elapsed time | What Event Catalog receives | Event due |
|---|---|---|
| 0 s | New email address | 10 s |
| 1.5 s | New phone number | 11.5 s |
| 3 s | New salutation | 13 s |

If updates keep arriving every few seconds, the maximum wait takes precedence. A change at 49 seconds still leaves the event due at 50 seconds.

### Wait for automations

Turn on **Wait for running automations** if a slow action, such as a webhook call between updates, can take longer than the quiet period.

Event Catalog waits for the automation runs that made the changes. A run can finish before its updates arrive, so the quiet period starts at least 30 seconds after the last run ends. Longer delivery delays can extend this interval. With a 10-second quiet period, allow at least 40 seconds after the run ends. **The maximum wait still takes precedence**, even while the automation is running.

A run counts as finished on its first success, failure, cancellation or pause. If it resumes, further changes can join a burst that's still open or start a new one. They don't make Event Catalog wait for that run again.

One automation run can hold up to 1,000 bursts. Additional bursts don't wait for that run.

## Configure bundling with the API

Use an [access token](/docs/auth/access-tokens) with `event_catalog:manage` to change settings and `event_catalog:view_definitions` to read them. This [Event Catalog API](/api/event-catalog) request applies the same settings as the example above.

```bash
curl -X PATCH https://event-catalog.sls.epilot.io/v1/events/CustomerDetailsUpdated \
  -H "Authorization: Bearer $EPILOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "debounce": {
      "quiet_period_seconds": 10,
      "max_wait_seconds": 50,
      "wait_for_automations": false
    }
  }'
```

| Field | Accepted values | If omitted |
|---|---|---|
| `quiet_period_seconds` | 1–900 whole seconds | Required |
| `max_wait_seconds` | 1–3600 whole seconds, at least the quiet period | Five times the quiet period, capped at 900 seconds |
| `wait_for_automations` | `true` or `false` | `false` |

Omit `debounce` from a PATCH to keep the current setting. Supplying an object replaces the entire setting, so omitted fields revert to their defaults. Read it back with `GET /v1/events/{event_name}` to see the resolved defaults.

To turn bundling off, send this PATCH body.

```json
{ "debounce": null }
```

### What happens to pending events?

Turning off **Bundle rapid changes** releases each pending burst immediately as one event. Changing either timer moves the deadline earlier or later, measured from the same first and last changes. Turning off **Wait for running automations** stops waiting for those runs.

### Why did the API reject the change?

- **400 Bad Request** — To enable bundling, `entity_operation` must list at least one schema and one operation. Check `issues` for invalid fields. For example, a maximum wait shorter than a 10-second quiet period produces this issue.

  ```json
  {
    "path": "debounce.max_wait_seconds",
    "message": "must be at least quiet_period_seconds (10)"
  }
  ```

- **409 Conflict** — For a custom event, publish the draft first. Draft and deprecated events reject changes to bundling, including `null`. If someone published a new version while you were editing, read the current version and check its trigger before retrying.

## Read the published event

Event Catalog loads the latest entity data when it publishes. The `operation` field identifies the last matching operation. If the burst began with `createEntity`, it stays `createEntity`. For [loop prevention](/docs/automation/event-catalog-trigger#loop-prevention), the event combines the contributing automation chains, up to 100 distinct flow IDs.

An event carries `_debounce` only when a bundled entity trigger publishes it. The field is present even if just one change matched. Here's an excerpt from the contact example.

```json
{
  "_event_name": "CustomerDetailsUpdated",
  "_event_time": "2026-12-30T12:00:13.000Z",
  "_debounce": {
    "changes": 3,
    "first_change_at": "2026-12-30T12:00:00.000Z",
    "last_change_at": "2026-12-30T12:00:03.000Z",
    "fired_by": "quiet_period"
  }
}
```

`changes` counts matching entity changes. `first_change_at` and `last_change_at` record when Event Catalog **received** them. The entity writes may have happened earlier. `_event_time` records publication.

| `fired_by` | Why the event fired |
|---|---|
| `quiet_period` | The quiet period passed after the last matching change. |
| `max_wait` | The maximum wait expired, even if changes were still arriving or automations were running. |
| `automations_finished` | The contributing automations finished and the quiet period after the delivery delay passed. |
| `settings_changed` | Turning off bundling released the burst, or another settings change made it fire immediately ahead of schedule. |

## Troubleshooting

### Why did I receive two events?

The **Trigger Event** action and `POST /v1/events/{event_name}:trigger` publish immediately and leave a pending burst untouched. A matching change that arrives during or after publication starts the next burst.

### Why was the event delayed?

A failed publication can delay this event and later bursts beyond the maximum wait. Event Catalog retries for up to about 15 minutes. Later bursts keep their own timers.

For up to five minutes after you first enable automation waiting, Event Catalog can miss a run's completion and wait until the maximum wait.

### Why was no event published?

Check these conditions at the time the event was due.

- **Event and system trigger** — Both must be on. Switching either off temporarily and back on before the event is due preserves the pending burst.
- **Triggering entity** — A deleted, missing or trashed entity prevents publication. Restoring it before the event is due allows publication.
- **Value filters** — If all matches depended on value filters, at least one matching attribute must still hold an allowed value. Setting and then resetting a value can suppress the event. A match on a watched attribute without a value filter is sufficient on its own.
