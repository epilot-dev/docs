---
title: Consent
sidebar_position: 2
description: "How epilot stores a contact's consents: consent definitions and their versions, the consent attribute on the contact, and how to write consents through the Entity API and CSV import."
---

# Consent

[[Consent API](/api/consent)]
[[Entity API](/api/entity)]
[[SDK](/docs/sdk/clients/consent)]

A **consent definition** describes one consent your organization collects: a topic on a channel, for example "PV newsletter" by email. Each published definition has an attribute on the contact that holds the contact's current answer. You read and write that answer like any other attribute.

| | What it is | API |
|---|---|---|
| **Definition** | Topic, channel, name, legal text and double opt-in settings | [Consent API](/api/consent) |
| **Version** | A published wording of a definition. Never changes | [Consent API](/api/consent) |
| **Value** | A contact's current answer | [Entity API](/api/entity), attribute `consent_<topic>_<channel>` |
| **Change** | An entry in the audit trail, recorded for every changed answer | [Consent API](/api/consent), read-only |

## Definitions and the built-in consents

Every contact has four built-in consent attributes: `consent_email_marketing`, `consent_sms_marketing`, `consent_phone_call` and `consent_print_marketing`. Which model they follow depends on the organization:

- **Organizations that existed before consent definitions were released** keep the [event-based model](#event-based-consents) for these four. Their integrations keep working without changes.
- **Organizations created after the release** start with a published definition for each of the four, so they are written as described on this page. Their topic is "Marketing", and the attributes keep the names above. epilot sets them up within a few minutes after the organization is created.

Definitions you create yourself follow this page in every organization.

To tell the two apart, read the contact schema: a consent attribute that belongs to a definition has a `definition_id`.

```json title="Attribute in the contact schema"
{
  "type": "consent",
  "name": "consent_pv_newsletter_email",
  "label": "PV newsletter (Email)",
  "definition_id": "5c1f0a46-4fb4-4e0e-9e9f-3b3f2c1d7a10",
  "protected": true
}
```

epilot creates this attribute when the definition is first published. Don't add, rename or remove it yourself.

## The consent value

```json title="GET /v1/entity/contact/{id}"
{
  "consent_pv_newsletter_email": {
    "status": "active",
    "definition_id": "5c1f0a46-4fb4-4e0e-9e9f-3b3f2c1d7a10",
    "definition_version": 3,
    "source": "journey",
    "source_id": "0e4f2a26-14f0-4ada-9294-a7d7a0b9b214",
    "identifier": "jane.doe@example.com",
    "updated_at": "2027-01-20T10:00:00.000Z"
  }
}
```

| Field | Description |
|---|---|
| `status` | `active`, `pending`, `declined` or `unknown` |
| `definition_id` | The consent definition. Always taken from the attribute, whatever you send |
| `definition_version` | The version the answer was given under. epilot sets it a few seconds after the answer; leave it out when you write |
| `source` | Where the answer came from, e.g. `journey`, `epilot`, `api`, `erp`, `import`. Filled in when you leave it out |
| `source_id` | Id of the record in that source, e.g. a submission or an import job. Optional |
| `identifier` | The address the consent was given for: an email address, a phone number or a postal address. Optional |
| `updated_at` | When the answer was given. Filled in with the current time when you leave it out |

A contact without a value has never answered. Treat it as `unknown`.

Only `active` counts as consent. Don't contact anyone for marketing whose status is `pending`, `declined` or `unknown`, or missing.

## Write consents through the Entity API

Send the status as a shorthand, or an object when you want to say more about the answer:

| You send | Stored as |
|---|---|
| `true` | `active` |
| `false` | `declined` |
| `"active"`, `"pending"`, `"declined"`, `"unknown"` | That status |
| `{ "status": … }` with any other field | The object, with missing fields filled in |
| `null` or `""` | The value is cleared |

```json title="PATCH /v1/entity/contact/{id}, shorthand"
{
  "consent_pv_newsletter_email": true
}
```

```json title="PATCH /v1/entity/contact/{id}, object"
{
  "consent_pv_newsletter_email": {
    "status": "active",
    "source": "erp",
    "source_id": "CRM-48213",
    "identifier": "jane.doe@example.com",
    "updated_at": "2026-11-20T10:00:00Z"
  }
}
```

- **Repeating an answer changes nothing.** When the status stays the same, and the `identifier` if you send one, the stored `source`, `source_id` and `updated_at` are kept. A nightly sync can send every consent every time.
- **A new status replaces the whole value.** Fields of the previous answer are not carried over.
- **`updated_at`** must be a full ISO 8601 date-time with a time zone, such as `2026-11-20T10:00:00Z`.
- **Anything else answers `400`**, for example `"yes"` or an unknown status.

Writing a consent needs the usual permission to edit the contact. It needs no consent grant.

## What `active` and `pending` mean when you write them

epilot stores what you state. The two statuses have different consequences:

| | `active` | `pending` |
|---|---|---|
| Meaning | You state that the person consented | You ask epilot to have the person confirm |
| Email | None | The definition's confirmation email, if the conditions below are met |
| Proof | **Your organization is responsible** for keeping proof of the consent | The confirmation is recorded when the person confirms |

A `pending` consent triggers the confirmation email whoever writes it: a journey, a 360 user, a CSV import or an API client. The email is sent when all of these are true:

- the definition is for the `email` channel and has double opt-in on
- the definition is not archived
- there is an address: the value's `identifier`, or else the contact's primary email address

When the person confirms, the status changes to `active`. Without a confirmation it stays `pending`; it doesn't expire. If the definition has a reminder email, it is sent once, after three days.

:::caution
A bulk write or import of `pending` sends one real email per contact. When you migrate consents that people have already given, write `active` and keep your proof.
:::

## Import consents from CSV

Use the attribute name as the column header. The import accepts these values, in upper or lower case:

| Cell | Result |
|---|---|
| `active` or `true` | `active` |
| `declined` or `false` | `declined` |
| `pending` | `pending`; sends the confirmation email as described [above](#what-active-and-pending-mean-when-you-write-them) |
| `unknown` | `unknown` |
| empty | The stored consent stays as it is |
| `NULL` or anything else | The row fails |

```csv
email,first_name,consent_pv_newsletter_email
jane.doe@example.com,Jane,active
john.doe@example.com,John,declined
```

- Imported consents get `source: "import"` and the import's job id as `source_id`.
- Columns for a part of the value, such as `consent_pv_newsletter_email.status`, make their rows fail.
- Built-in consent attributes without a `definition_id` can't be imported.

## Manage definitions with the Consent API

**Base URL:** `https://consent.sls.epilot.io`

| Operation | Endpoint |
|---|---|
| List | `GET /v1/consent/definitions` |
| Create a draft | `POST /v1/consent/definitions` |
| Read | `GET /v1/consent/definitions/{definition_id}` |
| Update | `PATCH /v1/consent/definitions/{definition_id}` |
| Publish | `POST /v1/consent/definitions/{definition_id}/publish` |
| Archive | `POST /v1/consent/definitions/{definition_id}/archive` |
| Restore | `POST /v1/consent/definitions/{definition_id}/unarchive` |
| Delete a draft | `DELETE /v1/consent/definitions/{definition_id}` |
| List versions | `GET /v1/consent/definitions/{definition_id}/versions` |
| Read a version | `GET /v1/consent/definitions/{definition_id}/versions/{version}` |

Definitions are entities of the `consent` schema, but they can be changed only through the Consent API. Creating, editing or deleting them through the Entity API answers `403`.

### Create a definition

```json title="POST /v1/consent/definitions"
{
  "topic": "PV newsletter",
  "channel": "email",
  "legal_text": "<p>I agree that {{env.company_name}} may send me the PV newsletter by email.</p>",
  "double_opt_in": true,
  "confirmation_email_template_id": "8d396871-95a0-4c9d-bb4d-9eda9c35776c"
}
```

- `channel` is `email`, `sms`, `phone` or `print`.
- `topic` and `channel` can't be changed later. Together they name the contact attribute: `consent_<topic>_<channel>`. In the name, the topic is lowercase, umlauts are written out and other characters become `_`. That part can be at most 40 characters long.
- `name` is the label customers see. It defaults to the topic.
- `legal_text` is HTML and can contain environment variables such as `{{env.company_name}}`. Scripts and other active content answer `400`.
- `double_opt_in` is available for `email` only.
- An email template that is a marketing email can't be the confirmation or reminder email, because it is only sent to contacts who already consented. Creating, updating, publishing or restoring such a definition answers `400` with the `code` `marketing_template_not_allowed_for_confirmation` and the affected fields in `invalid_fields`.
- A second definition for the same topic and channel answers `409` with its `existing_definition_id`.

A definition holds its name and legal text in one language. Create one definition per topic and channel, not one per language.

### Publish and change the wording

A definition starts as a `draft`. Publishing stores its name and legal text as a numbered **version**, and customers see the version published last.

```json title="POST /v1/consent/definitions/{definition_id}/publish"
{
  "name": "Legal review Q1",
  "description": "Added how to withdraw the consent"
}
```

The body is optional. Without a `name` the version is called "Version n".

- **Updating** `name` or `legal_text` of a published definition changes only the draft. `has_unpublished_changes` is `true` until you publish again.
- **Double opt-in settings** are not part of a version. A change applies as soon as it is saved.
- **To go back** to an earlier wording, publish it again with `{ "from_version": 1 }`. This creates a new version with the next number.
- **Publishing the same wording twice** creates no version, so the request can be repeated safely.
- **Something missing**, for example the legal text, answers `400` with `missing_fields`.

The first publish creates the contact attribute in the background. Read the definition until `attribute_status` is `ready` before you write consents:

| `attribute_status` | Meaning |
|---|---|
| `none` | A draft. It has no attribute yet |
| `setting_up` | The attribute is being created, usually within seconds |
| `ready` | Consents can be stored |
| `conflict` | The attribute name is already used by another attribute. Rename or remove that attribute first |

A published definition can't be deleted, only archived. An archived definition is no longer offered in journeys, but contacts keep their answers. `GET /v1/consent/definitions` leaves archived definitions out unless you ask with `include_archived=true` or `status=archived`.

By default the list returns drafts of the name and text. Use `content=active` to get what customers see.

### Read the changes of a contact's consents

```bash title="Newest first"
GET /v1/consent/contacts/{contact_id}/changes?definition_id={definition_id}&limit=50
```

Each entry holds the old and new status, the source, who made the change and when, and the version the answer was given under. For an answer given in a journey, `shown_text` is the text the customer saw. Show it as plain text, never as HTML.

When duplicate contacts are merged, the contact that is kept also gets the entries of the duplicates. These entries have two more fields:

| Field | Meaning |
|---|---|
| `copied_from` | The id of the duplicate the entry was recorded on |
| `merge_activity_id` | The activity of the merge |

They are history and don't tell the current answer. Read that from the contact.

Pass `next_cursor` as `cursor` to get the next page. An unknown contact, or one you may not read, answers `404`.

### Permissions

| Grant | Allows |
|---|---|
| `consent:definition:view` | List and read definitions and their versions |
| `consent:definition:edit` | Create, update, publish, archive, restore and delete definitions |

:::info Known limitation: access tokens need `role:view`
A call with an [access token](/docs/auth/access-tokens) whose role lacks the `role:view` grant is answered with `403` and `Missing grant: consent:definition:view`, on every definition endpoint, even when the role has the consent grants. Add `role:view` to the token's role.
:::

Reading a contact's changes needs permission to view the contact, and no consent grant.

## Event-based consents

The built-in consents of existing organizations are recorded as events for an address and a topic, such as `EMAIL_MARKETING`:

- `POST /v1/consent/publish` records an opt-in or opt-out
- `GET /v1/consent/{identifier}` lists the events of an address

epilot calculates the attribute on the contact from these events. Don't write its value through the Entity API: epilot replaces it with the calculated one, so an opt-out written that way is lost.

:::caution Deprecated: `POST /v1/consent/publish`

For consents that belong to a definition, [write the value through the Entity API](#write-consents-through-the-entity-api) instead. Keep using the endpoint for consent attributes without a `definition_id`.

:::

### Publish an event for a consent with a definition

Existing integrations keep working when the topic's contact attribute has a `definition_id`. epilot still records the event, and also applies it to the contacts:

- It changes every contact that has the address at that moment. Contacts created later don't get it.
- The value gets an `identifier` for consents on the `email` channel only.
- An opt-out sets the consent to `declined`.
- An opt-in sets it to `active`. With `meta.double_opt_in: true` it becomes `pending` if the definition requires double opt-in, and epilot sends the confirmation email.
- An opt-in is only applied while the definition is published. An opt-out always is.
- A newer answer on the contact stays.

The response has `contacts_found`, the number of contacts with the address. With `0`, no consent was changed. The field is missing if epilot couldn't count the contacts.

Events sent with a public journey token or a portal token are recorded, but don't change any contact.

`GET /v1/consent/{identifier}` lists only the events. For every change of a contact's consents, [read the contact's changes](#read-the-changes-of-a-contacts-consents).
