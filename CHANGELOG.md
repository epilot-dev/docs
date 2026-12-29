# API Changelog

This changelog covers breaking changes, new features, and significant updates to epilot's public APIs, including REST APIs, core entities, and core events.

## YYYY-MM-DD Consent API, Entity API, Contact Entity

- [New] **Consent definitions** — Organizations can define the consents they collect, one per topic and channel, each with its own legal text, versions and double opt-in settings. Consents that already exist keep working as before. See the [Consent guide](https://docs.epilot.io/docs/data-governance/consent).
  - New endpoints under `/v1/consent/definitions` to list, create, read, update, publish, archive, unarchive and delete definitions, and to read their versions
  - New `GET /v1/consent/contacts/{contact_id}/changes` endpoint with the audit trail of a contact's consents
  - New permission grants `consent:definition:view` and `consent:definition:edit`
- [New] **Consents as a writable contact attribute** — Every published definition has a consent attribute on the contact, `consent_<topic>_<channel>`, that is written like any other attribute.
  - Accepts `true`, `false`, `active`, `pending`, `declined`, `unknown`, or an object with `status`, `source`, `source_id`, `identifier` and `updated_at`
  - Writing `pending` sends the definition's confirmation email when double opt-in is on
  - Accepted as a column in `POST /v1/entity:import`
- [Deprecated] **`POST /v1/consent/publish`** — For consents that belong to a definition, write the value to the contact through the Entity API instead. Existing calls keep working. Built-in consents without a `definition_id` still use this endpoint.
  - The response has a new field `contacts_found` for topics that belong to a definition

## 2026-11-27 Entity API

- [Breaking] **Reserved activity types rejected** — `POST /v1/entity/activity` now returns `400` when `type` is one of the activity types the Entity API creates itself: `EntityCreated`, `EntityUpdated`, `EntityDeleted`, `EntitySoftDeleted`, `EntityRestored`, `RelationsAdded`, `RelationsRemoved`, `RelationsSoftDeleted`, `RelationsRestored`, and `RelationsDeleted`. Integrations that post these types to add feed entries need to use a custom activity type instead.

## 2026-11-16 Workflows Execution API, Scheduler API

- [New] **Put flow tasks on hold** — Tasks can be put on hold, and a hold can be expired manually or by a schedule. Be prepared for the new hold expiry target type when reading schedules.
  - `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` accepts a new optional `put_on_hold` field
  - Tasks return new optional `hold` and `on_hold_config` fields wherever executions and tasks are read
  - New `POST /v2/flows/executions/{execution_id}/tasks/{task_id}/hold/expire` endpoint for expiring a task hold
  - Schedules support a new flow task hold expiry target type, accepted on `POST /v1/schedules`, `PATCH /v1/schedules/{schedule_id}`, and `PUT /v1/schedules/{schedule_id}` and returned wherever schedules are read

## 2026-11-16 Snapshot API

- [New] **Partial snapshot restore** — Restore only selected targets of a snapshot and follow the progress of a restore.
  - `POST /v1/snapshots/{id}:restore` accepts a new optional `include_target_ids` field
  - `GET /v1/snapshots/{id}/restores/{index}` returns new optional `progress` and `total` fields and accepts a new optional `action` filter

## 2026-11-16 Core Events

- [New] **All related billing accounts on events** — Contact- and ticket-related events now include the full list of related billing accounts. The existing single `billing_account` and `account` fields are unchanged, and consumers pinned to an earlier event version keep receiving the previous payload.
  - New `billing_accounts` field on `TariffChange`, `TerminateContractRequested`, `GeneralRequestCreated`, `BillingAccountConnectionRemoved`, `ServiceInstallmentChange`, and `ContractWithdrawalRequested` (version 1.1), `CustomerRequestSubmitted` (version 1.2), and `LocationMoveRequested` (version 2.1)
  - New `accounts` list on `CustomerDetailsUpdated` (version 1.1)

## 2026-11-13 Blueprint Manifest API

- [Action needed] **New blueprint job error codes** — Blueprint job errors can report `custom_schema_id_conflict` and `custom_schema_check_unavailable`, with a new optional `conflictingResource` detail.
- [New] **Duplicate test cases and run selected ones** — Blueprint test cases can be duplicated, and a test suite run can be limited to selected test cases.
  - New `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/test-cases/{test_case_id}/duplicate` endpoint
  - New optional `case_ids` field on `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/test-suite/runs`
  - `expectation` is now optional on `PUT /v2/blueprint-manifest/blueprints/{blueprint_id}/test-cases/{test_case_id}`

## 2026-11-13 Document API

- [New] **Generate documents from file entity templates** — Document generation can use a template stored as a file entity, and the document layout can be chosen.
  - New optional `template_document.file_entity_id` field on `POST /v2/documents:generate`
  - New optional `template_settings.layout_mode` field

## 2026-11-13 File Entity

- [New] **Layout mode for document templates** — Document template files have a new `docgen_layout_mode` attribute (`org_default`, `legacy`, or `improved`) for choosing the layout used when generating documents.

## 2026-11-12 Automation API

- [New] **Conditions and loops in automations** — Automation actions can run conditionally and in loops, and triggers can have conditions.
  - Actions accept new optional `conditions`, `conditionMode`, and `loop_config` settings
  - Triggers accept new optional `conditions`
  - Accepted on `POST /v1/automation/flows`, `PUT /v1/automation/flows/{flow_id}`, and `POST /v1/automation/executions:ephemeral`, and returned wherever flows and executions are read

## 2026-11-12 Workflows Definition API, Workflows Execution API

- [New] **Assignee sync setting** — Flow templates and executions, and their phases and tasks, have a new optional `assignee_sync` setting.
  - Accepted on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and returned wherever flow templates are read
  - Accepted on `PATCH /v2/flows/executions/{execution_id}`, `PATCH /v2/flows/executions/{execution_id}/phases/{phase_id}`, and `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}`, and returned wherever executions and tasks are read

## 2026-11-11 AI Agents API

- [New] **Journey input parameters for agents** — Agent input parameters support the new `journey`, `journey-task`, and `journey-context` types. Be prepared for them wherever agents are read.
  - Accepted when creating or updating agents (`POST /v1/agents`, `PUT /v1/agents/{agent_id}`)
  - Accepted in `agent_override` on `POST /v1/agents/{agent_id}/execute/stream` and `POST /v1/chat`
- [New] **File attachments for agent executions** — `POST /v1/agents/{agent_id}/execute` and `POST /v1/agents/{agent_id}/execute/stream` accept a new optional `input.attachments` field.
- [New] **Execution screenshots** — `GET /v1/executions/{execution_id}/screenshots` returns the screenshots captured during an agent execution.

## 2026-11-11 Configuration Hub API

- [Changed] **Health check findings restructured** — The findings returned by the sync job health endpoints were restructured into a composed schema. Clients relying on the previous generated response types may need to update.
  - Affects `GET /v1/configs/sync-jobs/{id}/health` and `POST /v1/configs/sync-jobs/{id}/health:run`
  - Both endpoints return a new optional `baseline` field
- [Action needed] **New health check finding codes** — Health checks can report the new `env_value_missing` and `secret_value_missing` finding codes.
- [New] **Conflict detection in sync job plans** — Sync job plans report conflicts, which can be filtered and overwritten. Applying or replanning a plan with unresolved conflicts can fail with the new `unresolved_conflicts` error code.
  - Plans, plan summaries, and plan resources return new optional `conflicts` details, with per-resource `conflict_resolution` and a plan-level `conflicts_checked_at`
  - `GET /v1/configs/sync-jobs/{id}/resources` accepts a new optional `has_conflicts` filter
  - `POST /v1/configs/sync-jobs/{id}/plan/apply` accepts a new optional `overwrite_conflicts` flag
  - The `unresolved_conflicts` error comes with optional `message` and `resources` details
- [New] **Configuration previews** — Create and read configuration previews.
  - `GET` and `POST /v1/previews` and `GET /v1/previews/{id}`

## 2026-11-11 Customer Portal API

- [Deprecated] **`feature_settings.new_design`** — The portal configuration field is deprecated in both requests and responses across the portal configuration endpoints.
- [New] **Meters and meter readings for portal users** — Portal users can view their meters and counters and submit meter readings.
  - `GET /v2/portal/metering/contract/{contract_id}/meters`
  - `GET /v2/portal/metering/meter/{meter_id}` and `GET /v2/portal/metering/meter/{meter_id}/counters`
  - `GET /v2/portal/metering/counter/{counter_id}`
  - `GET /v2/portal/metering/meter/{meter_id}/allowed-reading`
  - `POST /v2/portal/metering/meter/{meter_id}/readings`
- [New] [Changed] **Portal configuration validation** — Portal configurations can be validated, and saving, publishing, and creating revisions can return a `validation` result. The responses of those endpoints were restructured, so clients relying on the previous generated response types may need to update.
  - New `POST /v3/portal/config/{portal_id}/validate` endpoint
  - Restructured responses: `POST /v2/portal/portal`, `POST /v3/portal/config`, `PUT /v3/portal/config/{portal_id}`, `POST /v3/portal/config/{portal_id}/publish`, and `POST /v3/portal/config/{portal_id}/revisions`
- [Minor] Mobile app configurations accept and return new optional `ota.min_supported_native_version` and `ota.recommended_native_version` fields for controlling which native app versions are supported

## 2026-11-11 Design Builder API

- [Breaking] **Deprecated endpoints removed** — `GET /v1/brands` and `GET /v1/designs/limit` were removed.
- [New] **Asynchronous document generation** — Start a document generation job and track it.
  - `POST /v1/designs/document/generate/jobs`
  - `GET /v1/designs/document/generate/jobs/{jobId}`

## 2026-11-11 Entity Mapping API

- [Breaking] **Mapping history removed** — The deprecated `GET /v1/mappings/history` endpoint was removed.

## 2026-11-11 Event Catalog API

- [New] **Limit entity operation triggers to attribute values** — Entity operation triggers of events can be limited to specific attribute values.
  - New optional `entity_operation.attribute_values` field, accepted when creating or updating events and event version drafts and returned wherever events are read

## 2026-11-11 Organization API

- [New] **Preview organizations** — Organizations can report the new `Preview` value for `organization_use`, which is also accepted by `PATCH /v2/organization/{org_id}`.

## 2026-11-11 Phone Integration API

- [New] **Active call** — Read, update and clear the active call through `GET`, `PUT`, and `DELETE /v1/calls/active`.

## 2026-11-11 Campaign Entity

- [New] **Campaign type and product recommendations** — Campaigns have a new `type` attribute (currently supporting `tariff_change`) and a new `product_recommendations` relation.
- [New] **Add recipients automatically** — Campaigns have a new `auto_add_recipients` attribute for automatically adding new recipients to a campaign.

## 2026-11-11 Product Recommendation Entity

- [Breaking] **`active` removed** — The `active` attribute was removed from product recommendations.

## 2026-11-11 Event: Email Delivery Failed

- [New] **Email delivery failed event** — A new `EmailDeliveryFailed` event fires when an email bounces, is rejected, or cannot be sent.
  - Includes the `message_id`, `thread_id`, `sender`, affected `recipients`, `status` (`BOUNCE`, `REJECT`, or `ERROR`), `error_detail`, and `provider`
  - Optional message metadata: `subject`, `sent_at`, `sent_by_user_id`, `tags`, `thread_topic`, `inbox_bucket_id`, `email_message_id`, `related_entities`
  - Sender attribution for filtering and routing webhooks: `send_source`, `automation_flow_ids`

## 2026-11-11 Event: Portal User Logged In

- [Breaking] **Published directly from portal logins** — The event is no longer derived from portal user entity updates, so the `operation`, `activity_id`, `activity_type`, and `trigger_entity` fields were removed.
- [New] **Logins on behalf of the customer** — The event now also fires when an epilot or partner user logs in as the customer.
  - New `is_admin_login` field
  - New optional `admin_user_id`, `admin_email`, and `admin_org_id` fields

## 2026-11-11 Event: Portal User Registered

- [Breaking] **Published directly from portal registrations** — The event is no longer derived from portal user entity changes. It no longer fires for email changes, manual edits, or imports, and the `operation`, `activity_id`, `activity_type`, and `trigger_entity` fields were removed.

## 2026-11-10 Entity Mapping API

- [New] **Validate mappings** — `POST /v1/mappings:validate` validates mappings.

## 2026-11-10 Pricing API

- [New] **Grid operator condition formats** — Conditional pricing conditions support the new `power_grid_operator` and `gas_grid_operator` formats.
  - Returned by `GET /v1/conditional-pricing/{slug}/condition-sets` and `GET /v1/conditional-pricing/{slug}/conditions:usage`
- [New] **Where conditions are used** — `GET /v1/conditional-pricing/{slug}/conditions:usage` returns where conditional pricing conditions are used.
- [Minor] `POST /v1/public/integration/{integrationId}/providers:search` accepts a new optional `grid_filter` field

## 2026-11-10 Targeting API

- [Changed] **Campaign setup takes a list of product recommendations** — `POST /v1/campaign:setup` requires a new `product_recommendations` field and exactly one target, and its response changed.
  - `product_recommendations` is required and replaces the removed `product_recommendation` field
  - `campaign.target_ids` must contain exactly one target
  - The response returns a required `product_recommendation_ids` list instead of `product_recommendation_id` and no longer returns `journey_id`
- [Breaking] **Campaign dates are date-time values** — `start_date` and `end_date` returned by `POST /v1/campaign/{campaign_id}/status` and `POST /v1/campaign:match` are now date-time values instead of dates.
- [New] **Scheduled campaigns** — Campaigns can be scheduled with a start and end date. Be prepared for the new `scheduled` status.
  - `POST /v1/campaign:setup` accepts new optional `campaign.start_date` and `campaign.end_date` fields
  - Campaigns can report the new `scheduled` status
  - `POST /v1/campaign/{campaign_id}/status` can respond with `409`
- [New] **Campaign summaries** — `POST /v1/campaigns:summary` returns campaign summaries.
- [Minor] Campaigns returned by `POST /v1/campaign/{campaign_id}/status` and `POST /v1/campaign:match` include new optional `type` and `product_recommendations` fields

## 2026-11-10 Campaign Entity

- [Breaking] **Campaign dates are date-time values** — `start_date` and `end_date` are now date-time values instead of dates.
- [New] **Scheduled status** — Campaigns support the new `scheduled` status.

## 2026-11-09 Blueprint Manifest API

- [New] **Source drift tracking** — Blueprints can track drift from their source organization. Be prepared for the new `source_resources_missing` job error code.
  - New optional `source_drift` field, accepted on `POST /v2/blueprint-manifest/blueprints` and `PUT /v2/blueprint-manifest/blueprints/{blueprint_id}` and returned wherever blueprints and blueprint jobs are read
  - Job errors can report `source_resources_missing` with optional `missing_count` and `exclude_count` details

## 2026-11-09 Entity API

- [New] **Grid operator condition formats** — Entity schema conditions support the new `power_grid_operator` and `gas_grid_operator` formats, accepted by `PUT /v1/entity/schemas/{slug}` and returned wherever entity schemas are read.

## 2026-11-09 Integration Toolkit API

- [New] **Sandbox lane for ERP update events** — ERP update events can be processed in a new `sandbox` lane. Be prepared for the new lane value and monitoring code.
  - `lane` is returned by `POST /v1/erp/updates/events`, `POST /v2/erp/updates/events`, `POST /v3/erp/updates/events`, and `GET /v3/erp/updates/events/{event_id}`
  - Monitoring events, associated events, and trace spans can report the new `SANDBOX_LANE` code

## 2026-11-09 Journey Config API

- [Changed] **Response of journey configuration updates restructured** — The response of `PATCH /v2/journey/configuration` and `PUT /v2/journey/configuration` now combines the journey configuration with partial warnings. Clients relying on the previous generated response type may need to update.
- [New] **Reusable journey partials** — Journeys can be built from reusable partials, and you can list where a partial is used.
  - Journey configurations accept and return new optional `partials`, `partialContract`, and `steps[].partialOrigin` fields across the v1 and v2 configuration endpoints
  - Journey revisions return new optional `partial_warnings`
  - New `GET /v1/journey/partials/{id}/usages` endpoint
- [Minor] `DELETE /v1/journey/configuration/{id}` and `DELETE /v2/journey/configuration/{id}` can respond with `409`

## 2026-11-09 Webhooks API

- [New] **Revision history for webhook configurations** — Webhook configurations keep a revision history that can be read and restored from.
  - New `GET /v1/webhooks/configs/{configId}/revisions` and `GET /v1/webhooks/configs/{configId}/revisions/{revisionId}` endpoints
  - `PUT /v1/webhooks/configs/{configId}` accepts new optional `based_on_revision_id` and `restored_from_revision_id` query parameters and can respond with `409` on conflicting changes

## 2026-11-09 Workflows Execution API

- [New] **Reschedule tasks** — Scheduled tasks can be rescheduled.
  - New `PUT /v2/flows/executions/{execution_id}/tasks/{task_id}/schedule` endpoint
  - Scheduled tasks return a new optional `schedule.rescheduled` field

## 2026-11-09 Lead Entity

- [Changed] **Lead scoring attributes removed** — The lead scoring attributes were removed from the lead schema and replaced by the scoring capability.
  - `lead_score`, `lead_score_grade`, `lead_score_status`, `lead_score_calculated_at`, `lead_score_reasoning`
  - The sub-score fields `score_urgency`, `score_system_size`, `score_partner`, `score_property`, `score_data_quality`, `score_switching_pressure`, `score_customer_relationship`, `score_source`

## 2026-11-08 Email Settings API

- [New] **Sync Outlook mailboxes from a custom date or the last day** — Mailbox syncs can start from a custom date or cover just the last day. Be prepared for the new `1d` and `custom` timeframe values.
  - `POST /v2/outlook/mailbox/{email}/sync` accepts a new optional `since` field, and `timeframe` is now optional
  - Sync timeframes support the new `1d` and `custom` values, also accepted by `POST /v2/outlook/mailbox/connect` as `mailboxSyncTimeframe`
  - `GET /v2/outlook/mailbox/{email}/sync/status` returns a new optional `timeframe_start` field
- [New] **Estimate a mailbox sync** — `GET /v2/outlook/mailbox/{email}/sync/estimate` estimates a mailbox sync.

## 2026-11-06 Automation API

- [Breaking] **Email forwarding targets accept environment variables** — `forward_to[].email` in automation actions accepts environment variable references such as `{{ env.my_variable }}` in addition to plain email addresses. The field no longer uses the `email` format and follows a new pattern instead, across the flow and execution endpoints. This breaks clients that validate the field as an email.

## 2026-11-06 Customer Portal API

- [Breaking] **Header icon action overrides use `variant`** — `header.design.overrides.elements.icon_actions` no longer supports the `color` and `style` fields, which were replaced by a new `variant` field, in both requests and responses across the portal configuration endpoints.
- [New] **Validate portal identifiers with validation rules** — Portal registration and contact identifiers can be validated with validation rules.
  - Identifiers accept and return a new optional `validation_rule_id`
  - Portal configurations return a new optional `registration_validation_rules` field
- [New] **Configurable portal header** — Portal headers can be configured through a new optional `header` field.
  - Accepted on `POST /v2/portal/portal`, `POST /v3/portal/config`, `PUT /v3/portal/config/{portal_id}`, and `POST /v3/portal/config/{portal_id}/revisions` and returned wherever portal configurations are read
  - Portal configurations also return a new optional `engagement_center_title` field

## 2026-11-06 Design Builder API

- [Changed] **Spark theme removed** — Designs no longer include Spark theme properties in requests or responses across the design endpoints, and `GET /v1/designs/{designId}/parse` no longer returns `design.spark_theme`.
- [New] **Generate documents from designs** — `POST /v1/designs/document/generate` generates documents from designs.

## 2026-11-06 Validation Rules API

- [New] **Validation rules for customer portals** — Validation rules can be linked to customer portals. Be prepared for the new `portal` value for `used_by` types, which is accepted and returned across the validation rule endpoints.

## 2026-11-05 Automation API

- [New] **Ephemeral automation executions** — Run an automation execution without keeping it.
  - New `POST /v1/automation/executions:ephemeral` endpoint
  - Executions return a new optional `ephemeral` flag

## 2026-11-05 Workflows Definition API

- [New] **Tasks only the assignee can complete** — Flow template tasks can be limited so that only the assignee can complete them.
  - New optional `only_assignee_can_complete` field, accepted on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and returned wherever flow templates are read

## 2026-11-05 Workflows Execution API

- [Changed] **Bulk jobs start flows for a query** — Bulk jobs can start flows for all entities matching a query. Starting a bulk job is limited to one flow template, and the bulk job response changed.
  - `POST /v2/flows/executions:bulk-start` accepts a new optional `entities_query` and a new optional `flow_template_id`
  - `entities` is now optional and accepts up to 1000 entities (previously 200)
  - `flow_template_ids` is deprecated and limited to a single template
  - Bulk jobs return a required `flow` field, and every bulk job endpoint except `GET /v2/flows/bulk-jobs` also returns a required `entity_count`
  - New optional fields `entities_matched`, `entities_query`, `entity_schema`, `failure`, and `preparation`, and jobs can report the new `preparing` status
  - The `flows` and `items` fields are deprecated and now optional
- [New] **Bulk job items** — `GET /v2/flows/bulk-jobs/{job_id}/items` returns the items of a bulk job.
- [Minor] Flow executions started by a bulk job return a new optional `trigger.bulk_job_id` field

## 2026-11-04 Access Token API

- [New] **First-party agents and token exchange** — Register first-party agents and exchange tokens.
  - New `POST /v1/access-tokens/agent-auth/first-party/agents` endpoint
  - New `POST /v1/access-tokens/agent-auth/token-exchange` endpoint
  - Agents listed by `GET /v1/access-tokens/agent-auth/agents` include a required `mode` field and new optional `first_party` and `owner` fields
  - `GET /v1/access-tokens/agent-auth/agent/status` returns a new optional `owner_user_id`

## 2026-11-04 Configuration Hub API

- [New] **Organization settings as configuration resources** — Organization settings can be managed as configuration resources through the new `org_setting` resource type, which is accepted and returned across the compare, inventory, lineage, types, and resource endpoints.
- [New] **Plan sync jobs before applying them** — Sync jobs can be planned, reviewed and approved before they are applied.
  - New `GET /v1/configs/sync-jobs/{id}/plan`, `POST /v1/configs/sync-jobs/{id}/plan/apply`, and `POST /v1/configs/sync-jobs/{id}/plan/replan` endpoints
  - New `GET /v1/configs/sync-jobs/{id}/plan/diffs` and `GET /v1/configs/sync-jobs/{id}/plan/diffs/{type}/{source_id}` endpoints
  - Sync jobs return new optional planning and approval fields: `plan_only`, `plan_summary`, `planned_at`, `expires_at`, `approvals`, `approved_at`, `approved_by`, `applied_by`, `applied_from_plan`
  - `GET /v1/configs/sync-jobs/{id}/resources` accepts a new optional `plan_action` filter and returns per-resource `plan` and `excluded_from_apply` fields
- [New] **Health checks for sync jobs** — Sync jobs can be health-checked. Be prepared for the new `source_org_reference` finding code.
  - New `GET /v1/configs/sync-jobs/{id}/health` and `POST /v1/configs/sync-jobs/{id}/health:run` endpoints
  - Sync jobs return a new optional `health_check` field
  - `GET /v1/configs/health` can report the new `source_org_reference` finding code
- [Minor] Error responses across the Configuration Hub endpoints include a new optional machine-readable `code` field

## 2026-11-04 Customer Portal API

- [Breaking] **Deprecated file endpoints removed** — The portal user file list endpoints were removed, and file relation titles are no longer returned.
  - `GET /v2/portal/user/files` and `GET /v2/portal/user/files/count-by-entity` were removed
  - `file._relations[]._title` is no longer returned by `GET /v2/portal/user/file/{id}` and `POST /v2/portal/user/file/{id}/downloaded`
- [New] **Publish portal configuration revisions directly** — A revision can be published when it is created, and publishing can be forced.
  - New optional `publish` and `base_published_revision_id` fields on `POST /v3/portal/config/{portal_id}/revisions`, which returns a new optional `published` flag
  - `POST /v3/portal/config/{portal_id}/publish` accepts a new optional `force` field
- [New] **Conflict detection on portal configuration changes** — Portal configuration endpoints can respond with `409` on conflicting changes.
  - Portal configuration, page, block, email template, mobile config, and portal file endpoints can respond with `409`
  - `PUT /v3/portal/config/{portal_id}` can also respond with `413` and accepts a new optional `expected_updated_at` query parameter for detecting conflicting updates
- [Minor] `POST /v2/portal/portal/files` and `POST /v3/portal/portal/files` accept a new optional `draft` flag

## 2026-11-04 Phone Integration API

- [Changed] **Date-time values for call reporting** — The `from` and `to` query parameters on `GET /v1/manager/reporting/calls` must now be date-time values.
- [New] **Queue and routing configuration** — Configure queue settings, skills and call handling.
  - `GET` and `PUT /v1/manager/queues/{queue_id}/settings`
  - `PUT` and `DELETE /v1/manager/queues/{queue_id}/skills/{tag}`
  - `GET` and `POST /v1/manager/skills` and `DELETE /v1/manager/skills/{tag}`
  - `GET` and `PUT /v1/manager/settings/call-handling`
- [New] **Monitoring, reporting and missed calls** — Read live KPIs, agent activity and reports, and handle missed calls.
  - `GET /v1/manager/live/kpis` and `GET /v1/manager/agents/{provider_agent_id}/activity`
  - `GET /v1/manager/reporting/agents` and `GET /v1/manager/reporting/queues`
  - `GET /v1/manager/missed-calls` and `POST /v1/manager/missed-calls/{call_id}/callback`
- [Minor] Live and queue endpoints report a new optional `expected_wait_seconds` field, queue routing includes a required `team_members` list, and agent routing accepts a new optional `include_own_steps` field

## 2026-11-04 User API

- [New] **Require SSO for users** — Users can be required to sign in with SSO through a new optional `sso_required` field, accepted on `PATCH /v2/users/{id}` and returned wherever users and group members are read.

## 2026-11-03 AI Agents API

- [New] **Agent sessions** — Run and manage agent sessions, including their events, files and script runs.
  - `GET` and `POST /v2/sessions` and `GET`, `PATCH`, and `DELETE /v2/sessions/{sessionId}`
  - `GET` and `POST /v2/sessions/{sessionId}/events`
  - `GET /v2/sessions/{sessionId}/files/{fileId}` and `POST /v2/sessions/uploads`
  - `POST /v2/sessions/scripts`, `GET /v2/sessions/scripts/{runId}`, and `POST /v2/sessions/scripts/{runId}/apply` for session script runs
- [New] **Revoke agents** — `POST /v2/agents/revoke` revokes agents.

## 2026-11-03 Design Builder API

- [Deprecated] **Consumer and parse endpoints** — The endpoints for adding and removing design consumers and for parsing a design are deprecated.
  - `PUT /v1/designs/addConsumer/{application}/{designId}`
  - `PUT /v1/designs/removeConsumer/{application}/{designId}`
  - `GET /v1/designs/{designId}/parse`
- [New] **Safe concurrent design updates** — Send `If-Match` when updating a design so you don't overwrite a change made in the meantime; the update then fails with `409` instead.
  - `PUT /v1/designs/{designId}` accepts a new optional `If-Match` header and can respond with `409`

## 2026-11-03 Email Settings API

- [New] **Two years of Outlook history** — Outlook mailboxes can now sync up to two years of history. Be prepared for the new `2y` timeframe value.
  - `mailboxSyncTimeframe` on `POST /v2/outlook/mailbox/connect` accepts `2y`
  - `timeframe` on `POST /v2/outlook/mailbox/{email}/sync` accepts `2y`
  - `GET /v2/outlook/mailbox/{email}/sync/status` can return `2y`

## 2026-11-03 File API

- [New] **Meter reading suggestions from files** — Generate meter reading suggestions from uploaded files, then read and update them.
  - `GET` and `POST /v1/files:meterReadingSuggestions`
  - `PATCH /v1/files:meterReadingSuggestions/{meter_id}/{file_id}/{suggestion_id}`

## 2026-11-02 Entity Mapping API

- [New] **Chained mapping targets** — A mapping target can now relate to the entities produced by another target.
  - Relation attribute source filters accept a new optional `source_filter.output_of` field, when creating or updating mappings and versions and on `POST /v1/mappings:execute` and `POST /v1/relations:execute`; it is returned wherever mappings are read
  - `POST /v1/mappings:execute` and `POST /v1/relations:execute` accept a new optional `outputs` field

## 2026-11-02 Core Entities

- [Breaking] **Core entity schemas now reflect how epilot stores data** — Assignee fields, footnotes, product features and price tiers changed type in the schemas.
  - User assignment fields such as `assigned_to` and `assignee` are now arrays of user or user group references (with `user_id`, `group_id`, `org_id`, `email`, `display_name`, `phone`, and `image_uri`) instead of a single user object
  - `footnotes` on coupons, prices, products, and taxes and the product `feature` field changed from a string to an array of objects
  - Price `tiers` changed from a single object to an array of tiers
- [Action needed] **Null and empty values** — Handle `null` attributes, empty relation arrays and relative link paths when reading entities.
  - Most entity attributes, enum values, and link `href` values may now be `null`
  - Empty relations may be returned as empty arrays
  - Link `href` values may be paths within epilot 360 rather than absolute URLs
- [New] [Action needed] **Richer workflow summaries on entities** — Workflow summaries carry more detail about tasks, phases and closing reasons. Be prepared for the new task statuses and for previously required fields being absent.
  - New optional fields: `duedate`, `current_tasks`, `selected_closing_reasons`, `closing_reason_description`, `task_start_date`, and `phase_assignees`
  - Previously required fields are now optional
  - New task statuses: `SCHEDULED`, `PENDING`, `CONDITION_PENDING`, `WAITING_FOR_CONFIRMATION`, `WAITING_FOR_JOURNEY_SUBMISSION`, `ON_HOLD`, and `FAILED`

## 2026-11-01 Core Entities

- [New] **Rain water, EEG and warm water** — Contracts and meters can now be classified as rain water, renewable energy (EEG) or hot water. Be prepared for the new values.
  - Contract `branch` and meter `sector` accept `rain_water`, `eeg`, and `warm_water`

## 2026-10-30 Blueprint Manifest API

- [New] **Preview a deployment restore** — See what restoring a blueprint deployment would change before doing it.
  - `POST /v3/blueprint-manifest/blueprints/{blueprint_id}/deployments/{job_id}:restore-preview`
  - `GET /v3/blueprint-manifest/blueprints/{blueprint_id}/deployments/{job_id}/restore-preview/{preview_id}`

## 2026-10-30 Entity Mapping API

- [Deprecated] **Mapping history** — `GET /v1/mappings/history` is deprecated.

## 2026-10-30 SSO API

- [New] **SSO domains** — Register, verify and remove the domains used for single sign-on.
  - `GET` and `POST /v1/sso/domains`
  - `DELETE /v1/sso/domains/{domain}`
  - `POST /v1/sso/domains/{domain}/verify`
- [Deprecated] **OIDC client secret on identity providers** — `oidc_config.client_secret` is deprecated in requests to `PUT /v1/sso/identity-providers/{slug}` and wherever identity providers are read.

## 2026-10-29 Customer Portal API

- [Breaking] **Portal update endpoints removed** — `PATCH /v2/portal/user` was removed without deprecation, and the previously deprecated `PATCH /v2/portal/opportunities/{id}` and `PATCH /v2/portal/order/{id}` endpoints were removed.
- [Breaking] **SSO login error responses changed** — `400` responses from `POST /v3/portal/public/sso/login` no longer include `message` and instead return `error`, `status`, and an optional `debug` field.
- [New] **Debug mode for portal SSO** — Portal SSO identity providers can be put into debug mode through new optional `debug_mode` and `debug_mode_until` fields.
- [New] **Update contact fields directly** — `PATCH /v2/portal/contact` accepts contact fields directly.
  - `salutation`, `first_name`, `last_name`, `phone`, `mobile`, `street`, `street_number`, `postal_code`, `city`, `country`, `language`, and `communication_preferences`
- [Minor] `PATCH /v2/portal/contract/{id}` accepts new optional `installment_amount` and `installment_amount_decimal` fields

## 2026-10-29 Email Settings API

- [New] **Link messages by identifier attributes** — A new `AutoLinkIdentifierAttributesSetting` setting type links messages automatically by identifier attributes. Be prepared for the new setting type.
  - Configured through new optional `schemas` and `excluded_senders` fields
  - Accepted on `POST /v1/email-settings` and `POST /v1/email-settings/{id}` and returned wherever settings are read

## 2026-10-29 Integration Toolkit API

- [New] **File imports** — Run file imports through the API, with reusable import templates. Be prepared for the new `file_import` integration type.
  - `integration_type` accepts the new `file_import` value when creating or updating integrations and returns it wherever integrations are read
  - `GET` and `POST /v2/imports`, `GET` and `DELETE /v2/imports/{importId}`, `GET /v2/imports/{importId}/results`
  - `POST /v2/imports/{importId}:validate`, `:execute`, `:abort`, and `:suggest-templates`
  - `GET` and `POST /v2/import-templates` and `GET`, `PUT`, and `DELETE /v2/import-templates/{templateId}`
- [Changed] **Dynamic partners in ERP entity sharing** — ERP use cases can resolve the partners to share with dynamically and restrict sharing. `sharing.partners` is no longer always present.
  - New optional `sharing.partner_lookups` field for resolving partners dynamically
  - New optional `sharing.exclusive` field for restricting sharing
  - `sharing.partners` is no longer required in requests and may be missing in responses
- [Action needed] **New monitoring code** — Monitoring events, associated events, and trace spans can report `SHARING_PARTNER_NOT_PROVISIONED`.

## 2026-10-29 Journey Config API

- [New] **Update a journey revision** — Journey revisions can be updated, and report when and by whom their metadata was last changed.
  - `PATCH /v1/journey/configuration/{id}/revisions/{revision_id}`
  - New optional `metadata_updated_at` and `metadata_updated_by` fields on revisions

## 2026-10-29 Message API

- [New] **Entity link suggestions** — Filter messages and threads by pending entity link suggestions, and restore dismissed suggestions.
  - New optional `view.has_link_suggestion` field on `POST /v1/message/messages:search`, `POST /v1/message/threads:searchIds`, and `POST /v2/message/threads:search`
  - New `POST /v1/message/threads/{id}/link-suggestions/restore` endpoint
  - `GET /v2/message/messages/{id}` returns a new optional `auto_link_fields` field

## 2026-10-28 Pricing API

- [Changed] **`valid_from` is a date** — `valid_from` on conditional pricing variants and variant versions is now a `date` (`YYYY-MM-DD`).
  - Applies to request bodies, the `{valid_from}` path parameter, and `variants:batchUpsert` / `variants:batchDelete` items
  - Applies wherever variants, versions, and resolved results are returned
- [New] **Organization conditional pricing settings** — `GET /v1/conditional-pricing/organization` returns the organization's conditional pricing settings.

## 2026-10-28 Sharing API

- [Changed] **Reduced shape for listed sharing configurations** — Items returned by `GET /v1/sharing/configurations:list` use a reduced partner sharing configuration shape.
  - No longer included: fields such as `partner_org_id`, `sharing_org_id`, `entities`, `offered_entities`, `users`, `user_limit`, `partner_status`, and role details

## 2026-10-28 Event: Meter Reading Added

- [New] **Meter reading photos** — Readings submitted with a photo now reference it, and committed-reading events carry the photos.
  - New optional `meter_readings[].file_id` field
  - New optional `event_attachments` array (with file ID, name, MIME type, size, and S3 reference) on committed-reading events; its `entity_id` matches the reading's `file_id`

## 2026-10-27 AI Agents API

- [New] **Human approval for agent tool calls** — Agent tool calls can require human approval. Be prepared for the new `approval_required` event type in streams.
  - `POST /v1/chat`, `POST /v1/agents/{agent_id}/execute/stream`, and `GET /v1/executions/{execution_id}/stream` can emit the new `approval_required` event type with an `approval` payload
  - `POST /v1/chat` accepts a new optional `tool_approval` field for answering an approval, with `message` now optional
  - Pending actions carry a new optional `approval_note`
  - `POST /v1/executions/{execution_id}/approve` and `/reject` can respond with `403` and `409`
- [New] **Agent authentication settings** — Manage an agent's agent authentication settings through `GET`, `PUT`, and `DELETE /v1/agents/{agent_id}/agent-auth`.
- [Minor] `GET /v1/executions` supports cursor-based pagination through a new optional `cursor` query parameter, and error responses across the API include an optional machine-readable `code`

## 2026-10-27 Customer Portal API

- [Breaking] **Entity file deletion removed** — `DELETE /v2/portal/entity/file` was removed without deprecation.

## 2026-10-23 Customer Portal API

- [New] **Passkeys for portal users** — Portal users can manage passkeys, and portals can enable passkey login.
  - `GET` and `POST /v2/portal/user/passkeys` and `PATCH` and `DELETE /v2/portal/user/passkeys/{credential_id}`; listed and created passkeys include a required `is_usable` flag
  - `POST /v2/portal/user/passkeys/registration-options` and `POST /v2/portal/user/passkeys/verification-code`
  - New optional `auth_settings.passkeys` field for enabling passkey login, accepted when creating or updating portal configurations and returned wherever they are read
  - New optional `passkeyVerificationCode` email template for customising the verification email

## 2026-10-23 Workflows Definition API, Workflows Execution API

- [New] **Pass the workflow's main context to automations** — Tasks and triggers can define which context an automation receives, including the workflow's main context. Be prepared for the new `main_context` source value.
  - Flow template tasks accept a new optional `tasks[].input_context` field on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}`; it is returned wherever flow templates are read
  - Automation input contexts accept the new `main_context` value for `source`, together with new optional `also_pass` and `with_relations` fields, and a new optional `output_context.attach_to_contexts` field
  - On executions these are accepted on `POST /v2/flows/executions`, `POST /v2/flows/executions/{execution_id}/tasks`, and `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` and returned wherever flow executions and tasks are read
  - Tasks return their input context through a new optional `input_context` field wherever flow executions and tasks are read
- [New] **Run automations on behalf of a user** — Automations on triggers and tasks can run as a specific user.
  - New optional `automation_config.run_for_user_id` field, accepted on `POST /v2/flows/executions`, `POST /v2/flows/executions/{execution_id}/tasks`, and `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` and returned wherever flow executions and tasks are read

## 2026-10-23 Lead Entity

- [New] **Lead entity** — A new `lead` core entity captures and qualifies sales leads.
  - Fields for status, lead type, channel, qualification stage, lead scoring, follow-up, disqualification, conversion, offer status, and UTM campaign tracking
  - Relations to the customer contact, delivery and billing addresses, products, campaign, reporting partner, partner contact, the created opportunity, and duplicate leads

## 2026-10-22 Configuration Hub API

- [Minor] `POST /v1/configs/sync-jobs` accepts a new optional `sync_portal_widgets` field to include portal widgets in a configuration sync job

## 2026-10-22 Entity API

- [New] **Portal role attributes** — Entity schemas can define portal role attributes. Be prepared for the new `PortalRoleAttribute` attribute type.
  - Accepted when creating or updating schema attributes, capabilities, and schemas
  - Returned wherever entity schemas are read

## 2026-10-21 AI Agents API

- [New] **Customer chat conversations** — List and read the conversations of a customer chat agent.
  - `GET /v1/customer-chat/{agent_id}/conversations`
  - `GET /v1/customer-chat/{agent_id}/conversations/{conversation_id}`

## 2026-10-21 Automation API

- [New] **Control partner sharing from automation actions** — Automation actions can choose the sharing operation and unshare from all partners.
  - New optional `actions[].config.operation` and `actions[].config.unshare_all_partners` fields
  - Accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows and executions are read

## 2026-10-21 File API

- [New] **Attribute suggestions for files** — Create and track jobs that suggest attributes for a file.
  - `POST /v1/files/{id}/attribute-suggestion-jobs`
  - `GET /v1/files/{id}/attribute-suggestion-jobs/latest`
  - `GET` and `PATCH /v1/files/{id}/attribute-suggestion-jobs/{job_id}`

## 2026-10-21 GenAI API

- [Breaking] **Table filter endpoint removed** — `POST /v1/genai/entity/getTableFiltersV2` was removed without deprecation.

## 2026-10-21 Integration Toolkit API

- [New] **Share synced entities with partners** — ERP use cases can share the entities they sync with partners.
  - New optional `configuration.entities[].sharing` field, accepted when creating or updating use cases and integrations and in the mapping and direct simulation endpoints
  - The simulation endpoints return the resulting `entity_updates[].sharing`
- [Action needed] **New monitoring codes** — Monitoring events, associated events, and trace spans can report new codes for sharing, reference resolution, unique identifiers and webhook delivery.
  - Sharing: `SHARING_FAILED`, `SHARING_PARTNER_NOT_CONNECTED`, and `SHARING_REJECTED`
  - Environment variable and portal reference resolution: `ENV_VAR_REF_*`, `PORTAL_REF_*`
  - Missing unique identifiers: `MISSING_METER_UNIQUE_IDS`, `MISSING_METER_COUNTER_UNIQUE_IDS`, `RELATION_MISSING_UNIQUE_IDS`, `UNIQUE_ID_TYPE_DERIVATION_FAILED`
  - Webhook delivery: `WEBHOOK_DELIVERY_FAILED`, `WEBHOOK_SKIPPED`
  - `ORG_DROPPED` and `SECURE_PROXY_OK`

## 2026-10-21 Kanban API

- [New] [Action needed] **Share boards through grants** — Kanban boards can be shared through structured grants. `shared_with` can now contain grant objects in addition to strings.
  - `shared_with` items accept and return grant objects
  - A new optional `shared_with_format` query parameter on `GET /v1/kanban/boards` and `GET`, `PATCH`, and `PUT /v1/kanban/board/{boardId}` controls the returned format
- [New] **Organization-wide board access** — Boards can define access for the whole organization and report the caller's own access.
  - New optional `org_access` field, accepted when creating or updating a board
  - New optional `my_access` field wherever boards are read
- [New] **Group by flow template** — Boards and flow queries can group by flow template. Be prepared for the new `flow_template_id` value when reading boards.
  - `config.group_by.field` on `POST /v1/kanban/board` and `PUT /v1/kanban/board/{boardId}`
  - `group_by.field` on `POST /v1/kanban/query/flows:execute`

## 2026-10-21 Portal User Entity

- [New] **Portal roles for portal users** — Portal users can be assigned a portal role through a new `role` field. When it is empty, the portal's default role applies.

## 2026-10-20 AI Agents API

- [Changed] **Knowledge source endpoints removed** — The knowledge source endpoints were removed without deprecation.
  - `POST /v1/knowledge/file-uploads`
  - `GET /v1/knowledge/sources`
  - `GET` and `DELETE /v1/knowledge/sources/{source_id}`
- [Changed] **Longer agent execution timeouts** — `timeout_ms` on `POST /v1/agents/{agent_id}/execute` and `POST /v1/agents/{agent_id}/execute/stream` allows up to 600000 milliseconds (previously 300000) and no longer has a default of 30000.
- [Minor] Execution results report why they stopped through a new optional `result.stop_reason` field

## 2026-10-20 App API, External Values API

- [New] **`value` context requirement for hooks** — App hooks can declare a new `value` context requirement type. Be prepared for it when reading app components and hooks.
  - `configuration.hooks[].contexts` on app components
  - `hooks[].contexts` on hooks returned by `GET /v1/external-values`
- [Changed] **Longer hook timeouts** — The maximum `timeout_ms` for app hooks was increased from 5000 to 20000 milliseconds.

## 2026-10-20 Customer Portal API

- [New] **Notification preferences for portal users** — Read and update a portal user's notification preferences.
  - `GET` and `PUT /v2/portal/user/notification-preferences`
- [New] **Notify when an entity is added** — Portal notification triggers can fire when an entity is added, and can be limited to specific targets.
  - New `entity_added` value for `notification_triggers[].trigger_type`
  - New optional `notification_triggers[].target_ids` field

## 2026-10-20 Identity API

- [New] **Sector identifier** — `GET /v1/identity/sector-identifier/{client_id}` returns the sector identifier of a client.

## 2026-10-20 Integration Toolkit API

- [Deprecated] **v1 monitoring endpoints** — Use the `/v2` counterparts instead.
  - `POST /v1/integrations/{integrationId}/monitoring/inbound-events`, `outbound-events`, `stats`, and `timeseries`

## 2026-10-20 Journey Config API

- [Breaking] **`blueprint_customization` removed** — Journey configurations no longer accept or return `blueprint_customization`.
  - No longer accepted when creating or updating a journey configuration or revision in v1 and v2
  - No longer returned wherever journey configurations are read
- [New] **Journey template variables** — List the template variables available to journeys.
  - `GET /v1/journey/template-variables`
  - v1 journey configurations now carry their templating context wherever they are read

## 2026-10-20 Phone Integration API

- [New] **Manage phone agents** — Add, list and remove phone agents, and read the status of the phone integration.
  - `GET` and `POST /v1/manager/agents` and `DELETE /v1/manager/agents/{user_id}`
  - `GET /v1/manager/status`
- [New] **Live monitoring, call reporting and routing** — Monitor live agent and queue activity, report on calls, and configure an agent's call routing.
  - `GET /v1/manager/live`, `GET /v1/manager/agents/live`, `GET /v1/manager/queues`, `GET /v1/manager/queues/{queue_id}`, and `GET /v1/manager/reporting/calls`
  - `PUT /v1/manager/agents/{provider_agent_id}/routing` and `POST /v1/manager/agents/{provider_agent_id}/routing:preview`
- [New] **Agent presence** — Set an agent's presence and list agent presences.
  - `PUT /v1/manager/agents/{provider_agent_id}/presence` and `GET /v1/manager/presences`

## 2026-10-20 Sharing API

- [New] **List sharing configurations** — `GET /v1/sharing/configurations:list` lists sharing configurations.

## 2026-10-20 Snapshot API

- [New] **Skipped org snapshots** — Scheduled org snapshots can now be skipped. Be prepared for the new `skipped` status.
  - `last_status` on `GET` and `PUT /v1/org-snapshot-schedule` can return `skipped`, together with a new optional `last_status_reason` field
- [Minor] `DELETE /v1/snapshots/{id}` can respond with `409` when a conflicting operation is in progress

## 2026-10-19 Customer Portal API

- [New] **Portal copilot access** — Check access to the portal copilot and control its visibility.
  - New `GET /v2/portal/copilot/access` endpoint
  - New optional `feature_settings.portal_copilot_visibility` field, accepted when creating or updating portal configurations and returned wherever they are read

## 2026-10-19 Pricing API

- `fields` is no longer accepted on `POST /v1/public/catalog` (breaking)
- [Changed] The required `warnings` field was removed from the `POST /v2/public/catalog` response

## 2026-10-19 Notification Template Entity

- Notification templates can now have a separate title and message for the end-customer portal through new `portal_title` and `portal_message` fields, which fall back to the regular title and message when empty

## 2026-10-16 Automation API

- Assignment actions can now require skills from their assignees through new optional `actions[].config.required_skills` and `actions[].config.required_skills_match_mode` fields — accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows and executions are read

## 2026-10-16 Design Builder API

- New `POST /v1/designs/generate` endpoint was added for generating a design

## 2026-10-16 Integration Toolkit API

- Import validation can now report the new issue codes `UNIQUE_ID_NOT_IN_SCHEMA` and `VALID_FROM_NOT_MAPPED`, and issue attributes carry a new optional `entity` detail — returned by all `/v2/erp/imports` endpoints, so consumers must be prepared for these additional issue codes

## 2026-10-16 Workflows Definition API

- Task conditions in flow templates can now reference flow runtime and flow trait values through the new `flow_runtime` value for `source.origin` and `flow_trait` value for `source.origin_type`, so consumers reading flow templates must be prepared for these additional values

## 2026-10-15 Entity API

- New `GET /v1/entity:importHistory` endpoint was added for listing past entity imports, and imports now report their progress through new optional `phase`, `started_at`, `heartbeat_at`, `finished_at`, and `issues` fields
- `failure_code` on `POST /v1/entity:import` and `GET /v1/entity:import:latest` can now return new values such as `dry_run_required`, `dry_run_expired`, `dry_run_mismatch`, `import_too_large`, and `token_expired`, so consumers must be prepared for these additional failure codes
- New `GET /v1/entity/{slug}/{id}/summary` endpoint was added for reading a summary of an entity
- Entity schemas can now require a comment on changes through a new optional `require_change_comment` field — accepted on `PUT /v1/entity/schemas/{slug}` and returned wherever entity schemas are read

## 2026-10-15 GenAI API

- `GET /v1/genai/thread/{threadId}/info`, `GET` and `POST /v1/genai/entity/{slug}/{entity_id}/summary`, and `POST /v1/genai/portal/getDesign` endpoints were removed without deprecation (breaking)

## 2026-10-15 Message API

- New `GET /v1/message/threads/{id}/summary` endpoint was added for reading a summary of a message thread

## 2026-10-15 Pricing API

- Variant conditions on `POST /v1/conditional-pricing/{slug}/entities/{entity_id}/variants:list` and `POST /v1/conditional-pricing/{slug}/entities/{entity_id}/variants:tree` now use the new `ContextConditionValue` and `PostalCodeFilter` shapes; the previous `PostalCodeCity` and `ConditionPredicate` shapes are no longer accepted in `conditions` (breaking)

## 2026-10-15 Core Entities

- Coupon, Price, Product, and Tax entities can now carry footnotes through a new `footnotes` field

## 2026-10-14 Entity API

- New `GET /v1/entity:wipeJobs` endpoint was added for listing entity wipe jobs
- `POST /v1/entity:wipeAllEntities` now accepts at most 90 `schemas` per request (breaking) and can respond with `409` when a wipe is already in progress

## 2026-10-14 Integration Toolkit API

- New `GET /v3/erp/updates/events`, `GET /v3/erp/updates/events/{event_id}`, and `GET /v3/erp/updates/correlations` endpoints were added for tracking submitted ERP update events and their correlations, including whether a correlation is `complete` and its `errors_total`
- ERP updates can now be processed interactively: `POST /v3/erp/updates/events` accepts new optional `interactive`, `events[].interactive`, and `correlation_complete` fields, use cases accept a new optional `configuration.interactive` field, and the `/v1`, `/v2`, and `/v3` `erp/updates/events` endpoints now return a `correlation_id` together with each result's `interactive` flag and `lane`
- New `POST /v2/integrations/{integrationId}/monitoring/runs/completion` endpoint was added for reporting the completion of a monitoring run
- `group_id` and `events[].group_id` on `POST /v3/erp/updates/events` must now be non-empty and contain only printable characters without spaces
- `code` on monitoring events, associated events, and trace spans is no longer always a string, so consumers must handle other value types
- ERP update submissions on the `/v1`, `/v2`, and `/v3` `erp/updates/events` endpoints now return a new optional `correlation_close` field, v3 events and correlations report omitted entities through a new optional `entities_omitted` field, and monitoring events, associated events, and trace spans can now report the new `PROCESSING_STATE_LIMIT` code, so consumers must be prepared for this additional value

## 2026-10-13 Automation API

- `actions[].config.candidate_group` on automation flows is now deprecated in favour of the new optional `actions[].config.candidate_pool` field — accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows and executions are read
- Automation bulk jobs can now be restarted: `PATCH /v1/automation/executions/bulk-jobs/{job_id}` accepts the new `RESTART` value for `action` and no longer requires `task_token`, and bulk jobs report their restarts through new optional `restart_count`, `restarted_at`, and `last_error` fields
- Bulk jobs now report execution statistics through new optional `execution_stats` and `execution_summary_truncated` fields, and `GET /v1/automation/executions/bulk-jobs/{job_id}` accepts a new optional `include_execution_summary` query parameter

## 2026-10-13 Email Settings API

- New `POST /v2/outlook/mailbox/{email}/sync/cancel` endpoint was added for cancelling a running mailbox sync
- Outlook mailboxes can now be synced for the last 3 months, 6 months, or year: `mailboxSyncTimeframe` on `POST /v2/outlook/mailbox/connect` and `timeframe` on `POST /v2/outlook/mailbox/{email}/sync` accept the new `3m`, `6m`, and `1y` values, which are also returned by the sync and `GET /v2/outlook/mailbox/{email}/sync/status` endpoints, so consumers must be prepared for these additional timeframes

## 2026-10-13 Message API

- Messages can now come with suggested entity links: `GET /v2/message/messages/{id}` returns a new optional `link_suggestions` field, and new `POST /v1/message/threads/{id}/link-suggestions/dismiss` endpoint was added for dismissing suggestions
- `GET /v1/message/threads/{id}/timeline` can now return the new `MessageEntityLinkSuggestedEvent` and `MessageEntityLinkSuggestionDismissedEvent` event types, so consumers must be prepared for these additional events

## 2026-10-13 Workflows Definition API

- Flow template tasks can now have a start date through new optional `tasks[].start_date` and `tasks[].start_date_config` fields, and due dates can now be set relative to it: `due_date_config.type` accepts the new `START_DATE` value on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and returns it wherever flow templates are read, so consumers must be prepared for this additional due date type

## 2026-10-13 Workflows Execution API

- Tasks can now have a start date through new optional `start_date` and `start_date_config` fields, returned wherever flow executions and tasks are read, and due dates can now be set relative to it: `due_date_config.type` accepts the new `START_DATE` value on the execution, phase, and task create/update endpoints and returns it wherever flow executions, phases, and tasks are read, so consumers must be prepared for this additional due date type

## 2026-10-12 Identity API

- New `GET /v1/identity/operator/clients/{client_id}/organizations/{org_id}/users/{user_id}:subject` endpoint was added for reading the subject of a user in an organization
- `partner_account` was removed from operator client organizations: it is no longer accepted on `POST /v1/identity/operator/clients/{client_id}/organizations` and `PUT /v1/identity/operator/clients/{client_id}/organizations/{org_id}` and no longer returned by any operator client organization endpoint (breaking)

## 2026-10-12 Validation Rules API

- Rule conditions now use the new `ValueReference` shape for dynamic values: `ContextValue` and `EnvironmentValue` are no longer accepted for `conditions[].value.adjust.value` and `conditions[].applies_when.value` on `POST /v1/validation-rules` and `PATCH /v1/validation-rules/{ruleId}`, which now accept `ValueReference` instead (breaking)
- `conditions[].value.offset` on relative date values can now be a value reference instead of only an integer, and its ±36500 limit was removed — returned wherever validation rules are read, so consumers must handle non-integer offsets
- Rule conditions can now use parameters through the new `ParameterValue` shape, accepted for `conditions[].value`, `conditions[].value.min`/`max`, `conditions[].value.adjust.value`, and `conditions[].applies_when.value` on `POST /v1/validation-rules` and `PATCH /v1/validation-rules/{ruleId}` and returned wherever validation rules are read
- `anchor` on relative date values can now be a value reference, and `today` is no longer accepted as `anchor` on `POST /v1/validation-rules` and `PATCH /v1/validation-rules/{ruleId}` (breaking) — consumers must also handle non-string anchors wherever validation rules are read

## 2026-10-12 Workflows Execution API

- Flow executions now carry advanced loops: tasks report their loops through a new optional `tasks[].loops` field and edges their loop through a new optional `edges[].loop_id` field — returned wherever flow executions and tasks are read
- Loop details on flow executions were extended with new optional `loop_source`, `phases[].loop_membership`, `tasks[].loop_membership`, `tasks[].conditions[].loop_outcome`, and `tasks[].loops.*.depth`/`outer_loop_ids`/`target_id` fields, and `tasks[].loop_config` on flow executions and tasks is now deprecated in favour of `tasks[].loops`

## 2026-10-09 Audit Log API

- Audit logs now record actions performed by AI agents: `caller.trigger_type` can return the new `agent` value, so consumers must be prepared for this additional trigger type, and callers report the acting agent and access token through new optional `caller.agent`, `caller.token_id`, `caller.token_name`, and `caller.token_type` fields — returned by `POST /v1/logs` and `GET /v1/logs/{logId}`
- `caller_type` on `POST /v1/logs` is no longer restricted to a fixed set of values and now also accepts a list of caller types

## 2026-10-09 Design Builder API

- Designs can now carry a Spark theme: the design accepts the new `Spark_Theme` shape on `POST /v1/designs` and `PUT /v1/designs/{designId}` and returns it wherever designs are read, and `GET /v1/designs/{designId}/parse` returns a new optional `design.spark_theme` field

## 2026-10-09 Integration Toolkit API

- Import validation can now report the new issue codes `FROM_ROWS_EXPRESSION_FAILED`, `MAPPING_EXPRESSION_FAILED`, and `VALUE_FORMAT_INVALID`, and issues carry new optional `attributes`, `expected`, and `lines` details — returned by all `/v2/erp/imports` endpoints, so consumers must be prepared for these additional issue codes

## 2026-10-09 Query API

- `GET /v2/query/autocomplete` no longer accepts `labels`, `partners`, `purposes`, `sharing_configs`, `tags`, and `workflows` as the `dataset` query parameter (breaking)

## 2026-10-09 Workflows Execution API

- Flows can now be started in bulk: new `POST /v2/flows/executions:bulk-start` endpoint was added for starting many flow executions at once, together with new `GET /v2/flows/bulk-jobs`, `GET /v2/flows/bulk-jobs:active`, `GET /v2/flows/bulk-jobs/{job_id}`, and `PATCH /v2/flows/bulk-jobs/{job_id}` endpoints for tracking and updating bulk jobs
- New `POST /v2/flows/bulk-jobs/{job_id}/restart` endpoint was added for restarting a bulk job, and bulk jobs link to their restarts through new optional `restart_of` and `restarted_by` fields. `GET /v2/flows/bulk-jobs` now also returns each job's `entity_ids` and `entity_count`, and an optional `entity_schema`

## 2026-10-09 Ticket Entity

- Tickets can now record consents through a new `consents` field

## 2026-10-09 Core Events

- New `GridPlantRegistrationRequested` and `GridPlantRegistrationProgressed` events were added for plant registration processes, and a new `GridConnectionProgressed` event was added for tracking a grid connection process after it was requested. The Progressed events carry a `stage` describing where the process stands, including a required `stage.workflows` list with the `definition_id`, `status`, current phase, and current task of every workflow on the opportunity
- `GridConnectionRequested` now includes the related business accounts through a new `accounts` field

## 2026-10-08 Access Token API

- New agent authentication endpoints were added under `/v1/access-tokens/agent-auth` for authenticating AI agents: discovery through `GET .well-known/agent-configuration` and `GET .well-known/jwks.json`; agent lifecycle through `POST agent/register`, `agent/introspect`, `agent/reactivate`, `agent/revoke`, `agent/rotate-key`, and `GET agent/status`; user approval through `GET` and `POST approvals/{user_code}`; capabilities through `GET capability/list`, `GET capability/describe`, `POST agent/request-capability`, and `POST capability/execute`; host management through `POST host/revoke` and `host/rotate-key`; and agent management through `GET agents` and `DELETE agents/{agent_id}`
- New `AgentAuthAgent` and `AgentAuthHost` security schemes were added for authenticating agent and host requests

## 2026-10-08 Pricing API

- New `POST /v2/public/catalog` endpoint was added as a new version of `POST /v1/public/catalog`
- Line items can now reference the catalog entry they came from through a new optional `catalog_reference` field — accepted on `POST /v1/order`, `PUT /v1/order/{id}`, `POST /v1/pricing:compute`, and `POST /v1/public/cart:checkout`, and returned wherever line items and pricing details are read

## 2026-10-08 Query API

- Query results now report the queried time range and period comparison through new optional `timeRange` and `comparison` fields — returned by `POST /v1/query:execute`, `POST /v2/query:execute`, and `POST /v2/query/domain/entities:execute`
- The semantic model (`GET /v2/query/semantic-model`) now includes a new required `tables.analytics_datasets` table
- [New] Chart templates can now belong to the new `service` category: `category` on `GET /v2/query/chart-templates` can return `service`, so consumers must be prepared for this additional category

## 2026-10-07 Snapshot API

- New `GET /v1/snapshots/{id}/restores/{index}` endpoint was added for reading a single restore of a snapshot, and `POST /v1/snapshots/{id}:restore` now returns the `restore_index` of the started restore
- `POST /v1/snapshots`, `POST /v1/snapshots:capture-org`, and `POST /v1/snapshots/{id}:restore` can now respond with `409` when a conflicting operation is already in progress

## 2026-10-07 Webhooks API

- Webhook events are now retried automatically: event `status` can return the new `retrying` value, and events report their retry progress through new optional `attempts`, `max_retry_attempts`, and `next_retry_at` fields — returned by `GET /v1/webhooks/configs/{configId}/events`, `GET /v1/webhooks/configs/{configId}/events/{eventId}`, and `POST /v2/webhooks/configs/{configId}/events` (which also accepts `retrying` as a `status` filter), so consumers must be prepared for this additional status

## 2026-10-06 Automation API

- `actions[].config.assignees` on automation flows now supports the new `EntityAssignee` and `EntityAssigneeVariable` assignee types — accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows and executions are read, so consumers must be prepared for these additional assignee types

## 2026-10-06 Entity API

- New `GET /v1/entity:import:latest` endpoint was added for reading the latest entity import, and new `POST /v1/entity:discardImport` endpoint was added for discarding an import
- Entity imports can now be run as a dry run: `POST /v1/entity:import` accepts new optional `dry_run` and `dry_run_job_id` fields, as well as a new optional `unique_key` field
- Entity imports can now trigger automations through a new optional `trigger_automations` field on `POST /v1/entity:import`, and imports report who started them through a new optional `started_by` field

## 2026-10-05 Automation API

- Automation flows can now be triggered by sent emails: a new `SentEmailTrigger` trigger shape is accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows are read, and executions report the new `sent_email` value as their `trigger_event.type` — so consumers must be prepared for these additional trigger and trigger event types

## 2026-10-05 Dashboard API

- Dashboards can now be filtered through a new optional `filters` field, with per-tile `tiles[].filter_settings` — accepted when creating or updating a dashboard and returned wherever dashboards are read
- A new `notes` visualisation was added: `visualisation_id` on dashboard tiles and insights accepts and returns the new `notes` value, so consumers must be prepared for this additional visualisation type

## 2026-10-05 Event Catalog API

- Catalog events can now be changed through a draft version before publishing: new `GET`, `PUT`, and `DELETE /v1/events/{event_name}/version_draft` endpoints for managing the draft and `POST /v1/events/{event_name}/version_draft:publish` for publishing it
- Catalog events now report when they were deprecated through a new optional `deprecated_at` field, and event mappings support a new optional `mapping.payload` field, accepted on `POST /v1/events` and `PUT /v1/events/{event_name}`

## 2026-10-05 Journey Config API

- New `POST /v1/journey/configuration/{id}/external-values` endpoint was added for a journey configuration's external values

## 2026-10-05 Workflows Definition API

- Flow templates now support advanced loops: tasks can define loops through a new optional `tasks[].loops` field and edges can belong to a loop through a new optional `edges[].loop_id` field. Both are accepted on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}`, which also take a new optional `client_supports_adv_loops` query parameter, and both are returned wherever flow templates are read
- `tasks[].loop_config` on flow templates is now deprecated in favour of `tasks[].loops`

## 2026-10-02 Blueprint Manifest API

- New merge plan endpoints were added for reviewing and resolving conflicts before a blueprint is installed: `GET /v3/blueprint-manifest/merge-plans/{merge_plan_id}` with its `resources` and `resources/{resource_key}` sub-resources, `PUT /v3/blueprint-manifest/merge-plans/{merge_plan_id}/resolutions` for setting resolutions, and the `:apply`, `:discard`, `:replan`, `:preview-revert`, and `:revert` actions
- Bulk installs and their targets can now wait for review: `status` returns the new `REVIEW_REQUIRED` value from the `/v3/blueprint-manifest/bulk-installs` endpoints, so consumers must be prepared for this additional status. Bulk installs also report a new `counts.review_required` count, and jobs and targets link to their merge plan through new optional `merge_plan_id` fields
- Blueprint deployments now report their merge plan and whether they can be reverted, through new optional `deployments[].merge_plan_id`, `merge_plan_state`, `merge_snapshot_id`, `revert_until`, and `snapshot_restore_available` fields

## 2026-10-02 Journey Config API

- [New] Journey environment variables now support typed values: `type` on `GET /v1/journey/environment-variables` can return the new `Text`, `Number`, `Boolean`, `List<Text>`, `List<Number>`, and `List<Boolean>` values, with `value` holding a matching scalar or list — so consumers must be prepared for these additional types
- `GET /v1/journey/configuration/{id}/environment` now returns the resolved `variables` together with any `variableErrors`, and can now also be called with portal authentication

## 2026-10-02 Organization API

- New `GET /v2/organization/announcements/active` and `POST /v2/organization/announcements/{announcement_id}/acknowledge` endpoints were added for reading active announcements and acknowledging them

## 2026-10-02 Submission API

- `GET /v1/submission/nonce/{nonce_id}` now responds with an object containing a required `exists` flag and an optional `nonce` instead of returning the nonce directly (breaking)

## 2026-10-01 Blueprint Manifest API

- Blueprint jobs can now fail with the new `workflow_quota_reached` error code when installing would exceed the organization's workflow limit, with new optional `data.current`, `data.max_allowed`, and `data.planned` fields describing the quota — returned wherever blueprint job errors are read, so consumers must be prepared for this additional error code

## 2026-09-30 Blueprint Manifest API

- Email signatures and shared inboxes can now be included in blueprints through the new `email_signature` and `shared_inbox` resource types — accepted when adding blueprint resources and creating exports, and returned wherever blueprint resources, manifests, and jobs are read, so consumers must be prepared for these additional resource types

## 2026-09-30 Email Settings API

- `DELETE /v1/email-settings` now responds with `204` and no content instead of `200`

## 2026-09-30 Integration Address API

- New `GET /v1/integration/location/{country}/enrich` endpoint was added for enriching location data for a country

## 2026-09-30 Permissions API

- Roles can now be scoped to a portal through a new optional `portal_id` field — accepted on `POST /v1/permissions/roles` and `PUT /v1/permissions/roles/{roleId}` and returned wherever roles are read

## 2026-09-29 Entity API

- The `zipcode` and `zipcode_town` values of `conditions[].format` on entity schemas were renamed to `postal_code` and `postal_code_city` — affecting `PUT /v1/entity/schemas/{slug}` and everywhere entity schemas are read (breaking)

## 2026-09-29 Integration Toolkit API

- New `POST /v1/integrations/{integrationId}/outbound/mapping-simulation` endpoint was added for simulating outbound mappings
- [New] Dead-lettered outbound messages can now be redriven with the current mapping re-applied through a new optional `reapply_mapping` field on `POST /v1/integrations/{integrationId}/outbound/messages/dlq/redrive` — redrive results can now return the new `mapping_failed` status together with a `mapping_error`, so consumers must be prepared for this additional status
- `POST /v2/integrations/{integrationId}/monitoring/stats` can now filter by correlation through new optional `correlation_id` and `correlation_ids` fields, and group results by the new `correlation_id` value of `group_by`
- New `GET /v2/erp/imports/{importId}/download` and `GET /v2/erp/imports/{importId}/preview` endpoints were added for downloading and previewing an import
- `validation.entity_details_truncated` was removed from import responses on all `/v2/erp/imports` endpoints (breaking)

## 2026-09-28 Workflows Definition API

- Flow templates can now define how contexts are handled through a new optional `context_settings` field, and automation tasks can attach their output to contexts through a new optional `tasks[].automation_config.output_context.attach_to_contexts` field — both accepted on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and returned wherever flow templates are read

## 2026-09-28 Workflows Execution API

- Flow executions can now be kept in the background: new optional `visibility` and `visible_on` fields control where an execution is shown — accepted on `PATCH /v2/flows/executions/{execution_id}` and returned wherever flow executions are read — and `POST /v2/flows/executions:search` accepts a new optional `include_background` flag for including background executions in the results

## 2026-09-25 Entity API

- New `GET /v1/entity/schemas/{slug}/head` endpoint was added for reading the latest version of an entity schema
- `PUT /v1/entity/schemas/{slug}` now supports safe concurrent updates: new optional `base_version` and `base_updated_at` query parameters name the schema version the update is based on, and the endpoint can respond with `409` when the schema was changed in the meantime

## 2026-09-25 Integration Toolkit API

- `POST /v1/erp/updates/events`, `POST /v2/erp/updates/events`, and `POST /v3/erp/updates/events` can now respond with `429` when too many requests are made

## 2026-09-24 Workflows Execution API

- `loop_config.crt_iterations` and `loop_config.max_iterations` on phases and tasks are now deprecated and will be removed in a future version — affecting everywhere flow executions, phases, and tasks are read

## 2026-09-23 Integration Toolkit API

- [Changed] Conditional entity mappings no longer take `conditional.folds`; the rows a conditional mapping is built from are now described by a new required `conditional.from_rows` instead — affecting use case and integration create/update endpoints, `POST /v1/erp/updates/direct_simulation`, the mapping simulation endpoints, and everywhere use cases and integrations are read
- Import jobs can now fail with the new `CHUNK_TOO_LARGE` error code, and validation reports the new issue codes `CONDITIONAL_TARGET_MODE_UNSUPPORTED` and `GROUPING_KEY_IS_SORT_COLUMN`, replacing `GROUPING_KEY_IS_FOLD_COLUMN` — returned by all `/v2/erp/imports` endpoints

## 2026-09-23 Journey Config API

- Journey steps can now be shown to guest users through a new optional `steps[].guestVisible` field — accepted when creating or updating a journey configuration or revision and returned wherever journey configurations are read

## 2026-09-22 Workflows Definition API

- `edges[].end_type` was removed from flow templates: it is no longer accepted by `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and no longer returned wherever flow templates are read (breaking)

## 2026-09-22 Workflows Execution API

- `edges[].end_type` was removed from flow executions: it is no longer returned wherever flow executions are read (breaking)
- [Changed] Workflow stages can now report that they were never reached: `stages[].status` returns the new `NOT_REACHED` value from `POST /v2/flows/executions:portal-search` and `POST /v2/flows/executions:portal-search-batch` — so consumers must be prepared for this additional status
- Execution contexts now report by which task they were added, and when and by which task they were promoted or demoted, through new optional `contexts[].added_by_task_id`, `contexts[].promoted_at`, `contexts[].promoted_by_task_id`, and `contexts[].demoted_by_task_id` fields — accepted on `POST /v2/flows/executions` and `PATCH /v2/flows/executions/{execution_id}` and returned wherever flow executions are read
- Automations can now write their result into a context through a new optional `automation_config.output_context` field on a task and on the trigger — accepted on `POST /v2/flows/executions`, `POST /v2/flows/executions/{execution_id}/tasks`, and `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` and returned wherever flow executions are read
- Task conditions can now be evaluated against the main context: `tasks[].conditions[].statements[].source.origin_type` returns the new `main_context` value — so consumers must be prepared for this additional value

## 2026-09-21 Automation API

- New `POST /v1/automation/journey-context:usages` endpoint was added for reading where a journey context is used
- Automations can now be executed with inputs for their actions, through a new optional `action_inputs` field — accepted on `POST /v1/automation/executions` and returned wherever executions are read
- Action attachments can now be narrowed down by file name: new optional `actions[].config.attachments[].source_filter.filename` and `source_filter.filename_pattern` fields — accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows and executions are read

## 2026-09-21 Pricing API

- `POST /v1/public/product-recommendations` now reports where a recommendation came from through a new optional `source` field

## 2026-09-21 Workflows Definition API

- New `POST /v1/workflows-definition/journey-context:usages` endpoint was added for reading where a journey context is used
- Automation tasks in a flow template can now ask for a note when they are executed, restrict which closing reasons may be picked, and have the email they send reviewed before it goes out, through new optional `tasks[].automation_config.allow_execution_note`, `automation_config.eligible_closing_reason_ids`, and `automation_config.email_review` fields — accepted on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and returned wherever flow templates are read
- `POST /v1/workflows/definitions` can now respond with `409` when the definition conflicts with an existing one

## 2026-09-21 Workflows Execution API

- The email an automation task sends can now be reviewed before it goes out: new `GET /v2/flows/executions/{execution_id}/tasks/{task_id}/email-preview` endpoint for previewing that email, together with a new optional `automation_config.email_review` field — accepted on `POST /v2/flows/executions`, `POST /v2/flows/executions/{execution_id}/tasks`, and `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` and returned wherever flow executions are read
- Automation tasks can now ask for a note when they are executed and restrict which closing reasons may be picked, through new optional `automation_config.allow_execution_note` and `automation_config.eligible_closing_reason_ids` fields — accepted on `POST /v2/flows/executions`, `POST /v2/flows/executions/{execution_id}/tasks`, and `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` and returned wherever flow executions are read
- `POST /v2/flows/executions/{execution_id}/tasks/{task_id}/automation:run` now accepts an optional request body, and it and `POST /v2/flows/executions/{execution_id}/tasks/{task_id}/schedule/run-now` can respond with `409` when the run conflicts with the current state

## 2026-09-18 Audit Log API

- Audit log records now carry a visibility: a new optional `visibility` field is accepted on `POST /v1/logs` for narrowing a search and returned on each record, and `GET /v1/logs/{logId}` accepts a matching optional `visibility` query parameter

## 2026-09-18 Journey Config API

- [New] Journey environment variables can now hold a list of links: `type` returns the new `List<Link>` value with a matching `value` shape, and `GET /v1/journey/environment-variables` can additionally return a map value shape — so consumers reading `GET /v1/journey/environment-variables` and `GET /v1/journey/configuration/{id}/environment` must be prepared for these additional value shapes

## 2026-09-17 Blueprint Manifest API

- [Changed] The blueprint patch endpoints were removed: `GET` and `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/patches`, `GET /v2/blueprint-manifest/blueprints/{blueprint_id}/patches/{patch_id}`, `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/patches:detect`, `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/patches/{patch_id}:apply`, and `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/patches/{patch_id}/orgs/{org_id}:retry`
- The v2 blueprint install, export, and publish endpoints were removed: `POST /v2/blueprint-manifest/blueprint:install`, `POST /v2/blueprint-manifest/blueprints/{blueprint_id}:export`, and `POST /v2/blueprint-manifest/blueprints:publish` (breaking)
- `POST /v3/blueprint-manifest/blueprints/{blueprint_id}:publish` now accepts optional `name`, `slug`, and `version` fields for the blueprint being published

## 2026-09-17 Document API

- New `POST /v2/templates:validate` endpoint was added for validating a document template

## 2026-09-17 Email Template API

- The `variable_parameters.language` request field of `POST /v1/email-template/templates:replace` and `POST /v1/email-template/templates:replaceAsync` is no longer restricted to `de` and `en`

## 2026-09-16 Entity API

- `GET /v1/entity:autocomplete` now accepts an optional `from` query parameter

## 2026-09-16 File API

- `GET /v1/files/public/{id}/preview` now accepts an optional `keep_original` query parameter

## 2026-09-16 Workflows Execution API

- Task conditions can now be evaluated against the trigger that started the workflow: `tasks[].conditions[].statements[].source.origin_type` returns the new `trigger_source` value, and tasks gained a new optional `automation_config.input_context.trigger_id` naming that trigger — accepted on `POST /v2/flows/executions`, `POST /v2/flows/executions/{execution_id}/tasks`, and `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` and returned wherever flow executions are read
- Flow executions now report the triggers set up for them through a new optional `configured_triggers`, and the trigger that started an execution can be named through a new optional `trigger.trigger_id` — accepted on `POST /v2/flows/executions` and returned wherever flow executions are read

## 2026-09-15 Automation API

- Automation flows can now be triggered by Event Catalog events: a new event catalog trigger shape is accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows are read, `GET /v1/automation/flows` accepts a new optional `trigger_event_name` query parameter for finding the flows a catalog event triggers, and executions report the catalog event as their `trigger_event` — so consumers must be prepared for these additional trigger and trigger event shapes
- Conditions can now be evaluated against the event that started the automation: `conditions[].statements[].source.originType` accepts and returns the new `event` value
- Automations can now loop over the files uploaded in a journey: `loops[].source_type` accepts and returns the new `journey-file-upload` value, together with a new optional `loops[].filter_tags` for narrowing which files are looped over

## 2026-09-15 Entity API

- Schema conditions no longer carry `values`; which values a condition matches is now described by a new optional `options` instead — affecting `PUT /v1/entity/schemas/{slug}` and everywhere schemas are read (breaking)
- Capabilities can now declare which fields they manage through a new optional `managed_fields` field — accepted on `POST /v1/entity/schemas/capabilities`, `PUT /v1/entity/schemas/capabilities/{composite_id}`, and `PUT /v1/entity/schemas/{slug}`, and returned wherever schemas and capabilities are read
- New optional `ui_config.custom_tabs` field added to entity schemas, accepted on `PUT /v1/entity/schemas/{slug}` and returned by the schema read, list and versions endpoints

## 2026-09-15 Pricing API

- Line items can now carry the inputs an external fee was calculated from, through a new optional `external_fees_metadata.inputs` field on a line item and on its item components — accepted on `POST /v1/order`, `PUT /v1/order/{id}`, `POST /v1/pricing:compute`, and `POST /v1/public/cart:checkout`
- `POST /v1/public/integration/{integrationId}/compute-price` now accepts an optional `city` for the address the price is computed for, and reports the `inputs` the computation was based on

## 2026-09-15 User API

- The `language` request field of `POST /v2/users/invite`, `POST /v2/users/invite:resendEmail`, and `POST /v2/users/public/signup` is no longer restricted to `de` and `en`
- `GET /v2/users/public/checkToken` now reports which login methods are available through a new optional `login_methods` field

## 2026-09-15 Workflows Definition API

- Task conditions can now be evaluated against the trigger that started the workflow: `tasks[].conditions[].statements[].source.origin_type` accepts and returns the new `trigger_source` value, and tasks gained a new optional `automation_config.input_context.trigger_id` naming that trigger — accepted on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and returned wherever flow templates are read

## 2026-09-15 Asset Entity

- New `_purpose` attribute added to the `asset` entity, carrying the list of purpose ids an asset is assigned to

## 2026-09-14 AI Agents API

- Agents can now be made available on a website: `availability` accepts the new `website` value, together with a new optional `domain` naming the website the agent answers on — both accepted on `POST /v1/agents` and `PUT /v1/agents/{agent_id}` and returned wherever agents are read, and `website` is also accepted by the `availability` query parameter of `GET /v1/agents`
- `PUT /v1/agents/{agent_id}` can now respond with `404` when the agent does not exist and `409` when the update conflicts with the current state

## 2026-09-14 App API

- `PATCH /v1/app/{appId}` can now respond with `400` when the request cannot be processed

## 2026-09-14 Blueprint Manifest API

- Blueprint validation was removed: `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/validate` was removed after deprecation, `POST /v2/blueprint-manifest/blueprints/{blueprint_id}:export` no longer accepts the `validate` request field, and the `validate` job type is no longer returned by `GET /v2/blueprint-manifest/jobs`, `GET /v2/blueprint-manifest/jobs/{job_id}`, and `POST /v2/blueprint-manifest/jobs/{job_id}:cancel` (breaking)

## 2026-09-14 Workflows Definition API

- Journey tasks can now have their journey prefilled by AI, through a new optional `journey.ai_prefill` field — available on the regular, ECP, and installer journey configuration of a task, accepted on `POST`/`PUT /v1/workflows/definitions`, `POST /v2/flows/templates`, and `PUT /v2/flows/templates/{flowId}`, and returned wherever workflow definitions and flow templates are read
- Flow templates gained new optional `stages` for grouping their tasks into stages, `portal_titles` for the titles shown in the customer portal, `stages[].portal_descriptions` for the descriptions shown there, and `edges[].end_type` — accepted on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and returned wherever flow templates are read
- Journey tasks can now set the label shown on their portal button, through a new optional `journey.portal_button_label` field — available on the regular, ECP, and installer journey configuration of a task, accepted on `POST`/`PUT /v1/workflows/definitions`, `POST /v2/flows/templates`, and `PUT /v2/flows/templates/{flowId}`, and returned wherever workflow definitions and flow templates are read

## 2026-09-14 Workflows Execution API

- Journey tasks can now have their journey prefilled by AI, through a new optional `journey.ai_prefill` field — available on the regular, ECP, and installer journey configuration of a task, accepted on `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` and returned wherever workflow and flow executions are read, together with a new optional `journey_prefill` on the task itself
- Flow executions gained new optional `stages` for grouping their tasks into stages, with each task reporting the stage it belongs to through a new optional `stage_id`, and a new optional `edges[].end_type` — returned wherever flow executions are read
- Flow executions and their stages now report the titles and descriptions shown in the customer portal through new optional `portal_titles`, `stages[].portal_names`, and `stages[].portal_descriptions` fields — returned wherever flow executions are read, including `POST /v2/flows/executions:portal-search` and `POST /v2/flows/executions:portal-search-batch`
- Journey tasks now carry the label shown on their portal button, through a new optional `journey.portal_button_label` field — available on the regular, ECP, and installer journey configuration of a task, accepted on `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` and returned wherever workflow and flow executions are read

## 2026-09-11 Automation API

- Automation assignment actions can now pick an assignee by skill: new optional `config.match_user_skills`, `config.required_skill_categories`, and `config.skill_match_mode` fields — accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows and executions are read

## 2026-09-11 Dashboard API

- New `GET /v1/dashboard/dashboards/quota` endpoint added for reading the dashboard quota of an organization
- `POST /v1/dashboard/dashboards`, `PATCH /v1/dashboard/dashboards/{id}`, and `PUT /v1/dashboard/dashboards/{id}` can now respond with `403`

## 2026-09-11 Environments API

- Environments can now hold a list of values: the `type` of an environment accepts the new `List` value with a matching `value` shape, and the type of the entries is reported through a new optional `item_type` — accepted on `POST /v1/environments` and `PUT /v1/environments/{key}` and returned wherever environments are read

## 2026-09-11 Workflows Execution API

- `POST /v2/flows/executions` can now respond with `503` when a workflow execution cannot be started at the moment

## 2026-09-10 Access Token API

- Access tokens can now identify a contact: `POST /v1/access-tokens` accepts a new set of contact identification parameters, the new `contact_identification` value is returned as `token_type` wherever access tokens are read and accepted by the `token_type` query parameter of `GET /v1/access-tokens`, and such tokens report new optional `contact_id` and `allowed_operations` fields
- New `GET /v1/access-tokens/contact-identification/.well-known/jwks.json` and `GET /v1/access-tokens/contact-identification/.well-known/openid-configuration` endpoints added for verifying contact identification tokens

## 2026-09-10 App API

- App hooks can now run on a custom interval: the `intervals` of a component's hook configuration accept the new `custom` value, accepted on `POST`/`PATCH /v1/app-configurations/{appId}/versions/{version}/components` and returned wherever apps and app configurations are read

## 2026-09-10 Event Catalog API

- Catalog events can now be managed through the API: new `POST /v1/events` for creating an event, `PUT /v1/events/{event_name}` for replacing it, `DELETE /v1/events/{event_name}` for removing it, `POST /v1/events/{event_name}:preview` for previewing what it would produce, and `POST /v1/events/{event_name}:publish` for publishing it
- Catalog events report new optional `api_trigger`, `event_origin`, `lineage`, `mapping`, and `entity_operation.purpose_filters` fields, and `automation_trigger_only` and `automation_trigger_seed_node` are no longer read-only — returned by `GET /v1/events`, `GET /v1/events/{event_name}`, and `PATCH /v1/events/{event_name}`
- `PATCH /v1/events/{event_name}` accepts new optional `enabled`, `auto_trigger`, and `success_criteria` fields, and its request body must now be an object (breaking)

## 2026-09-10 Integration Toolkit API

- [Changed] Monitoring events are no longer reported as `skipped`: their `level` takes the new `info` value instead, accepted on `POST /v2/integrations/{integrationId}/monitoring/events` and returned by the monitoring event, associated event, and trace endpoints
- Monitoring statistics follow the same move: `POST /v2/integrations/{integrationId}/monitoring/stats` and `POST /v2/integrations/{integrationId}/monitoring/time-series` now report an `info_count` per bucket and breakdown, while `skipped_count` is deprecated and will be removed in a future version

## 2026-09-09 AI Agents API

- Agent executions can now take a file along: `POST /v1/agents/{agent_id}/execute` and `POST /v1/agents/{agent_id}/execute/stream` accept a new optional `input.attachment`

## 2026-09-09 Configuration Hub API

- Configuration health findings can now be ignored: new `POST /v1/configs/health:ignore` endpoint added, and an ignored finding is reported through new optional `findings[].ignored`, `findings[].ignored_at`, `findings[].ignored_by`, and `findings[].ignored_reason` fields on `GET /v1/configs/health`

## 2026-09-09 File API

- New `POST /v1/files/validations` endpoint added for validating a file

## 2026-09-09 Journey Config API

- New endpoints added for publishing a journey configuration and working with its revisions: `POST /v1/journey/configuration/{id}/publish` for publishing it, `GET /v1/journey/configuration/{id}/publish-state` for reading whether it is published, `GET` and `POST /v1/journey/configuration/{id}/revisions` for listing and creating revisions, and `GET /v1/journey/configuration/{id}/revisions/{revision_id}` for reading a single revision
- A specific revision can now be read through the journey configuration itself: `GET /v1/journey/configuration/{id}` accepts a new optional `revision_id` query parameter and reports which revision was served, and `POST /v1/journey/configuration/{id}/revisions` accepts an optional `revision_name`

## 2026-09-08 App API

- Apps can now ship an external values component: a new `ExternalValuesComponent` shape is accepted on `POST`/`PATCH /v1/app-configurations/{appId}/versions/{version}/components` and returned wherever apps, app configurations, and components are read, so consumers must be prepared for this additional component shape; `GET /v1/app` accepts the matching `EXTERNAL_VALUES` value for its `componentType` query parameter, and app events accept and report it as a `source`

## 2026-09-08 Environments API

- Environments can now hold a link: the `type` of an environment accepts the new `Link` value with a matching `value` shape — accepted on `POST /v1/environments` and `PUT /v1/environments/{key}` and returned wherever environments are read

## 2026-09-08 Integration Toolkit API

- Entity mappings can now be applied conditionally through a new optional `configuration.entities[].conditional` field — accepted when creating or updating a use case or an integration as well as by `POST /v1/erp/updates/direct_simulation` and the mapping simulation endpoints, and returned wherever use cases and integrations are read
- Import validation now reports what it looked at and what went wrong in more detail: new optional `validation.entity_details`, `validation.entity_details_truncated`, and `validation.issues[].subject` fields, together with the new issue codes `SCHEMA_NOT_FOUND`, `SCHEMA_NOT_CONDITIONABLE`, `SCHEMA_DECLARES_NO_CONDITIONS`, `ATTRIBUTE_NOT_IN_SCHEMA`, `ATTRIBUTE_NOT_OVERRIDABLE`, `CONDITION_VALUE_MISSING`, `IS_CONDITIONAL_NOT_CONSTANT`, `GROUPING_KEY_NOT_A_COLUMN`, `GROUPING_KEY_IS_FOLD_COLUMN`, `TIER_BANDS_CONFLICT`, `TIER_ROWS_NOT_GROUPED`, and `VARIANT_VALUE_CONFLICT` — returned by all `/v2/erp/imports` endpoints, where `validation.total_rows` is no longer always present (breaking)

## 2026-09-08 Validation Rules API

- New `DocumentRuleType` validation rule type added — accepted on `POST /v1/validation-rules` and `PATCH /v1/validation-rules/{ruleId}` and returned wherever rules are read, so consumers must be prepared for this additional rule shape

## 2026-09-08 Workflows Definition API

- Workflow tasks can now be broken down into subtasks: new optional `subtasks` and `required` fields on flow template tasks, together with an optional `trigger_mode` of `automatic` or `manual` — accepted on `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` and returned wherever flow templates are read
- Journey tasks can now require the journey to be submitted before the task completes, through a new optional `journey.journey_submission_required` field — available on the regular, ECP, and installer journey configuration of a task, accepted on `POST`/`PUT /v1/workflows/definitions` and `POST`/`PUT /v2/flows/templates`, and returned wherever workflow definitions and flow templates are read
- New optional `on_failure` field added to flow template tasks, controlling what happens when a task fails

## 2026-09-08 Workflows Execution API

- Running workflows now report the new task configuration: optional `subtasks`, `subtask_states`, `required`, `trigger_mode`, and `on_failure` on a task, plus `journey.journey_submission_required` on the regular, ECP, and installer journey of a step or task — returned wherever executions, steps, and tasks are read; `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` additionally accepts `subtask_states` and the ECP and installer `journey.journey_submission_required`
- Tasks that wait for a journey report new optional `journey_submission`, `journey_gate_waived_at`, and `completion_gates_reset_at` fields, and agent tasks a new optional `agent_execution.completion_hold`

## 2026-09-07 Integration Google Maps API

- `GET /v1/geocode-api/coordinates` now accepts an optional `country` query parameter for restricting the lookup to a single country

## 2026-09-04 Metering API

- `POST /v2/metering/readings/prune` can now respond with `413` when the prune request is too large to be processed

## 2026-09-03 Email Settings API

- New `AllowedRecipientDomainsSetting` email setting type added, restricting which recipient domains may be sent to — accepted on `POST /v1/email-settings`, `POST /v1/email-settings/{id}`, and `DELETE /v1/email-settings`, and returned wherever email settings are read, so consumers must be prepared for this additional setting shape

## 2026-09-03 Validation Rules API

- Rule condition values can now reference an environment value instead of only a fixed value: `conditions[].value`, its `min` and `max`, their `adjust.value`, and `applies_when.value` accept an environment value, and `conditions[].value`, `min`, and `max` additionally accept an external value — accepted on `POST /v1/validation-rules` and `PATCH /v1/validation-rules/{ruleId}` and returned wherever rules are read, so consumers must be prepared for these additional shapes

## 2026-09-03 Core Events

- New optional `_automation_chain` field added to all built-in event payloads, listing the automations that led to the event (up to 100 entries) so consumers can detect and break automation loops; it can also be set when triggering an event through the Event Catalog API and is then carried over to the published event and to every event derived from the resulting entity operation

## 2026-09-02 Automation API

- Automation assignment actions can now spread work across a group of candidates: `config.assignment_type` accepts the new `sequential` and `even_distribution` values, together with new optional `config.candidate_group`, `config.fallback`, `config.fallback_assignees`, and `config.reset_interval` fields — accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows and executions are read
- Assignment actions additionally accept a new optional `config.workload_filter` for narrowing which existing workload is counted when picking an assignee

## 2026-09-02 Integration Toolkit API

- Integrations can now carry a new optional `maps` field, accepted on `POST`/`PUT /v1/integrations/{integrationId}` and their v2 counterparts and returned wherever integrations are read

## 2026-09-01 Automation API

- The `language_code` field of an automation action's configuration is no longer restricted to `de` and `en` — affecting `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` as well as everywhere flows and executions are read
- Automation actions can now be pointed at entities through an entity graph: a new optional `config.graph_context` field describing the graph and its nodes, where every node can be marked `optional` — accepted on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}` and returned wherever flows and executions are read

## 2026-09-01 File API

- The file upload endpoints (`POST /v1/files`, `POST /v1/files/upload`, `POST /v1/files/public/upload`, `POST /v2/files`, and `POST /v2/files/upload`) can now respond with `422` when the upload cannot be processed

## 2026-09-01 Integration Toolkit API

- [Changed] The entity sync status endpoint moved from `GET /v1/entities/{entityId}/sync-status` to `GET /v1/integrations/entities/{entityId}/sync-status`; the old path was removed without deprecation

## 2026-09-01 Journey Config API

- New `GET /v1/journey/configuration/{id}/environment` endpoint added for reading the environment of a journey configuration
- New `GET /v1/journey/environment-variables` endpoint added for listing the environment variables available to journeys
- The `settings.embedOptions.lang` field is no longer restricted to `de`, `en`, and `fr` — affecting the journey configuration create and update endpoints in v1 and v2

## 2026-09-01 Partner Directory API

- The `language` request field of `POST /v2/partners/{id}/invite` and `POST /v2/partners/{orgId}/users` is no longer restricted to `de` and `en`

## 2026-09-01 Meter Counter Entity

- New `ma_lo_id` attribute added to the `meter_counter` entity, carrying the Marktlokation ID of a register

## 2026-08-31 Blueprint Manifest API

- `POST /v2/blueprint-manifest/jobs/{job_id}:continue` no longer accepts the `resources_to_ignore` and `sync_notes` request fields; the request body now takes the same installation options as the install endpoints (breaking)
- Blueprint installations can now ask for a fresh authentication: jobs report a new `REAUTH_REQUIRED` status wherever jobs and manifests are read, and `POST /v3/blueprint-manifest/blueprint:install` accepts a new optional `session_credentials` field
- The `language` request field of `POST /v1/blueprint-manifest/jobs/{job_id}:exportManifest` is no longer restricted to `de` and `en`

## 2026-08-31 Environments API

- Environment values are no longer text-only: the `type` of an environment accepts the new `Text`, `Number`, `Boolean`, `Map`, and `JSON` values, and its `value` is no longer always a string but takes the shape matching the type — affecting `POST /v1/environments` and `PUT /v1/environments/{key}` as well as everywhere environments are read (breaking)
- `PUT /v1/environments/{key}` can now respond with `409` when the environment conflicts with the current state

## 2026-08-28 App API

- App hooks can now run yearly: the `intervals` of a component's hook configuration accept the new `P1Y` value, accepted on `POST`/`PATCH /v1/app-configurations/{appId}/versions/{version}/components` and returned wherever apps and app configurations are read

## 2026-08-28 Automation API

- Automation flows can now be triggered by relation changes: trigger operation types accept the new `relationsAdded`, `relationsRemoved`, `relationsDeleted`, `relationsSoftDeleted`, and `relationsRestored` values on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}`, and executions report them in `trigger_event.operation_type`
- Automation actions can now wait for a journey submission through new optional `config.journey_id` and `config.wait_for_journey_submission` fields, accepted when creating or updating a flow and returned wherever flows and executions are read; a waiting execution additionally reports a `workflow_wait_context`
- Executions started from a workflow now report who triggered it through a new optional `workflow_context.trigger_user_id` field, accepted on `POST /v1/automation/executions` and returned wherever executions are read

## 2026-08-28 Billing API

- Pricing configuration history entries now report the installment amount through a new optional `installment_amount` field, returned by `GET /v1/billing/billing_accounts/{id}/configuration_history`, `GET /v1/billing/billing_accounts/{id}/pricing_information`, `GET /v1/billing/contracts/{id}/configuration_history`, and `GET /v1/billing/contracts/{id}/pricing_information`

## 2026-08-28 Entity API

- The `variant_overridable` field of schema attributes and capabilities was removed and replaced by a new optional `overridable_attribute` field — affecting the schema, attribute, and capability endpoints in v1 and v2, in both requests and responses (breaking)

## 2026-08-28 Workflows Execution API

- Workflow tasks can now be set to wait for a journey submission through new optional `automation_config.journey_id`, `automation_config.wait_for_journey_submission`, and `automation_config.journey_execution` fields, accepted on `POST /v2/flows/executions`, `POST /v2/flows/executions/{execution_id}/tasks`, and `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}`, and returned wherever executions and tasks are read
- Workflow steps and tasks report a new `WAITING_FOR_JOURNEY_SUBMISSION` status while they wait, returned by all execution, step, and task endpoints and accepted when creating or updating a step or task

## 2026-08-27 App API

- App versions can now carry release notes through a new optional `changelog` field on `PATCH /v1/app-configurations/{appId}/versions/{version}`, and `POST /v1/app-configurations/{appId}/versions/{sourceVersion}/clone-to/{targetVersion}` accepts an optional request body for setting them while cloning

## 2026-08-27 Entity API

- `POST /v1/entity/schemas/{slug}/freeze` and `POST /v1/entity/schemas/{slug}/unfreeze` are deprecated and will be removed in a future version
- The `latest` query parameter of the schema read and list endpoints is deprecated, as are the `frozen`, `latest`, and `frozen_version` fields of schema responses

## 2026-08-27 Permissions API

- Grant conditions gained two new types, `NotEqualsCondition` and `NotEqualsCurrentUserCondition`, for granting access when a value does not match — accepted on `POST /v1/permissions/roles` and `PUT /v1/permissions/roles/{roleId}` and returned wherever roles and grants are read
- Grant conditions accept a new optional `attributes` list for applying a condition to several attributes at once; a condition's `values` must now contain at least one entry (breaking)

## 2026-08-27 Targeting API

- New `GET /v1/campaign/{campaign_id}/email-stats` endpoint added for reading the email delivery statistics of a campaign, reporting how many recipients unsubscribed, opened, and clicked, together with the total number of opens and clicks
- Campaign recipients now report how their email was delivered through new optional `email_status`, `email_status_updated_at`, `email_send_error`, `email_bounce_type`, `email_bounce_subtype`, `email_bounce_reason`, `email_complaint_type`, `email_unsubscribed_at`, and `message_entity_id` fields, returned wherever recipients are read; `GET /v1/campaign/{campaign_id}/recipients` additionally accepts an `email_status` query parameter for filtering by it
- Campaign recipients also report how they engaged with the email through new optional `email_open_count`, `email_first_opened_at`, `email_last_opened_at`, `email_click_count`, `email_first_clicked_at`, and `email_clicked_links` fields

## 2026-08-27 Partner Entity

- The `partner` entity now carries a `workflows` overview, reporting the workflows running on a partner together with their status, progress, phases, and current task

## 2026-08-27 Event: Customer Request Submitted

- The event now also carries the meter of a ticket and its counters — new optional `meter` and `meter_counters` nodes, so consumers can resolve counter identifiers such as `external_id` from the event itself; both are absent for customer requests created from a journey

## 2026-08-26 App API

- App event search (`POST /v1/app-configurations/{appId}/events`) now accepts an optional `filters.search` term for searching events and an optional `pagination.before` cursor for paging backwards; both are echoed back in the `query` of the response
- Apps can now be configured through options: a new optional `options` list accepted on `PATCH /v1/app-configurations/{appId}/versions/{version}` and returned wherever apps and app configurations are read, where every returned option reports whether it is `configured`, `lifted`, `sensitive`, and when its value was last changed (`value_updated_at`); components declare through a new optional `uses_options` flag that they read those options, and accept `options.sensitive` on `POST`/`PATCH /v1/app-configurations/{appId}/versions/{version}/components`
- New `POST /v1/app/{appId}/options/resolve` endpoint added for resolving the configured option values of an app
- The `secrets` field of app functions is deprecated and will be removed in a future version

## 2026-08-26 Configuration Hub API

- New endpoints added for the health of an organization's configuration: `GET /v1/configs/health` for reading the current health, `POST /v1/configs/health:scan` for starting a new scan, `POST /v1/configs/health:cleanup` for cleaning up what a scan reported, and `POST /v1/configs/health:coverage-request` for requesting coverage of a configuration that is not checked yet

## 2026-08-26 Entity API

- `POST /v1/entity:graph` now accepts an optional `filter` per graph node, for narrowing which entities that node matches

## 2026-08-26 Integration Toolkit API

- New `GET /v1/entities/{entityId}/sync-status` endpoint added for reading how an entity is synced with the connected external system — each reported sync state carries an optional `last_operation` and `last_synced_at`, plus optional `readings_last_event_id`, `readings_last_operation`, and `readings_last_synced_at` for meter readings
- New `POST /v1/erp/updates/direct_simulation` endpoint added for simulating a direct update payload
- Use cases can now be configured for direct updates through a new optional `configuration.direct` field, and `configuration.entities[].fields` is no longer required — accepted when creating or updating a use case or an integration, returned wherever use cases are read, and also accepted by `POST /v1/erp/updates/mapping_simulation` and `POST /v2/erp/updates/mapping_simulation`
- `POST /v3/erp/updates/events` now accepts an optional `correlation_id` per event

## 2026-08-26 Journey API

- New optional `settings.authGate` field added to journey configurations, controlling the authentication a journey requires — accepted when creating and updating a journey configuration in v1 and v2, and returned wherever the journey configuration is read
- The values of `validationRules` may now also be arrays where only single values were returned before, so consumers reading a journey configuration must be prepared for both shapes

## 2026-08-26 Notification API

- `POST /v1/notification/notifications` now accepts an optional `template_id` for creating a notification from a notification template, and an optional `skip_user_resolution` for delivering to the given recipients without resolving them to users first

## 2026-08-26 Workflows Execution API

- `agent_execution` and `agent_execution_id` on a workflow task may now be `null` where an object and a string were previously returned — affecting all flow execution and task responses (breaking)
- New optional `loop_iterations` field added to workflow tasks, reporting how often a looping task ran; tasks and phases additionally report an optional `analytics.skipped_at` when they were skipped, and executions an optional `analytics.started_by_org_id`

## 2026-08-25 Blueprint API

- New `POST /v2/blueprint-manifest/jobs/{job_id}:retry` endpoint added for retrying a blueprint job that did not finish
- Job progress now reports why an individual resource failed through new optional `error_code` and `error_data` fields on `resource_progress` — returned by `GET /v2/blueprint-manifest/jobs`, `GET /v2/blueprint-manifest/jobs/{job_id}`, the job cancel and continue endpoints, and the bulk-install target endpoints in v3

## 2026-08-24 Message API

- Message and thread searches can now be narrowed to a view or to user groups through new optional `view` and `user_groups` fields on `POST /v1/message/messages:search`, `POST /v1/message/threads:searchIds`, `POST /v2/message/threads:search`, and `POST /v1/message/unread:counts` (which takes the view per scope as `scopes.view_id`); the search term `q` is no longer required on the message and thread search endpoints

## 2026-08-21 Integration Toolkit API

- Use case configuration no longer supports `constants`, `lookups`, `params_mapping`, `required_params`, `file_source`, `fan_out.split_expression`, `upload.external_id`, and `upload.success_when` — these fields are no longer accepted when creating or updating a use case or an integration, and are no longer returned by the use case, integration, and use case history endpoints (breaking)
- Request steps of a use case gained two new optional fields: `body_jsonata` for building the request body with a JSONata expression, and `enabled` for switching a single step off; file uploads additionally accept an optional `upload.max_total_bytes` limit
- `POST /v2/erp/imports` now accepts an optional `import_id` to continue working on an existing import, answers with `200` in that case, and can answer with `404` or `409` when the referenced import cannot be used

## 2026-08-21 Message API

- New `POST /v1/message/unread:counts` endpoint added for retrieving the number of unread messages

## 2026-08-21 Workflows API

- Journey tasks can now pass parameters into the journey they open through a new optional `context_parameters` field — available on the regular, ECP, and installer journey configuration of a task, accepted on `POST`/`PUT /v1/workflows/definitions` and `POST`/`PUT /v2/flows/templates`, and returned wherever workflow definitions, flow templates, and running workflow executions and tasks are read; `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}` also accepts it for the ECP and installer journey of a running task

## 2026-08-20 Access Token API

- Access tokens now report when they expire through a new optional `expires_at` field, returned by `GET /v1/access-tokens`, `POST /v1/access-tokens`, and `DELETE /v1/access-tokens/{id}`

## 2026-08-20 Billing API

- [Changed] Configuration history entries are now one of several typed rows distinguished by `change_type` — an installment amount change or a contract pricing change — instead of a single flat shape; the fields that were previously always present (`changed_at`, `created_at`, `entity_id`, `entity_type`, `event_id`, `new_value`, `org_id`, `schema_version`, `source`) and the optional `context`, `effective_at`, `previous_value`, `source_label`, `source_reference`, and `source_system` fields are no longer part of the common row, so consumers must read them from the specific row type — affecting `GET /v1/billing/billing_accounts/{id}/configuration_history`, `GET /v1/billing/contracts/{id}/configuration_history`, and the pricing information endpoints
- Contract pricing changes are now tracked in the configuration history: `change_type` accepts and returns the new `contract_pricing_changed` value, and a new optional `history_change_types` query parameter lets several change types be requested at once on all four configuration history and pricing information endpoints
- Pricing information (`GET /v1/billing/contracts/{id}/pricing_information` and `GET /v1/billing/billing_accounts/{id}/pricing_information`) now returns the full `base_prices` and `working_prices` lists of a contract, reports a `tariff_type` for each base and working price, and accepts a new optional `include_history` query parameter for returning the configuration history along with it

## 2026-08-20 Journey Config API

- New optional `stepperType` field added to journey steps, controlling how a step is presented in the journey stepper — accepted when creating and updating a journey configuration in v1 and v2, and returned wherever the journey configuration is read

## 2026-08-20 Event: Customer Request Submitted

- The event is now triggered from an automation instead of an entity operation — the `operation`, `activity_id`, `activity_type`, and `trigger_entity` fields were removed, and `_event_source` and `_trigger_source_type` are now always `automation` (breaking)
- `ticket`, `event_attachments`, `_trigger_source_type`, and `_trigger_source` are now always present; `event_attachments` is always sent but may be empty when the request carries no files, and `_trigger_source` identifies the automation execution and action that triggered the request

## 2026-08-19 App API

- Apps can now declare `functions` — a new optional list accepted on `PATCH /v1/app-configurations/{appId}/versions/{version}` and returned wherever apps and app configurations are read, together with a new `function` custom action type that lets a component reference one of those functions; `APP_FUNCTION` is accepted as a `componentType` filter on `GET /v1/app` and as an event `source` on `POST /v1/app-events` and `POST /v1/app-configurations/{appId}/events`
- The `sandbox` custom action type was removed — `configuration.type` no longer accepts `sandbox` on `POST`/`PATCH /v1/app-configurations/{appId}/versions/{version}/components` and it is no longer returned on the app, app-configuration, and public component read endpoints (breaking)
- App components can now authenticate with basic auth — `configuration.auth_type` accepts and returns the new `basic` value, so consumers must be prepared for this additional value
- New optional `query` request parameter added to the app proxy endpoints (`GET`/`POST`/`PUT`/`PATCH`/`DELETE /v1/public/app/{appId}/proxy/{proxyName}/{path}`) for passing a query string on to the proxied request

## 2026-08-19 Integration Toolkit API

- New endpoints added for managing the documentation of an integration: `GET /v1/integrations/{integrationId}/documentation` for listing documents, and `GET`/`PUT`/`DELETE /v1/integrations/{integrationId}/documentation/{docId}` for reading, storing, and removing a single document
- New `DELETE /v2/erp/imports/{importId}` endpoint added for deleting an import

## 2026-08-19 Meter Counter Entity

- The megawatt units of the `meter_counter` unit attribute were corrected from `mw` and `mWh` to `MW` and `MWh` — the old lowercase values are no longer accepted (breaking)

## 2026-08-18 Configuration Hub API

- New `POST /v1/configs/sync-jobs/{id}/cancel` endpoint added for cancelling a running configuration sync job

## 2026-08-18 Workflows Execution API

- New optional `match_normalizations` field added to workflow task conditions, reporting the normalizations applied when a condition value is matched — returned by all flow execution and task endpoints

## 2026-08-18 Validation Rules API

- New `ComparisonRuleType` rule type added for validating a value against another value — accepted on `POST /v1/validation-rules` and `PATCH /v1/validation-rules/{ruleId}` and returned wherever rules are read
- New optional `contexts` field added to validation rules, limiting the contexts a rule applies in — accepted when creating and patching a rule and returned by the rule list, read, and used-by endpoints

## 2026-08-18 Meter Counter Entity

- New `digits` and `decimals` attributes added to the `meter_counter` entity, describing the register size of a meter counter

## 2026-08-17 Dashboard API

- New optional `version` field added to dashboards, reporting which dashboard format a dashboard uses — accepted on `POST /v1/dashboard/dashboards` and `PUT /v1/dashboard/dashboards/{id}`, and returned by the dashboard list, read, create, update, patch, and delete endpoints

## 2026-08-15 Entity API

- Schema capabilities can now be configured further: a new optional `variant_overridable` flag controls whether a capability may be overridden per variant, and capability UI hooks accept new optional `default_visible` and `pricing_tier_setting` settings — accepted on `POST /v1/entity/schemas/capabilities`, `PUT /v1/entity/schemas/capabilities/{composite_id}`, and `PUT /v1/entity/schemas/{slug}`, and returned wherever schemas and capabilities are read
- New optional `ui_config.widget_visibility` setting added to entity schemas for controlling which widgets are shown — accepted on `PUT /v1/entity/schemas/{slug}` and returned by the schema read, list, versions, freeze, and unfreeze endpoints

## 2026-08-14 AI Agents API

- New `GET /v1/executions/{execution_id}/feedback` endpoint added for reading the feedback recorded for an agent execution, and `PUT /v1/executions/{execution_id}/feedback` for submitting it

## 2026-08-14 Blueprint API

- New optional `active_restore_job_id` and `active_restore_started_at` fields added to blueprints, reporting a restore that is currently running — accepted on `POST /v2/blueprint-manifest/blueprints` and `PUT /v2/blueprint-manifest/blueprints/{blueprint_id}`, and returned by the blueprint list, read, create, update, and delete endpoints
- Restore results can now report that a resource was kept because another resource depends on it: a new `dependency_protected` value for `reason` together with a new optional `protected_by` field, returned by `GET /v2/blueprint-manifest/jobs`, `GET /v2/blueprint-manifest/jobs/{job_id}`, `POST /v2/blueprint-manifest/jobs/{job_id}:cancel`, and `GET /v3/blueprint-manifest/blueprints/{blueprint_id}/deployments/{job_id}/restore-preview`

## 2026-08-14 Design Builder API

- `DELETE /v1/designs/{designId}` can now answer with `409` when the design cannot be deleted

## 2026-08-14 File API

- New `GET /v1/files/{id}/summary/feedback` endpoint added for reading the feedback given on a file summary, and `PUT /v1/files/{id}/summary/feedback` for submitting it; `GET /v1/files/{id}/summary` now reports an optional `feedback_available` flag
- New optional `file_summary_execution_id` field added to file responses, identifying the summary generation run of a file — returned by `POST /v1/files`, `POST /v2/files`, `GET`/`DELETE /v2/files/{id}`, and `GET /v1/entity/{id}/collections/{collectionSlug}/files`

## 2026-08-14 Integration Toolkit API

- [Changed] `POST /v2/erp/imports` no longer accepts `integration_id` and `use_case_slug` — the import determines its use case itself
- New `POST /v2/erp/imports/{importId}:validate` endpoint added for validating an import before executing it, and `POST /v2/erp/imports/{importId}:suggest-use-cases` for suggesting matching use cases — the suggestion response reports `file_columns` once for the whole import rather than per suggestion, and every suggestion carries the `entity_types` it would create
- [Changed] `POST /v2/erp/imports/{importId}:execute` now accepts an optional request body and answers with `202` instead of `200`, or with `422` when the import cannot be executed; `POST /v2/erp/imports` answers with `201` instead of `202` and accepts a new optional `include_preview` field for returning a preview of the import along with it
- [Changed] Import error reporting changed: `error.type` was replaced by a required `error.code`, `integration_id` is no longer guaranteed, and a new optional `validation.issues` list reports individual validation problems — each issue names the affected `columns` as objects with a required `name` and an optional `entity`, may point at a specific `row`, and no longer always carries a `message` — affecting `GET /v2/erp/imports`, `GET /v2/erp/imports/{importId}`, and the validate, execute, and abort endpoints
- Use case configuration gained a set of new optional fields — `direction`, `constants`, `lookups`, `fan_out`, `file_source`, `upload`, `params_mapping`, `required_params`, `ack_tracking`, and `event_filter` — `response` is no longer required, request steps now also allow the `PUT` and `PATCH` methods, and a new `file_proxy` delivery type was added for forwarding files to an external system; use cases additionally report an optional `changed_by`, and `GET /v1/integrations/{integrationId}/outbound-status` reports an optional `file_proxy` status
- Mapping simulation (`POST /v1/erp/updates/mapping_simulation` and `POST /v2/erp/updates/mapping_simulation`) now always reports a `mode` for each entity update and meter reading update, and adds optional `pricing`, `prune_scope_updates`, and `meter_readings_prune_scope_updates` details

## 2026-08-14 Query API

- New `POST /v2/query/autocomplete:search` endpoint added for autocompleting values while composing a query
- New `GET /v2/query/chart-templates` endpoint added for listing the available chart templates, and `POST /v2/query/chart-templates/{template_id}:resolve` for resolving a template into a runnable query

## 2026-08-13 Automation API

- New `AssignEntityAction` automation action added for assigning an entity from a flow — it can be configured on `POST /v1/automation/flows` and `PUT /v1/automation/flows/{flow_id}`, and is returned wherever actions are read (the flow read, list, search, and batch-get endpoints, the execution endpoints, and `POST /v1/automation/public/executions:resume`)

## 2026-08-12 Blueprint API

- Blueprints now support a new `insight` resource type — it is accepted in `type` and `hard_dependencies` when creating or updating blueprint resources (`POST`/`PUT /v2/blueprint-manifest/blueprints`, the resource create, update, and bulk endpoints, and `POST /v1/blueprint-manifest/jobs:createExport`) and is returned wherever resource and job types are reported, so consumers must be prepared for this additional value

## 2026-08-12 Calendar API

- Calendar events now always return an `is_draft` flag indicating whether the event is still a draft — added to `GET /v1/calendar/events`, `POST /v1/calendar/events`, and `GET`/`PATCH /v1/calendar/events/{event_id}`
- An event can now be cancelled through the new optional `is_cancelled` field on `PATCH /v1/calendar/events/{event_id}`

## 2026-08-12 Deduplication API

- `POST /v1/deduplicate` now returns an object with a `deduplicatedEntities` list instead of a bare array (breaking)
- New `POST /v1/detect-duplicates` endpoint added for finding duplicates of an entity, and `POST /v1/duplicates/dismiss` for dismissing a reported duplicate
- New endpoints added for managing the uniqueness criteria that decide when two entities count as duplicates: `GET`/`POST /v1/uniqueness-criteria` for listing and creating them, and `GET`/`PUT`/`DELETE /v1/uniqueness-criteria/{schema}` for reading, replacing, and removing the criteria of a single schema

## 2026-08-12 Email Settings API

- [Changed] `smtp_port` is now a string instead of an integer in all SMTP connection responses (`GET`/`POST /v2/smtp/connections` and `GET`/`PUT /v2/smtp/connections/{connectionId}`); requests accept both a string and an integer
- New optional `skip_test` query parameter added to `POST /v2/smtp/connections` and `PUT /v2/smtp/connections/{connectionId}` for saving a connection without testing it first

## 2026-08-12 Journey Config API

- Journeys read from the API now always carry an explicit `settings.isActive` flag, indicating whether the journey is accessible to end customers — returned by `GET /v1/journey/configuration/{id}` and `GET /v2/journey/configuration/{id}`; the flag stays optional in request bodies

## 2026-08-11 Automation API

- New optional `workflow_context._automation_chain` field added to automation executions, recording the chain of automations an execution was started from — accepted on `POST /v1/automation/executions` and returned by the execution list, read, search, delete, and `POST /v1/automation/public/executions:resume` endpoints

## 2026-08-11 Design Builder API

- New `POST /v1/designs/{designId}/duplicate` endpoint added for creating a copy of an existing design

## 2026-08-11 Workflows Execution API

- New optional `_automation_chain` field added to flow executions, recording the chain of automations an execution was started from — returned by `POST /v2/flows/executions`, `GET`/`PATCH /v2/flows/executions/{execution_id}`, `POST /v2/flows/executions:search`, and the reconcile-automation endpoint

## 2026-08-10 Blueprint API

- New optional `performed_by` field added to blueprint deployments, identifying who performed a deployment — accepted on `POST /v2/blueprint-manifest/blueprints` and `PUT /v2/blueprint-manifest/blueprints/{blueprint_id}`, and returned by the blueprint list, read, create, update, and delete endpoints

## 2026-08-10 Query API

- The semantic model (`GET /v2/query/semantic-model`) now reports `version` `3`; the value `2` is no longer returned (breaking)
- The `tables.entity_relationships` table was removed from the semantic model and replaced by a new `tables.entity_edges` table (breaking)
- Relationship mechanism values were renamed — `entity_relationships` is now `entity_relation` and `workflow_contexts` is now `workflow_context` (breaking)
- New required `capabilities` and `conventions.workflow_org_id_padding` fields added to the semantic model response
- `columns` on the entity, purpose, and taxonomy tables is now optional and may be absent (breaking)

## 2026-08-10 Targeting API

- New `POST /v1/campaign/{campaign_id}/recipient/{recipient_id}/entity_ui:restore` endpoint added for restoring a dismissed entity UI, together with a new optional `entity_ui_status_before_dismiss` field on recipient responses recording the status a recipient had before being dismissed
- Campaign discovery (`POST /v1/campaign:discover`) now always returns a `dismissed` flag, along with an optional `status_updated_at` timestamp

## 2026-08-10 Workflows Execution API

- New optional `heal_attempts` and `last_heal_attempted_at` fields added to workflow tasks, reporting how often a task was auto-healed and when it was last attempted — returned by all flow execution and task endpoints
- New optional `next_condition_ids` request field accepted on `PATCH /v2/flows/executions/{execution_id}/tasks/{task_id}`, for setting which conditions a task continues to

## 2026-08-10 Event: File Updated

- New `FileUpdated` event added, fired whenever an existing file entity is updated — like `FileCreated` it carries the file attachment reference (entity ID, S3 reference, and file metadata such as filename, MIME type, size, and version index) together with the hydrated file entity, so webhooks can react to changes on a file and receive its content

## 2026-08-09 Query API

- Query results now include an optional `columns` field describing the columns of the returned data, added to the `200` response of `POST /v1/query:execute`, `POST /v2/query:execute`, and `POST /v2/query/domain/entities:execute`

## 2026-08-07 Automation API

- New optional `use_uniqueness_criteria` field added to automation action configuration, accepted on `POST`/`PUT /v1/automation/flows/{flow_id}` and returned wherever actions are read (the flow read, list, search, and batch-get endpoints, the execution endpoints, and `POST /v1/automation/public/executions:resume`)

## 2026-08-06 Blueprint API

- Adding resources to a blueprint (`POST /v2/blueprint-manifest/blueprints/{blueprint_id}/resources` and `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/resources/bulk`) now reports partial failures — new optional `errors`, `total_errors`, `errors_truncated`, and `skipped` fields were added to the response, so a `200` no longer means every requested resource was added

## 2026-08-06 Calendar API

- New `GET`/`PUT`/`DELETE /v1/calendar/working-hours/users/{user_id}` endpoints added for reading, setting, and removing the working hours of a user
- Absence intervals can now originate from working hours — `source` may be `working_hours` on `GET /v1/calendar/absence/users`, `GET /v1/calendar/absence/users/{user_id}`, `POST /v1/calendar/absence:search`, and `POST /v1/calendar/absence:search-now`, and a new optional `working_hours_granularity` parameter controls how finely those intervals are split

## 2026-08-06 Dashboard API

- Dashboards can now be marked as favorites: new `PUT`/`DELETE /v1/dashboard/dashboards/{id}/favorite` endpoints added for marking and unmarking a dashboard, and `GET /v1/dashboard/dashboards/favorites` for listing the favorited ones
- New optional `favorite` and `favorites_first` query parameters added to `GET /v1/dashboard/dashboards` for returning only favorites or listing them first, and a `favorited` flag is now returned on the dashboard list, read, create, update, and delete responses

## 2026-08-06 Entity API

- New optional `adjust_installment` field added to entity schema capabilities — settable via `POST`/`PUT /v1/entity/schemas/capabilities/{composite_id}` and `PUT /v1/entity/schemas/{slug}`, and returned by the schema, capability, available-capability, and blueprint read endpoints

## 2026-08-06 Message API

- Thread timelines (`GET /v1/message/threads/{id}/timeline`) now also report workflow started, thread user assigned, message label added and removed, message entity linked and unlinked, auto-reply sent, and thread moved to inbox, trashed, and restored events, so consumers must be prepared for these additional event shapes in `events[].data`
- New optional `id`, `message_id`, `actor`, `source`, `automated`, and `automation` fields added to timeline events, identifying the event and who or what triggered it

## 2026-08-06 User API

- New optional `parent_production_org_id` field added to `LoginParameters` responses, identifying the production organization a login belongs to — returned by `GET /v1/users/username/{username}:getLoginParameters`, `GET /v2/users/public/username/{username}:getLoginParameters`, and `POST /v2/users/public/passkeys:resolveCredential`

## 2026-08-06 Workflows Execution API

- `automation_execution_id` and `schedule.schedule_id` on workflow tasks may now be `null` where a string was previously guaranteed — affecting all flow execution and task responses (`POST /v2/flows/executions`, `GET`/`PATCH /v2/flows/executions/{execution_id}`, the task create, update, execute, automation-run, reconcile-automation, and schedule run-now endpoints, and `POST /v2/flows/executions:search`) (breaking)

## 2026-08-06 Journey Entity

- New `journeys` relation added to the `journey` entity, letting a journey be linked to other journeys

## 2026-08-05 App API

- New optional `icon_url` field added to apps, returned by `GET /v1/app`, `GET /v1/app/{appId}`, `POST /v1/app/{appId}`, and `POST /v1/app/{appId}/promote-to/{version}`

## 2026-08-05 Automation API

- New `POST /v1/automation/executions:search` endpoint added for searching automation executions

## 2026-08-05 Calendar API

- New `POST /v1/calendar/events/{event_id}/share` and `DELETE /v1/calendar/events/{event_id}/share/{user_id}` endpoints added for sharing a calendar event with a user and for revoking that share
- [Changed] Absence adjustments now carry a `status`, which is required when creating one via `POST /v1/calendar/absence/users/{user_id}/adjustments` and is always returned by the adjustment read, list, create, and update endpoints; an optional `type` field was added alongside it
- New optional `include_busy` parameter added to `GET /v1/calendar/absence/users`, `GET /v1/calendar/absence/users/{user_id}`, `POST /v1/calendar/absence:search`, and `POST /v1/calendar/absence:search-now`, including busy time from users' calendars in the returned intervals

## 2026-08-05 Workflows Definition API

- Flow template search (`POST /v2/flows/templates:search`) now supports sorting by `name`, `id`, and `enabled` in addition to the previously available `sort_by` values

## 2026-08-04 App API

- New `widget` app component type added — `configuration.type` now accepts `widget` on `POST`/`PATCH /v1/app-configurations/{appId}/versions/{version}/components` and returns it on the app, app-configuration, and public component read endpoints

## 2026-08-04 Pricing API

- New `GET /v1/conditional-pricing/{slug}/condition-sets` endpoint added, returning the condition sets defined for a conditional pricing
- The `tax` field on line item taxes now also accepts and returns the `Tax` and `TaxItem` object shapes, in addition to the previously supported ones — affecting `POST /v1/order`, `PUT /v1/order/{id}`, `POST /v1/pricing:compute`, `POST /v1/public/cart:checkout`, and the public external-catalog and product-recommendation endpoints (breaking for consumers that assume a fixed shape for `tax`)

## 2026-08-03 User API

- New optional `passkeys_registered` field added to `LoginParameters` responses, indicating whether the user already has a passkey registered — returned by `GET /v1/users/username/{username}:getLoginParameters`, `GET /v2/users/public/username/{username}:getLoginParameters`, and `POST /v2/users/public/passkeys:resolveCredential`

## 2026-08-01 Integration Toolkit API

- New endpoints added for importing data from an ERP system: `GET`/`POST /v2/erp/imports` for listing and creating an import, `GET /v2/erp/imports/{importId}` for reading a single import, `POST /v2/erp/imports/{importId}:execute` for starting it, and `POST /v2/erp/imports/{importId}:abort` for stopping one that is still running

## 2026-07-31 Entity API

- New optional `variant_overridable` field added to entity schema attributes — settable via `POST`/`PUT /v1/entity/schemas/attributes/{composite_id}`, `PUT /v1/entity/schemas/{slug}`, and the capability endpoints, and returned by the schema, capability, and blueprint read endpoints — marking whether an attribute may be overridden per entity variant
- New optional `conditions` field added to entity schemas, accepted on `PUT /v1/entity/schemas/{slug}` and returned by the schema read, list, versions, freeze, and unfreeze endpoints

## 2026-07-31 Workflows Definition API

- New optional `keep_task_automations_in_sync` field added to flow templates, accepted on `POST`/`PUT /v2/flows/templates/{flowId}` and returned by the template read, list, search, and duplicate endpoints

## 2026-07-31 Workflows Execution API

- New `POST /v2/flows/executions:portal-search-batch` endpoint added for running several portal execution searches in one request; the request body takes a required `entities` array (the `entity_ids` and `entity_schema` fields it briefly accepted are no longer part of it)

## 2026-07-30 Blueprint API

- New `POST /v3/blueprint-manifest/blueprints:pre-install` endpoint added for checking what a blueprint installation would do before actually starting it

## 2026-07-30 Journey Config API

- The journey `settings.savingProgress` fields were renamed: `savingMode` is now `mode` and `supportedVersion` is now `supportedRevision`. The old names are no longer accepted on `POST`/`PUT /v1/journey/configuration` and are no longer returned by the v1 journey configuration endpoints (breaking)
- `settings.savingProgress` is now also supported on the v2 journey configuration endpoints — accepted by `POST`/`PUT /v2/journey/configuration` and returned by `GET /v2/journey/configuration/{id}` and the v2 create, update, and patch responses

## 2026-07-30 Pricing API

- New optional `fields` request property added to `POST /v1/catalog` and `POST /v1/public/catalog`, limiting the catalog response to the listed fields

## 2026-07-30 User API

- New optional `totp_enabled` field added to users, showing whether two-factor authentication is set up for a user; it is returned by the user and group read endpoints (`GET /v2/users`, `/v2/users/me`, `/v2/users/{id}`, `/v2/users/{id}/groups`, the invite endpoints, and the `/v1/groups` endpoints) and can be set to `false` via `PATCH /v2/users/{id}` to turn two-factor authentication off for that user

## 2026-07-29 Workflows Execution API

- New `POST /v2/flows/executions:portal-search` endpoint added for searching flow executions exposed to the customer portal; the request requires an `audience` field, which accepts `all` alongside the individual audience values

## 2026-07-28 Entity API

- New `POST /v1/entity:abortImport` endpoint added for aborting an entity import that is still running

## 2026-07-27 App API

- New optional `change_mode` and `delete_contact` fields added to portal extension hook configuration — settable via `POST`/`PATCH /v1/app-configurations/{appId}/versions/{version}/components` and returned by the app, app-configuration, and public component read endpoints

## 2026-07-27 Blueprint API

- Blueprints can now carry notes: new `POST /v2/blueprint-manifest/blueprints/{blueprint_id}/notes`, `PATCH /v2/blueprint-manifest/blueprints/{blueprint_id}/notes/{note_id}`, and `DELETE /v2/blueprint-manifest/blueprints/{blueprint_id}/notes/{note_id}` endpoints added for adding, editing, and removing a note, and a `notes` field is now accepted when creating or updating a blueprint (`POST`/`PUT /v2/blueprint-manifest/blueprints`) and returned on the blueprint read, list, create, update, and delete responses; each note also carries an `updated_at` timestamp
- New optional `sync_notes` install option added to `POST /v2/blueprint-manifest/blueprint:install`, `POST /v3/blueprint-manifest/blueprint:install`, `POST /v3/blueprint-manifest/bulk-installs`, and `POST /v2/blueprint-manifest/jobs/{job_id}:continue`, controlling whether blueprint notes are carried over during installation

## 2026-07-27 Integration Toolkit API

- Passing `group_id` on events is now supported for parallelization within a batch of events in `POST /v3/erp/updates/events`
- `POST /v1/integrations/{integrationId}/events/replay` responses now always include `replayed` and `results`, reporting how many events were replayed and the outcome for each one

## 2026-07-26 Blueprint API

- New `POST /v3/blueprint-manifest/blueprints/{blueprint_id}/deployments/{job_id}:health-check` and `GET /v3/blueprint-manifest/blueprints/{blueprint_id}/deployments/{job_id}/health-report` endpoints added for starting a health check on a blueprint deployment and reading the resulting health report

## 2026-07-26 Email Settings API

- New endpoints added for managing custom SMTP connections: `GET`/`POST /v2/smtp/connections` for listing and creating connections, `GET`/`PUT`/`DELETE /v2/smtp/connections/{connectionId}` for reading, updating, and removing a single connection, and `POST /v2/smtp/connections/{connectionId}/test` for verifying that a connection works
- New endpoints added for managing the sender addresses used with those connections: `GET`/`POST /v2/smtp/senders` for listing and adding senders, and `DELETE /v2/smtp/senders/{email}` for removing one

## 2026-07-25 Integration Toolkit API

- New `POST /v2/integrations/{integrationId}/monitoring/external-events` and `GET /v2/integrations/{integrationId}/monitoring/traces/{correlationId}` endpoints added for reporting externally-observed events into integration monitoring and for reading the full trace belonging to one correlation ID
- New optional `correlation_id` field added to ERP update events (`POST /v1/erp/updates/events` and `POST /v2/erp/updates/events`) and returned for each event on `POST /v1/integrations/{integrationId}/events`, letting an event be tied to a monitoring trace

## 2026-07-24 Integration Previous Provider API

- New `GET /v2/integration/{type}/providers` endpoint added, listing the available previous providers for a given integration type

## 2026-07-22 Message API

- New optional `inbox_id` field added to `POST /v1/message/threads:searchIds`, limiting the returned thread IDs to threads in that inbox

## 2026-07-22 Metering API

- New `POST /v2/metering/readings/prune` endpoint added for removing meter readings

## 2026-07-21 Notification API

- New optional `allowed_channels` field (`email`, `in_app`) added when creating notifications and returned on notification reads; it caps which delivery channels a notification may use, with actual delivery being the intersection of this list and each recipient's own channel preferences (an empty array suppresses all delivery)

## 2026-07-16 Entity API

- Entity data can now be returned with PII removed: an optional `anonymize` query parameter was added to the entity read endpoints (`GET /v1/entity/{slug}/{id}` and its v2/v3 variants, plus the `activity`, `changesets`, `relations`, `/v1/entity/activity/{id}`, and `/v1/entity:autocomplete` operations), and an optional `anonymize` request-body flag was added to `POST /v1/entity:search`, `:list`, and `:export`; when `true`, identifiers such as names, emails, phone numbers, and IBANs are replaced with deterministic pseudonyms (anonymization is forced regardless of the flag when the access token was created with `anonymize: true`)
- New optional `data_classification` field (`pii` or `public`) added to every entity schema attribute type — returned by the schema endpoints and settable via `POST /v1/entity/schemas/attributes` — where `pii` always anonymizes the attribute value in anonymized responses and `public` never does, overriding the built-in defaults

## 2026-07-16 File API

- New `GET /v1/files/{id}/text` endpoint added, returning the plain-text representation of a file entity (`FileText`); its `status` is `ready` (text available), `not_ready` while the text is still being prepared, or `unsupported` when text is unavailable for the file or organization

## 2026-07-15 Access Token API

- New optional `anonymize` flag added when creating access tokens (`POST /v1/access-tokens`, including the app-token and assume-token variants); when `true`, all entity data returned to the token is PII-anonymized and the bearer cannot turn it off — the flag is also returned on token list, create, and delete responses

## 2026-07-15 Blueprint API

- New `POST /v3/blueprint-manifest/blueprints/{blueprint_id}:publish` endpoint added for starting an asynchronous V3 blueprint publication

## 2026-07-15 Customer Portal API

- New `POST /v2/portal/contract/{id}/resolve-templates` endpoint added — a POST variant of get-contract that accepts Handlebars templates and returns their resolved output per related meter (`templates_output`)

## 2026-07-15 Journey Config API

- `POST /v1/journey/document:generate` now accepts an optional `context_entity_id`, resolving entity and relational template variables against that entity when generating the document

## 2026-07-14 Message API

- New `POST /v2/message/threads:workload` endpoint added, returning the number of open threads assigned directly to each of up to 100 requested users (matching their central-inbox open view) for use in assignment load-balancing

## 2026-07-14 Webhooks API

- Webhook filter conditions can now be expressed as a single JSONata expression: a new optional `jsonata_expression` field (max 15000 characters) was added to `filterConditions.conditions[]`, evaluated against the event payload and passing when the result is truthy, and `field`/`operation` became optional — a condition is now either a classic field + operation comparison or a JSONata expression (the two are mutually exclusive), accepted on `POST`/`PUT /v1/webhooks/configs` and returned in config responses

## 2026-07-13 File API

- New optional read-only `etag` field (the file's S3 content hash) added to file responses — on both the file attributes and each entry in `versions[]` — across the v1 and v2 file endpoints, letting clients detect real content changes without re-downloading the file

## 2026-07-13 Webhooks API

- Webhook filter conditions now support six length-based operators (`length_equals`, `length_not_equals`, `length_greater_than`, `length_less_than`, `length_greater_than_or_equals`, `length_less_than_or_equals`) on `filterConditions.conditions[].operation`, letting event delivery be filtered by the item count of a field value (an array yields its length, a missing/null value yields `0`, any other single value yields `1`); accepted on `POST`/`PUT /v1/webhooks/configs` and returned in config responses

## 2026-07-10 Event: Service Meter Reading Added

- New optional `file_id` field added to each `meter_readings` item, carrying the entity ID of the photo submitted with that reading; it matches an `event_attachments[].entity_id`, so consumers can pair a reading with its attachment deterministically instead of relying on the `relation_tags`/`_tags`/`mime_type`/`_created_at` heuristics (which remain the fallback when `file_id` is absent)

## 2026-07-09 Blueprint API

- The `schema`, `taxonomy`, `family`, and `permission` resource types are no longer accepted by the uniqueness-criteria endpoints (`GET`/`PUT`/`DELETE /v1/blueprint-manifest/uniqueness-criteria/{resource_type}`) and no longer appear in their responses (breaking)

## 2026-07-09 Integration Toolkit API

- The integration notification rule `type` enum was narrowed — the `consecutive_failures`, `first_error`, `new_error_code`, `auth_expiry`, `ack_timeout`, and `validation_surge` values are no longer accepted on create/update or returned in responses, and the related `consecutive` rule field was removed from both requests and responses (breaking)

## 2026-07-09 User API

- New optional `in_app_notification_setting` field added to users — returned across the `/v2/users` list, get, `me`, invite, and group responses and settable via `PATCH /v2/users/{id}` — controlling per-type in-app notification delivery preferences

## 2026-07-08 Targeting API

- New `POST /v1/campaign:discover` and `PATCH /v1/campaign/{campaign_id}/recipient/{recipient_id}/entity_ui:status` endpoints added for Entity-UI Next Best Actions, along with new `entity_ui_status`, `entity_ui_status_updated_at`, and `resolution` fields on campaign recipient responses
- Each recommended action returned by `POST /v1/campaign:discover` carries an `nba.cta` whose `type` is `journey`, `workflow`, or `flow` (a flow template ID); the previous `url` CTA type and the `nba.cta.label` field are not part of the response

## 2026-07-07 App API

- New `PUT`, `PATCH`, and `DELETE /v1/public/app/{appId}/proxy/{proxyName}/{path}` endpoints added, letting apps forward those HTTP methods through to a registered proxy target
- New `changeEmail`, `changePassword`, and `deleteAccount` portal extension hook types added, letting apps replace the built-in change-email, change-password, and delete-account flows for portal users
- The app proxy configuration (`ApiProxyComponent`) gained an optional `headers` map for injecting request headers server-side, with values resolved from encrypted component options via `{{option_key}}` interpolation so credentials never reach the client; the proxy `target` URL now supports the same `{{option_key}}` interpolation for per-installation hosts

## 2026-07-07 Workflows APIs

- New optional `linear` flag added to flow templates (settable on `POST`/`PUT /v2/flows/templates`); when `true`, task enablement is computed at runtime from the flow graph — a task becomes enabled once all its direct predecessors are complete — overriding any explicit per-task requirements
- New optional `linear` flag added to flow executions (copied from the flow template when the execution starts); when `true`, task enablement is computed at runtime from the flow graph — a task becomes enabled once all its direct predecessors are complete — instead of from each task's explicit requirements

## 2026-07-04 Call Entity

- New `call` entity introduced for tracking customer calls, with an `agent` relation and a `contact` relation, plus `duration` (in seconds), `recording` (link), `transcript`, and `external_id` attributes

## 2026-07-03 Customer Portal API

- New optional `password_history_size` field added to the Cognito password policy (0–24) across the v2/v3 portal config endpoints, preventing reuse of that many previous passwords (`0` disables it)

## 2026-07-03 Deduplication API

- `POST /v1/deduplicate` and `POST /v1/deduplicate/job` now reject empty input — the request body must contain at least one merge instruction, each instruction's `toDelete` list must contain at least one id, and `toKeep` and every `toDelete` id must be a non-empty string (previously empty arrays and empty strings were accepted) (breaking)

## 2026-07-03 Metering API

- `POST /v1/metering/readings` and `POST /v2/metering/readings` now accept an optional `create_ticket` query parameter (default `true`); set it to `false` for authoritative system-driven writes (e.g. ERP inbound) to suppress creation of the manual-intervention review ticket

## 2026-07-02 Billing API

- New pricing-information and configuration-history endpoints added for both contracts and billing accounts: `GET /v1/billing/contracts/{id}/pricing_information`, `GET /v1/billing/contracts/{id}/configuration_history`, `GET /v1/billing/billing_accounts/{id}/pricing_information`, and `GET /v1/billing/billing_accounts/{id}/configuration_history`
- New `invoice` billing event type added — invoice events can now be created via `POST /v1/billing/events` and are returned alongside the other billing event types

## 2026-07-02 Calendar API

- New user-absence endpoints added: list absent users in a time window (`GET /v1/calendar/absence/users`), get a single user's absence (`GET /v1/calendar/absence/users/{user_id}`), search absence for multiple users at once (`POST /v1/calendar/absence:search`), search current-moment absence for a batch of users (`POST /v1/calendar/absence:search-now`, returning an `absent_until` timestamp marking the end of any active absence), and create, read, update, and delete manual absence adjustments (`.../absence/users/{user_id}/adjustments`)
- `GET /v1/calendar/absence/users/{user_id}` also returns an optional `external_calendars` array listing the user's connected Outlook/Google calendars and each provider's `last_synced_at`

## 2026-07-02 Workflows Definition API

- New optional `limit_warnings` array added to flow templates, listing non-blocking warnings about configuration limits a saved flow exceeds while remaining fully usable
- `POST /v2/flows/templates` and `PUT /v2/flows/templates/{flowId}` now accept an optional `enforce_limits` query parameter (default `false`); when `true`, size/count limit violations are rejected as `400` errors instead of being accepted and returned as non-blocking `limit_warnings`

## 2026-07-01 Dashboard API

- New `GET /v1/dashboard/insights/tags` endpoint added, returning the distinct tags used across an organization's saved insights
- `GET /v1/dashboard/dashboards` and `GET /v1/dashboard/insights` now accept filtering, sorting, and pagination query parameters (`q`, `created_by`, `created_after`/`created_before`, `updated_after`/`updated_before`, `shared_with`, `owner`, `accessible_to`, `sort`, `order`, `limit`, `offset`); insights additionally accept `visualisation_id`, `tags`, and `tags_match`
- List responses now return a `pagination` object (`total`, `limit`, `offset`, `has_more`) and always include `results`
- New optional `tags` array field added to insights

## 2026-07-01 Entity API

- New `user` location added to taxonomy classifications, so a taxonomy can now be enabled for the `user` entity (accepted in `enabled_locations` on `POST`/`PUT /v1/entity/taxonomies`, `POST /v1/entity/taxonomies/{taxonomySlug}/classifications`, and the v2 classification endpoints)
- New optional `source_context` object added to activity-log operations (`GET /v1/entity/activity/{id}` and `GET /v1/entity/{slug}/{id}/activity`), reporting the origin and actor behind each change (`source`, `source_label`, `source_system`, `source_reference`, `actor_type`, `actor_id`, `effective_at`)

## 2026-07-01 File API

- `GET /v1/files/public/{id}/preview` can now respond with `302` (redirect to the original file when a preview cannot be generated) or `204` (no preview and no redirect target available); clients should handle both in addition to the normal image response

## 2026-07-01 Message API

- New optional `save_to_entity` flag added to file attachments on `POST`/`PUT /v1/message/messages`, `POST /v1/message/drafts`, and thread endpoints; when `false`, the file is kept on the message for inline rendering instead of being propagated to the related destination entity (defaults to `true`)

## 2026-07-01 User API

- New optional `tags` array added to users — returned across the `/v2/users` endpoints (list, get, `me`, invite, and group responses) and settable via `PATCH /v2/users/{id}`

## 2026-06-30 Blueprint API

- New bulk-install endpoints added for installing one blueprint into many organizations in a single request: `POST /v3/blueprint-manifest/bulk-installs`, `GET /v3/blueprint-manifest/bulk-installs/{bulk_job_id}`, `GET .../bulk-installs/{bulk_job_id}/targets`, and `POST .../bulk-installs/{bulk_job_id}/targets/{destination_org_id}:retry` for retrying an individual failed target
- The Terraform-based v2 install, validate, export, and patch endpoints were deprecated in favor of the V3 install engine (`POST /v2/blueprint-manifest/blueprint:install`, `POST .../blueprints/{blueprint_id}/validate`, `POST .../blueprints/{blueprint_id}:export`, and the `.../blueprints/{blueprint_id}/patches` family)
- `POST /v3/blueprint-manifest/blueprint:install` now accepts an optional `auto_apply` flag; when `true`, the install is applied automatically after the plan and snapshot steps instead of waiting for a separate `:continue` call

## 2026-06-30 Customer Portal API

- New endpoints added to request an asynchronous CSV export of a portal user's contracts, delivery points, and meters, and to poll the export job for a download link once it is ready
- The export request now requires a JSON body specifying the entity `schema` and ordered `columns` to export (with optional `search` filters); the `language` query parameter was removed in favor of a body field (breaking)

## 2026-06-30 Event Catalog API

- New optional `success_criteria` field added to event configurations (returned by `GET /v1/events` and `GET /v1/events/{event_name}`, settable via `PATCH /v1/events/{event_name}`), listing the entity attributes an organization considers required for an event to be complete

## 2026-06-30 Webhooks API

- Event replay can now re-run the JSONata transform: `POST /v1/webhooks/configs/{configId}/events/{eventId}/replay` and `.../events/replay-batch` accept an optional `reapply_transform` flag that reconstructs the original pre-transform input and re-runs the full delivery pipeline (default `false`, which resends the post-transform payload as-is)
- Webhook event responses now include `original_payload` (the raw pre-transform input, when available), `can_reapply_transform`, and `can_reapply_transform_reason`; single-event replay can now return `422` when the original input cannot be reconstructed

## 2026-06-29 Message API

- `PUT /v1/message/messages` can now return `409 Conflict` when a draft has been edited by someone else since it was loaded, including the current server version of the message so clients can reload and retry
- New optional `updated_by` field added to message and thread responses, recording the user who last edited the message

## 2026-06-29 Portal User Entity

- New read-only `first_login` and `last_login` date-time attributes added, recording when a portal user first and most recently signed in

## 2026-06-26 Audit Log API

- `POST /v1/logs` now accepts `resource_id`, `resource_type`, and `action` filters for narrowing audit-log searches to the resource an event targets and its semantic action name (e.g. `blueprint.resource_added`); the same three fields are now returned on each log record

## 2026-06-26 Customer Portal API

- New endpoints added to read and update a portal's mobile app configuration (`GET`/`PUT /v1/portal/mobile-config`), covering app branding, iOS and Android settings, and over-the-air (OTA) update settings
- New `POST /v2/portal/entity/{slug}` and `PATCH /v2/portal/entity/{slug}/{id}` endpoints added for creating and updating entities in the portal context

## 2026-06-26 Integration Toolkit API

- New optional `prevent_indirect_serving` field added to FileProxy use case configuration; when `true`, files too large to be served directly in the proxy response are rejected instead of being served via a temporary S3 redirect, so files never transit epilot's temporary storage

## 2026-06-25 Entity API

- New optional `q` query parameter added to `GET /v1/entity/views` for free-text searching saved views by name

## 2026-06-25 Calendar API

- New `DELETE /v1/calendar/sources/outlook/{calendar_id}` endpoint added for disconnecting a previously connected Outlook calendar

## 2026-06-25 Snapshot API

- New endpoints added to schedule recurring organization snapshots — read, create or update, and delete a per-organization snapshot schedule (`GET`/`PUT`/`DELETE /v1/org-snapshot-schedule`) with a cron expression, timezone, retention window, and excluded resource types

## 2026-06-25 Integration Toolkit API

- New integration notification-monitoring endpoints added: `GET /v2/integrations/{integrationId}/notifications/history` (paginated history of fired and suppressed notifications), `GET /v2/integrations/{integrationId}/notifications/status` (live per-rule alert state and baseline bands), and `POST /v2/integrations/{integrationId}/notifications/test` (send a test notification to the calling user)
- Integration settings now carry an optional `notifications` configuration object (recipients, delivery channels, alert rules, and digest schedule) on the v1 and v2 create, update, and read endpoints

## 2026-06-24 File API

- AI file summaries are now managed as asynchronous jobs: new `GET /v1/files/{id}/summary` returns the current summary text and status, `POST /v1/files/{id}/summary-jobs` creates (or returns) the current summary job, and `GET /v1/files/{id}/summary-jobs/current` and `GET /v1/files/{id}/summary-jobs/{job_id}` poll job status; the summary response now exposes per-language `preview_summary_de`/`preview_summary_en` and `short_summary_de`/`short_summary_en` fields
- The `summary_status` field was removed from file response objects — read summary state from the new summary endpoints instead (breaking)

## 2026-06-24 Workflows Execution API

- New optional read-only `error_reason` field added to the `schedule` (`DelayedSchedule`/`RelativeSchedule`) of automation and decision tasks across flow execution responses; it is populated when scheduling the task failed (e.g. the referenced date attribute is empty or the resolved fire time is already in the past) and cleared once the task is successfully re-armed

## 2026-06-24 Event: Location Move Requested

- [Changed] The single `meter_counter` field was replaced by a `meter_counters` array, so moves involving multiple meter counters are now fully represented

## 2026-06-22 Email Template API

- `POST /v1/email-template/templates/{id}:convertToBuilder` now accepts an optional `as_copy` flag (with an optional name) to convert a template to the visual builder as a new copy, leaving the original template unchanged

## 2026-06-22 SSO API

- `POST /v1/sso/public/login` responses now include an optional `role_assignment` object, reporting the roles assigned to the user by the SSO provider's role mapping and whether they changed during this login

## 2026-06-19 Dashboard API

- New Insights resource added for managing reusable saved charts independently of dashboards: `GET`/`POST /v1/dashboard/insights` and `GET`/`PUT`/`PATCH`/`DELETE /v1/dashboard/insights/{id}`
- New `PATCH /v1/dashboard/dashboards/{id}` endpoint added for partially updating a dashboard
- Dashboards and insights now carry ownership and sharing metadata (`owners`, `shared_with`, `org_access`); sharing is managed via the new `PATCH` operations and only owners may change it
- Dashboard tiles can now reference a saved insight via `insight_id`, in addition to the existing inline visualisation

## 2026-06-19 Workflows Execution API

- New optional `outcome` field added to AI agent task responses, exposing the server-computed result of the agent execution (e.g. `assigned`, `recommended`, `no_eligible_partner`, `missing_input`)

## 2026-06-18 Email Settings API

- `POST /v2/outlook/mailbox/connect` now accepts new optional fields: `name` (sender name for the mailbox), `user_ids` and `group_ids` (users and groups the mailbox is available to by default), and `default_signature_id`

## 2026-06-17 ERP Integration API

- `POST /v1/secure-proxy` now returns a structured error body on `502` (a required `message` category plus optional `code` and `reason`), so clients can distinguish an upstream-side failure — TLS/certificate, DNS, connection refused/reset, or timeout — from an epilot-side one; successful upstream responses still pass through their original status and body unchanged

## 2026-06-17 Targeting API

- `automation_status` query parameter on `GET /v1/campaign/{campaign_id}/recipients` changed from a single-value enum to a repeatable array parameter (breaking)
- `POST /v1/campaign:setup` no longer requires `automation_id` on the email channel and accepts a new optional `template_id`, allowing the flow to be created from a template instead of a pre-selected automation

## 2026-06-16 Blueprint API

- New `GET /v3/blueprint-manifest/blueprints/{blueprint_id}/deployments/{job_id}/restore-preview` endpoint added, returning the predicted outcome of reverting a deployment without making any changes
- `POST /v3/blueprint-manifest/blueprint-instances/{blueprint_instance_id}:restore` endpoint removed; deployment restore now runs only via `POST .../blueprints/{blueprint_id}/deployments/{job_id}:restore` (breaking)

## 2026-06-16 Snapshot API

- New `POST /v1/snapshots:capture-org` endpoint added for asynchronously snapshotting the caller's entire organization
- `POST /v1/snapshots/{id}:restore` now accepts an optional `exclude_target_ids` array (target IDs the caller wants left untouched during restore)
- The `preserve_modified` option was removed from `POST /v1/snapshots/{id}:restore`, and the related `skipped` arrays (and `SkippedResource` schema) were removed from restore and capture results on `GET /v1/snapshots` and `GET /v1/snapshots/{id}`; drift-based skipping is no longer performed during restore (breaking)

## 2026-06-16 User API

- New public password-reset endpoints added: `POST /v2/users/public/requestPasswordReset` and `POST /v2/users/public/resetPassword` (unauthenticated, rate-limited), plus an authenticated `POST /v2/users:sendPasswordReset` for triggering a reset email for a user in the caller's organization

## 2026-06-15 Email Template API

- New `GET /v1/email-template/templates/{id}:references` endpoint added, returning where a template is currently referenced

## 2026-06-15 Integration Toolkit API

- New endpoints added for managing outbound message queues: `POST /v1/integrations/{integrationId}/outbound/messages/poll`, `.../ack`, and `.../unblock`, plus `GET /v1/integrations/{integrationId}/outbound/messages/dlq` and `POST .../outbound/messages/dlq/redrive` for dead-letter handling
- Outbound use case delivery configuration was restructured into a discriminated union of `WebhookDeliveryConfig` and the new `PollDeliveryConfig`; the previous flat `type`, `webhook_id`, `webhook_name`, and `webhook_url` delivery fields were removed (breaking)

## 2026-06-15 Automation API

- New optional `evaluation_order` (`AFTER_SCHEDULE` / `BEFORE_SCHEDULE`) and `allow_failure` fields added to flow condition items — `evaluation_order` controls how a condition combines with its schedule, and `allow_failure` lets execution continue past a condition block that errors

## 2026-06-15 Core Entities

- The `journey` entity gained new relations to `products`, `prices`, and `files`; correspondingly, the `product`, `price`, and `file` entities each gained a new `journeys` relation

## 2026-06-15 Event: Meter Reading Added

- New `account` field added carrying the full account entity related to the reading (company details, addresses, payment data, contacts, and related entities)

## 2026-06-12 Access Token API

- New optional `read_only` field added when creating access tokens (`POST /v1/access-tokens`); a read-only token may only perform view, export, and download actions regardless of the roles it carries

## 2026-06-09 Calendar API

- New endpoints added for managing calendars and events: `POST /v1/calendar`, `PATCH`/`DELETE /v1/calendar/{calendar_id}`, `POST /v1/calendar/events`, and `PATCH`/`DELETE /v1/calendar/events/{event_id}`, plus `POST /v1/calendar/sources/outlook` and `GET /v1/calendar/sources/outlook/available` for connecting Outlook calendars

## 2026-06-08 Workflows Execution API

- New `POST /v2/flows/executions/{execution_id}/tasks/{task_id}/reconcile-automation` endpoint added for reconciling the status of a stuck automation task

## 2026-06-07 Event Catalog API

- New `GET /v1/events/{event_name}/versions` endpoint added listing the available payload schema versions for an event, and a new optional `Epilot-Event-Version` header on the JSON-schema and example endpoints to request a specific version
- New `_downgrades` field added to event history responses, describing how a payload was downgraded to an older schema version

## 2026-06-07 Webhooks API

- New optional `eventVersion` field (`MAJOR.MINOR` format) added to webhook configuration to pin deliveries to a specific event payload schema version

## 2026-06-05 Targeting API

- New `POST /v1/campaign:setup` endpoint added for atomically creating a campaign together with its related entities (e.g. a tariff-change campaign with its journey, portal widget, and email channel)

## 2026-06-04 Calendar Entity

- New `calendar` entity introduced, with required `name` and `source_type` attributes and relations to its owning user and to files

## 2026-06-04 Calendar Event Entity

- New `calendar_event` entity introduced, with a required `calendar` relation and required `event_type`, `start_time`, `end_time`, and `source_type` attributes

## 2026-06-03 Blueprint API

- New `POST /v3/blueprint-manifest/blueprint-instances/{blueprint_instance_id}:restore` and `POST /v3/blueprint-manifest/blueprints/{blueprint_id}/deployments/{job_id}:restore` endpoints added for rolling back deployments, along with new `snapshot_id`, `restore_status`, and `last_restore_job_id` deployment fields

## 2026-06-03 Webhooks API

- New optional `retryPolicy` object (`enabled`, `maxAttempts`) added to webhook configuration for automatic delivery retries, and a `retry_attempt` field added to webhook event records

## 2026-06-02 Workflows Definition API

- Decision task condition statements now accept an `attributes` array and an `attributes_match` mode, allowing a single condition to evaluate multiple entity attributes at once

## 2026-05-29 Blueprint API

- The blueprint install endpoint now accepts a `source_blueprint_file` as an alternative to `source_org_id` plus `source_blueprint_id`, and adds optional `source_auth_token` and `destination_auth_token` fields for cross-org installs

## 2026-05-27 File API

- New `POST /v1/files/{id}/summary:generate` endpoint added for generating an AI summary of a file, alongside new `preview_summary`, `short_summary`, and `summary_status` response fields

## 2026-05-25 Pricing API

- Provider search responses (`POST /v1/public/integration/{integrationId}/providers:search`) now include the required `type` and `additionalData` fields, the latter carrying grid operators, default suppliers, and market-area details
- New optional `external_location_metadata` field added to line items on `POST /v1/order`, `PUT /v1/order/{id}`, `POST /v1/pricing:compute`, and `POST /v1/public/cart:checkout`

## 2026-05-25 Webhooks API

- Multipart webhook delivery configuration was restructured: the `metadataFieldName` field was removed and replaced by `fileSource` (a JSONata expression selecting which attachments to send), `fileFieldStrategy` (`single` or `multi`), and `extraFields` (additional form fields populated from JSONata expressions) (breaking)

## 2026-05-25 Event Catalog API

- New endpoints added for accessing event history: `POST /v2/events/{event_name}:history` to search past events and `GET /v2/events/{event_name}/history/{event_id}` to fetch a single event

## 2026-05-22 Email Settings API

- New `GET /v2/outlook/calendar/me` and `DELETE /v2/outlook/calendar/me` endpoints added for inspecting and removing the current user's Outlook calendar connection

## 2026-05-22 User API

- New endpoints added for managing per-user settings: `GET /v2/users/me/settings` (list available scopes and keys), `GET /v2/users/me/settings/{scope}`, and `GET`/`PUT`/`DELETE /v2/users/me/settings/{scope}/{key}` — scopes include `calendar`, `navigation`, and `search`

## 2026-05-21 Notes API

- New `POST /v1/note/{id}/archive` and `POST /v1/note/{id}/unarchive` endpoints added, along with an `_archived_at` field and a `filter` query parameter for filtering notes by archive state

## 2026-05-20 Automation API

- New `loops` field added to automation flows (`POST /v1/automation/flows`) defining loop scopes that resolve an array from the trigger entity; actions opt into a loop via a new `loop_id` property and then run once per resolved item

## 2026-05-19 Query API

- New `nextCursor` and `total` response fields added, enabling keyset pagination for chart-config row queries and total-count reporting for paginated raw-SQL queries

## 2026-05-15 File API

- New asynchronous file zip export endpoints added: `POST /v1/files:zipJob` bundles multiple files into a downloadable archive and `GET /v1/files:zipJob/{job_id}` polls the job status; the optional `notify_email` field accepts an email address to notify on completion

## 2026-05-13 Entity API

- New optional `org_id` field added to `created_by` user objects on saved views (`POST /v1/entity/view`, `GET/PUT/PATCH /v1/entity/view/{id}`, `GET /v1/entity/views`, `GET /v1/entity/views/favorites`) for partner access control across organizations

## 2026-05-13 Integration Toolkit API

- New `portal_ref` and `env_var_ref` config options added to inbound use case field mappings — `portal_ref` resolves to a property (`portal_id`, `origin`, `domain`, `name`) of one of the calling organization's portal configurations at runtime by filter, and `env_var_ref` resolves to an org-scoped non-secret environment variable from the environments-api service, replacing hardcoded environment-specific portal UUIDs and config values in inbound mappings

## 2026-05-13 Metering API

- New endpoints added for managing pending reading changesets: `GET /v1/metering/reading/{meter_id}/{counter_id}/changesets` (list pending), `PATCH /v1/metering/reading/{meter_id}/{counter_id}/changesets/{changeset_id}` (edit the proposed value), `POST .../changesets/{changeset_id}:apply` (approve and commit to ClickHouse), and `POST .../changesets/{changeset_id}:dismiss` (reject)
- New optional `direct` query parameter added to all reading-write endpoints (`POST /v1/metering/reading`, `POST /v1/metering/readings`, `POST /v1/metering/readings/{meter_id}`, `POST /v2/metering/readings`) — when `true`, bypasses changeset interception and writes directly to ClickHouse, auto-clearing matching pending changesets; the same effect is triggered automatically when `source: 'ERP'` is set in the request body
- New optional `include_pending_changesets` query parameter added to `GET /v1/metering/meter` and `GET /v1/metering/reading/{meter_id}/{counter_id}`, including pending reading changesets in the response alongside confirmed readings

## 2026-05-13 Event: Meter Reading Added

- New `activity_type` field added identifying the lifecycle action that triggered the event: `MeterReadingsAdded` (direct commit), `ChangesetCreated` (pending), `ChangesetApplied` (pending → committed), or `ChangesetDismissed` (pending rejected)
- New `changeset_id` and `changeset_edit_mode` (`direct` / `external` / `approval`) fields added, carrying the originating changeset's identifier and mode
- New `dismissed_reason` and `dismissed_at` fields populated on `ChangesetDismissed` events

## 2026-05-07 Event: Service Meter Reading Added

- New `event_attachments` array added carrying file metadata (`entity_id`, `filename`, `mime_type`, `size_bytes`, `s3ref`, `version_index`, `readable_size`, `_tags`, `relation_tags`, `category`, `file_date`, `_created_at`) for every file related to the ticket — consumers should filter by `relation_tags`, `_tags`, `mime_type`, or `_created_at` proximity to `reading_timestamp` to identify the meter reading photo
- New `ticket_files` array added on the hydrated entity graph carrying the full file entity objects

## 2026-05-06 App API

- New `PortalExtensionHookDataExport` portal extension hook type added — when configured on export-capable portal blocks, the portal delegates the export action (CSV/Excel/PDF download) to the external source instead of generating the file itself
- New `PortalExtensionHookVisualizationMetadata` portal extension hook type added — invoked before fetching data with the same portal context as the data hook, returns per-meter/contract visualization metadata (`type_options`, `intervals`, `data_range`)
- `intervals` field on `PortalExtensionHookConsumptionDataRetrieval`, `PortalExtensionHookCostDataRetrieval`, and `PortalExtensionHookPriceDataRetrieval` deprecated — prefer declaring a sibling `visualizationMetadata` hook so supported intervals can vary per meter/contract
- `use_static_ips` field deprecated on all portal extension hook types — prefer `secure_proxy`
- New `object` enum value added to portal extension component option `type`, plus new `fields` (primitive sub-field declarations) and `repeatable` (array-of-entries flag) properties — enables structured object-typed and list-typed component options

## 2026-05-06 User API

- New optional `abbreviation` field (up to 2 characters, nullable) added to user groups across `GET /v1/groups`, `POST /v1/groups`, `GET/PATCH /v1/groups/{id}`, `POST /v1/groups/{id}/user:next`, and `GET /v2/users/{id}/groups`

## 2026-05-05 Automation API

- New optional `mark_as_read` field added to `ForwardEmailAction`, `ReplyEmailAction`, and `SendEmailAction` configurations, controlling whether the email thread is automatically marked as read after the action completes

## 2026-05-04 Pricing API

- New optional `availability_address` and `variable_inputs` fields added to the external catalog request `context` on `POST /v1/public/external-catalog/products`, `POST /v1/public/external-catalog/product-recommendations`, and `POST /integration/external-service`, enabling availability filtering by address and variable-amount price computation
- New optional `cashback_name` field added to `CashbackAmount` items across order, pricing, cart, and external-catalog responses

## 2026-05-02 Message API

- New optional `mark_thread_as_read` field added to `POST /v1/message/messages` and `POST /v1/message/drafts`, controlling whether sending a reply marks the thread as read for the sender's org/user (defaults to `true`)

## 2026-05-01 Core Events

- Four new pending-changeset metadata fields added across all built-in events: `_has_pending_changesets`, `_changeset_edit_modes`, `_changeset_attributes`, and `_changeset_edit_modes_by_attribute` — enabling fine-grained webhook conditions based on whether the triggering entity has pending changesets and which attributes/edit modes are involved

## 2026-05-01 Event: Meter Reading Added

- New `proposed_meter_readings` array added carrying pending reading-changeset context (counter ID, value, direction, status, edit_mode, changeset_id, and previous values being overwritten); populated only when the event represents a pending reading-changeset creation
- New `unit` field added to individual items in the existing `meter_readings` array

## 2026-04-30 Integration Toolkit API

- `slug` request property is now required on all use-case create variants (`POST /v1/integrations/{integrationId}/use-cases`) — file proxy, inbound, managed call, outbound, and secure proxy (breaking)
- New optional `allowed_origins` array field added to FileProxy use case configuration, listing additional origins permitted to call `/download` (CORS); portal origins remain always allowed

## 2026-04-30 Journey Config API

- New optional `version` query parameter added to `GET /v1/journey/configuration/{id}` and `GET /v2/journey/configuration/{id}` for fetching historical snapshots; `0` (default) returns the live row, positive integers return earlier saved versions
- New optional `settings.isActive` boolean field added to journey configurations

## 2026-04-28 Entity API

- New optional `edit_mode` and `edit_mode_config` fields added to all entity schema attribute types in schema responses
- `_changesets` field now included on entity objects returned from activity log responses

## 2026-04-28 Notes API

- `created_by` field type changed from a single object to an array of objects across all note endpoints — consumers reading `created_by` fields must handle arrays (breaking)
- New optional `edited_at` timestamp field added to notes and comments
- `POST /v1/notes:search` now requires at least one entry in the `contexts` array; previously empty arrays were silently accepted (breaking)
- New optional `include_related_schemas` array field added to note search requests for including notes on related entity schemas

## 2026-04-28 Entity Mapping API

- New iteration operations added to entity mapping rules: `_each` (path to the source array to iterate), `_as` (variable name for each item, accessed as `$<name>` in `_copy` paths within `_map`), and `_map` (operation applied per iteration item), enabling array-to-array entity transformation

## 2026-04-28 Webhooks API

- Webhook auth credential fields (`password`, `clientSecret`, `keyValue`) are now nullable; passing `null` explicitly clears the stored value, omitting the field preserves the existing value
- New optional `apply_changesets` boolean field added to webhook `payloadConfiguration`; when `true`, entity fields in the webhook payload reflect proposed changeset values instead of current persisted values

## 2026-04-21 Core Events

- New `remarks` array field added to `MeterReadingAdded` and `ServiceMeterReadingAdded` events, containing free-text remarks from the submitter in reading order (one per counter for multi-counter meters; empty or whitespace-only remarks are omitted)
- New `remark` field added to individual counter reading items within `ServiceMeterReadingAdded`

## 2026-04-17 Pricing API

- `context.contract.billing_account` and `context.contract.payment` request fields on `POST /v1/public/external-catalog/products` and `POST /v1/public/external-catalog/product-recommendations` changed from string relation IDs to objects (breaking)
- `context.contract.branch` enum constraint removed on the same endpoints; the field now accepts any string instead of only the previous fixed values (`power`, `gas`, `water`, `waste_water`, `district_heating`)

## 2026-04-17 Permissions API

- New `equals_current_user` grant condition (`EqualsCurrentUserCondition`) added, checking whether any `relation_user` attribute on the entity contains the currently authenticated user; an optional `attribute` path restricts the check to a specific field
- New optional `vendor_created` boolean field added to user, partner, and sharing role responses, indicating the role was created by a vendor organization on behalf of a partner organization

## 2026-04-16 Design Builder API

- Many new design token fields added to Journey design objects for fine-grained styling: button variants (primary, ghost, outlined), input fields, cards, chips, dropdowns, datepicker, toggles, topbar, font size scale, and more; `IMAGE` added as a new `file_type` option for design logos

## 2026-04-16 Integration Toolkit API

- New optional `group_id` field on `POST /v3/erp/updates/events` for controlling processing parallelism: events sharing the same `group_id` are processed in order; events with different `group_id` values are processed concurrently (up to 20 concurrent groups per integration)

## 2026-04-16 Message API

- New optional `unlink_mapped_entities` query parameter on `POST /v1/message/threads/{id}/unassign`; when `true`, also removes the unassigned entities from `mapped_entities` on related source entities

## 2026-04-16 Event: Meter Reading Added

- New `contracts` array field added to the `MeterReadingAdded` event payload, providing the full list of hydrated contract entities linked to the meter (supports meters associated with multiple contracts)

## 2026-04-15 Customer Portal API

- New `POST /v2/portal/metering/readings` endpoint added for retrieving paginated meter readings for a specific counter, with optional Handlebars template resolution per reading and per counter entity

## 2026-04-14 Customer Portal API

- New `aggregation_method` field added to consumption items in `GET /v2/portal/consumption` responses, indicating the aggregation method used (values: `sum`, `average`, `max`, `min`)
- New `POST /v3/portal/config/clone` endpoint added for cloning a portal configuration (including pages, settings, email templates, and authentication) from an existing portal

## 2026-04-14 Environments API

- New endpoints added for managing environment variable groups: `GET /v1/environments/groups` (list groups), `PUT /v1/environments/groups/{name}` (create or update a group), `DELETE /v1/environments/groups/{name}` (delete a group)
- New optional `group` and `protected` fields added to environment variables across all endpoints; `group` assigns a variable to a named group, `protected` marks a variable as read-only

## 2026-04-13 Blueprint API

- New `GET /v1/marketplace-listings` endpoint added for listing all marketplace listings for the authenticated organization
- `documentation_link` field removed from marketplace listing responses and request bodies

## 2026-04-13 Email Settings API

- New `POST /v1/email-settings/domain/dns-records:verify` endpoint added for verifying that all DNS records (MX, TXT, CNAME) are correctly configured for a domain
- `POST /v1/email-settings/domain/ns-records:verify` is now deprecated — use the new endpoint for new integrations

## 2026-04-13 User API

- New `image_uri` field added to user groups, supporting profile image URLs and gradient avatar color configuration

## 2026-04-10 Deduplication API

- New asynchronous deduplication endpoints: `POST /v1/deduplicate/job` submits a background job and returns a `jobId`; `GET /v1/deduplicate/jobs/{jobId}` returns the current job status and result

## 2026-04-10 Journey Config API

- New optional `protectedEditable` array field added to journey configurations, listing path patterns (with wildcard support) that remain editable when the journey is in protected (read-only) mode

## 2026-04-09 Automation API

- New `ForwardEmailAction` and `ReplyEmailAction` action types added to automation flows and executions, enabling automated email forwarding and reply workflows
- New `reply_to_sender`, `reply_mode` (`reply_in_thread` or `new_email`), and `mark_as_done` fields added to `SendEmailAction` configuration

## 2026-04-09 Integration Toolkit API

- New `group_by` request field added to `POST /v2/integrations/{integrationId}/monitoring/time-series`, enabling breakdown of time-series buckets by `use_case_type` or `use_case`
- New `breakdown` array returned in each time-series bucket when `group_by` is specified

## 2026-04-09 Workflows Definition API

- New `input_entity` field added to `AutomationTrigger` for email thread triggers, specifying which entity (`thread`, `first_email`, or `last_email`) is used as input for automation and decision tasks

## 2026-04-08 Blueprint API

- New `POST /v3/blueprint-manifest/blueprint:install` endpoint added for installing blueprints using the V3 engine (direct API calls with checkpoint-based resume on failure)
- New `GET /v3/blueprint-manifest/blueprints/{blueprint_id}/lineage` endpoint added for retrieving lineage registry entries mapping source IDs to destination resource IDs
- New `PARTIAL_SUCCESS` status value added to blueprint installation job responses

## 2026-04-08 Webhooks API

- New `POST /v1/webhooks/configs/{configId}/test-oauth` endpoint added for testing the OAuth client credentials configuration of a webhook
- New `deliveryMode` field added to webhook configurations (`json_base64` or `binary_multipart`) to control how file data is delivered for file-triggered webhooks
- New `multipartConfig` field added for specifying form field names when using `binary_multipart` delivery mode

## 2026-04-07 File API

- `GET /v1/files/{id}/public-links` and `DELETE /v1/files/{id}/public-links/{linkId}` endpoints are now implemented — listing and revoking public file links is now available

## 2026-04-06 Event: FileCreated

- New `FileCreated` event type added with required fields: `entity_id`, `filename`, `mime_type`, `size_bytes`, `s3ref`, `version_index`; includes an embedded `file` entity object with file metadata and a `category` field

## 2026-04-03 Email Settings API

- New `GET /v1/email-settings/domain` endpoint added for retrieving all custom email domains configured for the organization

## 2026-04-02 Scheduler API

- New `scheduled_at_from` and `scheduled_at_to` date-time filter fields added to `POST /v1/schedules:search` for filtering schedules by time window
- New `sort` direction field added to schedule search requests (values: `asc`, `desc`; default: `asc`)

## 2026-04-01 Automation API

- New optional `target_workflow` query parameter added to `GET /v1/automation/flows` — filters automations to those targeting a specific workflow by ID

## 2026-04-01 Customer Portal API

- Deprecated `POST /v2/portal/public/user` (portal user creation endpoint)
- New `GET /v3/portal/public/schemas` endpoint added for retrieving entity schemas in the portal context
- New `GET /v3/portal/public/widgets` endpoint added as the v3 replacement for `GET /v2/portal/public-widgets`

## 2026-04-01 Kanban API

- New `task` enum value added to `group_by.field` on Kanban boards (alongside existing `context_entity` and `phase`)

## 2026-04-01 Organization API

- New `GET /v2/organization/feature-settings` endpoint added for retrieving feature flag metadata for the organization UI

## 2026-03-31 Customer Portal API

- New `search_snippets` and `templates_output_highlighted` optional fields added to entity search responses, providing highlighted text snippets for matched fields
- New `highlight` boolean option added to entity search requests to enable search result highlighting

## 2026-03-31 Integration Toolkit API

- New monitoring v2 endpoints: `POST /v2/integrations/{integrationId}/monitoring/events`, `POST /v2/integrations/{integrationId}/monitoring/stats`, `POST /v2/integrations/{integrationId}/monitoring/time-series`, `GET /v2/integrations/{integrationId}/monitoring/events/{eventId}/associated`
- New type generation endpoints: `POST /v1/integrations/{integrationId}/generate-types-preview`, `POST /v1/integrations/{integrationId}/generate-types`, `POST /v1/integrations/{integrationId}/commit-types` — for generating and committing TypeScript type definitions from managed call use cases
- New `type_annotations` and `types_locked` fields added to managed call use cases

## 2026-03-31 Message API

- New spam management endpoints added: `POST /v1/message/messages/{id}/spam`, `POST /v1/message/messages/{id}/unspam`, `POST /v1/message/threads/{id}/spam`, `POST /v1/message/threads/{id}/unspam`
- New `spam` count field added to the `GET /v1/message/messages/unread/{actor}` response

## 2026-03-30 Entity API

- New `exclude_types` query parameter added to the taxonomy classification search endpoint, allowing specific entity types to be excluded from results

## 2026-03-30 Workflows Definition API

- New `partner` optional field added to workflow steps (v1 definitions) and tasks (v2 flow templates), providing partner-specific task display details (`enabled`, `label`, `description`) for partner org users

## 2026-03-27 App API

- New `GET /v1/public/app/{appId}/proxy/{proxyName}/{path}` and `POST /v1/public/app/{appId}/proxy/{proxyName}/{path}` endpoints added for routing requests through a named API proxy configured on the app

## 2026-03-25 Entity API

- New `POST /v1/entity/schemas/{slug}/freeze` and `POST /v1/entity/schemas/{slug}/unfreeze` endpoints added for managing schema version lifecycle
- New `frozen` and `latest` boolean fields added to schema responses; `draft` field is now deprecated
- New `frozen_version` field added to schema versions response; `unpublished` query parameter deprecated in favour of the new `latest` parameter

## 2026-03-25 Workflows Execution API

- New `POST /v2/flows/executions/{execution_id}/tasks/{task_id}/schedule/run-now` endpoint added — cancels the pending schedule for a task and immediately triggers its automation execution

## 2026-03-24 Customer Portal API

- New `GET /v3/portal/widgets` and `POST /v3/portal/widgets` endpoints added for managing portal widgets (v3)
- New `POST /v3/portal/portal/files` endpoint added for uploading files in the portal context

## 2026-03-24 Email Settings API

- New MS Teams channel endpoints added: `POST /v2/channels/msteams/connect`, `POST /v2/channels/msteams/disconnect`, `GET /v2/channels/msteams/status`
- New `teams_enabled` boolean field added to the Outlook connection status response

## 2026-03-24 Kanban API

- New `group_by` field added to Kanban board configuration, enabling tasks to be grouped within each swimlane; supports `context_entity`, `phase`, and `task` grouping options
- New `group_by` field added to `POST /v1/kanban/query/flows:execute` request for grouping task query results

## 2026-03-23 Customer Portal API

- New `domain` parameter accepted as an alternative to `portal_id` across most public portal endpoints, allowing portal identification by domain name
- New `portal_id` field added to portal page objects in responses

## 2026-03-19 Event: InvoiceSimulationRequested

- New `meter` entity object added to the event payload, containing meter details associated with the simulation request

## 2026-03-18 App API

- New optional `secure_proxy` field added to all portal extension hook types (via `PortalExtensionSecureProxy` schema), routing hook HTTP requests through a VPC secure proxy

## 2026-03-18 Customer Portal API

- New `portal_id` parameter added to the admin login-as-user endpoint
- New `evaluate_targeting` boolean field added to the page interpolation request
- Deprecated endpoints: `GET /v2/portal/contract`, `POST /v2/portal/opportunities/search`, `GET /v2/portal/opportunities/searchable-attributes`, `GET /v2/portal/opportunity`, `GET /v2/portal/order`, `GET /v2/portal/request`

## 2026-03-18 Workflows Definition API

- `max_iterations` maximum for decision task loop configuration increased from 10 to 100

## 2026-03-16 Entity API

- New `GET /v2/entity/schemas` endpoint added, supporting `full`, `unpublished`, `exclude`, and `include` query parameters for flexible schema retrieval
- New `include` filter parameter added to `GET /v1/entity/schemas`
- New `_summary` boolean field added to schema response objects, indicating whether the schema is returned as a truncated summary

## 2026-03-16 ERP Integration API

- New `secure_proxy` use case type introduced across all use-case endpoints
- New `GET /v1/integrations/secure-proxies` endpoint lists all secure proxy use cases across integrations
- New `POST /v1/secure-proxy` endpoint proxies HTTP requests through a VPC tunnel using a configured secure proxy use case

## 2026-03-16 Webhooks API

- New optional `secureProxy` object added to webhook configuration — routes webhook HTTP requests through the VPC secure proxy; requires `integration_id` and `use_case_slug` referencing a configured ERP integration secure proxy use case

## 2026-03-12 Blueprint API

- New `POST /v2/blueprint-manifest/blueprints:publish` endpoint added for publishing a blueprint to the marketplace
- New `GET /v2/blueprint-manifest/marketplace/slugs` endpoint added for listing available marketplace slugs from the Webflow CMS

## 2026-03-12 Event: InvoiceSimulationRequested

- New `InvoiceSimulationRequested` event type introduced with fields: `meter_reading_value`, `meter_reading_date`, `customer_number`, `debitor_number`, `billing_group`, and an embedded `contract` entity reference

## 2026-03-11 Access Token API

- New `portal_preview` token type added, enabling tokens scoped for portal preview sessions
- New `portal_user_id` field added to `AccessTokenItem` responses

## 2026-03-11 Pricing API

- **Breaking:** Several fields in `ExternalCatalogPortalRequest` contract context changed type: `installment_amount` changed from `{value, currency}` object to `number`; `balance` changed from `{value, currency}` object to `number`; `customer` changed from an array to a single object; `delivery_address` changed from a single object to an array

## 2026-03-11 Submission API

- `POST /v1/submission/submissions` now returns a response body containing a `submission_id` string (previously returned `201 Created` with no body)
- Error responses (400, 401, 403, 500) are now documented for the submission creation endpoint

## 2026-03-10 Billing Event Entity

- New `invoice_number` string field added to the `billing_event` entity schema

## 2026-03-09 Message API

- New `POST /v1/message/threads/bulk:move` endpoint added for moving multiple threads to a different inbox in a single request
- New `POST /v1/message/threads/bulk:assign` endpoint added for bulk-assigning multiple threads
- New optional `assign_to` and `inbox_id` fields added to the bulk read/unread request payload

## 2026-03-07 GenAI API

- New `POST /v1/genai/search/query:generate` endpoint added — generates an AI-optimized Elasticsearch Lucene query from natural language input; accepts `input`, `schemas`, and `locale` in the request; returns `query`, `confidence`, and `intent` in the response

## 2026-03-05 ERP Integration API

- New `oauth2_password` auth type added to file proxy use case authentication configuration, with `username` and `password` credential fields

## 2026-03-04 File API

- New optional `version_only` query parameter added to `POST /v1/files` and `POST /v2/files` — when `true`, creates a new file version without overwriting top-level entity metadata
- `POST /v2/files` now accepts an array of up to 20 `BatchSaveFileVersionPayload` objects when `version_only=true`, enabling batch version saves in a single request

## 2026-03-03 Customer Portal API

- New `PRODUCT_RECOMMENDATIONS_WIDGET` widget type was added; the new `ProductRecommendationsWidget` schema (extending `TeaserWidget` with a `campaign_id` field) is now available across the `GET /v2/portal/widgets`, `GET /v2/portal/public-widgets`, and `POST /v2/portal/widgets` endpoints

## 2026-03-03 Pricing API External Catalog

- **Breaking:** The `catalog_type` enum values on `POST /integration/external-service` were renamed: `products` → `product` and `products-recommendation` → `product-recommendations`; the corresponding response schema was also renamed from `ExternalCatalogProductsRecommendationResponse` to `ExternalCatalogProductRecommendationsResponse`
- **Breaking:** The `POST /v1/public/integration/{integrationId}/products-recommendation` and `POST /v1/public/external-catalog/products-recommendation` endpoints were renamed to `product-recommendations`; new endpoints at the updated paths are now available
- **Breaking:** The `coupons` field in external catalog responses changed from an array to a single object
- New optional `before_discount_amount_subtotal` fields added to pricing line item responses
- `postal_code` is no longer a required field in availability filter requests

## 2026-03-03 Message API

- New `GET /v1/message/messages/{id}/eml` endpoint was added, returning a `302` redirect to a pre-signed URL for downloading the message as an EML file
- New optional `complete_thread` field was added to message creation and draft endpoints (`POST /v1/message/messages`, `POST /v1/message/drafts`), marking the thread as Done immediately after the message is sent

## 2026-03-02 Blueprint Manifest API

- New `POST /v2/blueprint-manifest/blueprints/{blueprint_id}:format-description` endpoint was added, which formats a blueprint description as markdown using AI (accepts a `text` field, returns `markdown`)
- **Breaking:** `compatible_apps` field was removed from `MarketplaceBlueprint` and replaced by `recommended_apps` across all blueprint endpoints
- New optional fields `docs_url`, `recommended_apps`, `required_features`, and `zip_file_name` were added to all blueprint types (`AppBlueprint`, `CustomBlueprint`, `DeployedBlueprint`, `FileBlueprint`, `MarketplaceBlueprint`)

## 2026-03-02 Workflows Definition API

- New `GET /v2/flows/templates/{flowId}/export` endpoint was added, exporting a flow template with all referenced automations resolved and bundled
- New `POST /v2/flows/templates/import` endpoint was added, importing a flow template from an export payload and creating all referenced automations in the caller's organization
- Two new `due_date_config/type` enum values were added to flow templates: `A_PRECEDING_TASK_COMPLETED` and `ALL_PRECEDING_TASKS_COMPLETED`, enabling task and phase due dates to be relative to predecessor task completion; affects all `/v2/flows/templates` endpoints

## 2026-02-27 Workflows Execution API

- The `assigned_to` field on executions, phases, and tasks now accepts variable assignment objects (`{ variable, value }`) in addition to plain user ID strings, enabling dynamic assignee resolution during workflow execution; affects `POST /v2/flows/executions`, `GET` and `PATCH /v2/flows/executions/{execution_id}`, `PATCH /v2/flows/executions/{execution_id}/phases/{phase_id}`, and task creation/update endpoints

## 2026-02-26 User API

- New passkey authentication and management endpoints were added: `POST /v2/users/public/passkeys:authenticateBegin` and `:authenticateBeginDiscoverable` start a WebAuthn authentication flow; `POST /v2/users/public/passkeys:resolveCredential` resolves user identity from a discoverable assertion; `POST /v2/users/me/passkeys:registerBegin` and `:registerComplete` handle passkey registration; `GET /v2/users/me/passkeys` lists registered passkeys; `DELETE /v2/users/me/passkeys/{credentialId}` removes a passkey
- New `passkey_enabled` boolean field was added to `LoginParameters` responses, indicating whether passkey login is available for the organization

## 2026-02-26 ERP Integration API

- **Breaking:** The `requires_vpc` field in File Proxy use-case configuration is now read-only after creation — it can no longer be set or updated via the API; affects `POST /v1/integrations/{integrationId}/use-cases`, `PUT /v1/integrations/{integrationId}/use-cases/{useCaseId}`, and their v2 equivalents

## 2026-02-26 Workflows Definition API

- `PhaseMarkedInProgress` and `PhaseSkipped` entity sync trigger event values were re-added to flow templates (reverting the 2026-02-23 removal) — affects all `/v2/flows/templates` endpoints

## 2026-02-26 Workflows Execution API

- `PhaseMarkedInProgress` and `PhaseSkipped` entity sync trigger event values were re-added to execution responses (reverting the 2026-02-23 removal); `TaskMarkedOnHold` entity sync trigger event value was also added — affects `POST /v2/flows/executions`, `GET /v2/flows/executions/{execution_id}`, `PATCH /v2/flows/executions/{execution_id}`, and `POST /v2/flows/executions:search`

## 2026-02-25 Access Token API

- New `last_used` field was added to access token responses, indicating the date the token was last used (`YYYY-MM-DD` format, 1-day accuracy); available in `GET /v1/access-tokens`, `POST /v1/access-tokens`, and `DELETE /v1/access-tokens/{id}` responses

## 2026-02-25 Billing API

- **Breaking:** `booking_date` (date) is now a required field when creating or updating billing events — affects `POST /v1/billing/events` and `PATCH /v1/billing/events/{id}`
- **Breaking:** `due_date` on `InstallmentEvent` changed from `date-time` to `date` format
- Six new billing event types were added to the `BillingEvent` union: `payment`, `dunning_fee`, `final_bill`, `bonus`, `correction`, and `custom` — clients parsing event responses should handle these new variants
- New optional fields were added to all billing event types: `direction` (debit/credit), `status` (open/closed), `related_event`, `external_link`, `attachments`, `note`, and `internal_note`

## 2026-02-25 App API

- New `CUSTOM_PAGE` app component type was added — the new `CustomPageComponent` schema includes a required `slug` field (URL route, e.g. `"zapier"`) and optional `nav_label`, `nav_icon`, and `nav_description` navigation fields; supported across all app and app-configuration endpoints

## 2026-02-25 GenAI API

- New `POST /v1/genai/entity/{slug}/{entity_id}/summary` endpoint was added to generate AI summaries for entities, streaming the response via `text/event-stream`; supports optional `language` (`de`/`en`), `variant` (`short`/`detailed`/`action_points`), and `current_summary` parameters

## 2026-02-25 Workflows Definition API

- Automation triggers and tasks in flow templates now support inline configuration: new optional `trigger_config` array on `AutomationTrigger` and new optional `action_config` object on `AutomationTask.automation_config` allow automation flows to be created or updated in place without a pre-existing ID — `automation_id` on triggers and `flow_id` on automation configs are now optional; affects all `/v2/flows/templates` endpoints

## 2026-02-24 ERP Integration API

- **Breaking:** `payload` field on event update endpoints now enforces stricter validation — string payloads require `minLength: 2` and object payloads require `minProperties: 1`; affects `POST /v1/erp/updates/events`, `POST /v2/erp/updates/events`, and `POST /v3/erp/updates/events`
- New `warnings` array was added to mapping simulation responses (`POST /v1/erp/updates/mapping_simulation`, `POST /v2/erp/updates/mapping_simulation`), reporting validation issues about the configuration such as unique ID fields referencing non-indexed attributes

## 2026-02-23 Message API

- New `POST /v2/message/threads/{id}/assign:users` endpoint was added, allowing users to be added or removed from a message thread

## 2026-02-23 Workflows Execution API

- `PhaseMarkedInProgress` and `PhaseSkipped` enum values were removed from the `trigger/event` field in entity sync responses — affects `POST /v2/flows/executions`, `GET /v2/flows/executions/{execution_id}`, `PATCH /v2/flows/executions/{execution_id}`, and `POST /v2/flows/executions:search`

## 2026-02-23 Workflows Definition API

- `PhaseMarkedInProgress` and `PhaseSkipped` enum values were removed from the `entity_sync/trigger/event` field across all flow template endpoints — affects request body of `POST` and `PUT /v2/flows/templates/{flowId}`, and responses of `GET`, `POST`, `PUT /v2/flows/templates`, `POST /v2/flows/templates:search`
- New `TaskMarkedOnHold` trigger event value was added to `entity_sync/trigger/event`, enabling entity sync rules to fire when a task is placed on hold

## 2026-02-23 Customer Portal API

- New `allowed_portal_entities` field was added to portal config request and response schemas — accepts an array of entity slugs (e.g., `contact`, `contract`) to restrict which entity types are accessible in the portal; available across all v2 and v3 portal config endpoints

## 2026-02-23 Automation API

- New `assign-thread` automation action type was added — `AssignThreadAction` and `AssignThreadConfig` schemas allow automations to add or remove assignees from message threads

## 2026-02-23 Meter Entity

- New `me_lo_id` field was added for storing the MeLo-ID (Messlokation) measurement location identifier

## 2026-02-22 Blueprint Manifest API

- New optional `archived` query parameter was added to `GET /v2/blueprint-manifest/blueprints` to filter by archived status
- New optional `archived` field was added to blueprint objects, indicating whether a blueprint is soft-deleted and hidden from the main list

## 2026-02-22 Entity API

- New `table` schema attribute type was added

## 2026-02-20 ERP Integration API

- Integration create/update/get response schemas restructured — fields now composed via `allOf[IntegrationEditableFields]`; SDK consumers should regenerate types
- `settings.autoRefresh.minIntervalBetweenSyncsMinutes` was removed from integration settings

## 2026-02-20 Core Events

- New `TariffChange` event was introduced
- New `OrderSubmission` event was introduced

## 2026-02-19 ERP Integration API

- New `file_proxy` use case type was added — `FileProxyUseCase` is now a valid variant alongside `InboundUseCase`/`OutboundUseCase`
- New optional `settings` object was added to integration create/update/get endpoints

## 2026-02-19 Webhooks API

- New `filterConditions` field was added to webhook configs, allowing event delivery to be filtered by conditions

## 2026-02-18 Customer Portal API

- New `EntitySlugConfig` support was added to entity search — accepts per-slug configuration objects with `slug`, `targets`, and `templates`
- New `include` parameter was added to entity search to side-load enrichment data (supports `active_workflow`)
- New `advanced_authentication` and `timeouts` settings were added to cognito config
- New `show_in_navigation` field was added to page configuration

## 2026-02-18 Workflows Definition API

- `assigned_to` field type changed from plain string to `oneOf[string, VariableAssignment]` — unlocks dynamic variable-based assignment

## 2026-02-18 Metering API

- `POST /v2/metering/readings` request now uses a discriminated union on the `operation` field (`CreateOrUpdateBatchReading` or `DeleteBatchReading`)

## 2026-02-13 Workflows Definition API

- New `additional_triggers` field was added to flow templates, enabling multiple trigger configurations per flow

## 2026-02-12 ERP Integration API

- New `POST /v1/integrations/{integrationId}/monitoring/timeseries` endpoint was added for querying time-series event counts

## 2026-02-11 ERP Integration API

- `POST /v1/erp/updates/events` (v1) and `POST /v2/erp/updates/events` (v2) are now deprecated — migrate to `POST /v3/erp/updates/events`
- New `ignored` and `warning` status values were added to event processing and monitoring responses

## 2026-02-11 Webhooks API

- `GET /v1/webhooks/.well-known/public-key` endpoint was reactivated with a new required `orgId` query parameter

## 2026-02-10 ERP Integration API

- New `POST /v3/erp/updates/events` endpoint was added — v3 event processing using integration-based authentication
- **Breaking:** `reverse-relations` was removed from `scope_mode` enum in inbound use case entity scope

## 2026-02-10 Webhooks API

- New `signingSecret` field was added to webhook config responses (returned once at creation time)

## 2026-02-09 Email Settings API

- New `GET /v2/outlook/connection:resolve` endpoint was added to look up an Outlook connection by email address

## 2026-02-06 Entity API

- **Breaking:** `POST /v1/entity/taxonomies/{taxonomySlug}/classifications` — `deleted` response type changed from `object` to `array`

## 2026-02-06 Customer Portal API

- New `GET /v2/portal/entity/{slug}/{id}/workflows` endpoint was added

## 2026-02-06 Order Entity

- New `coupons` relation was added

## 2026-02-05 Pricing API

- New `coupons` field was added to order responses
- New `portal` origin type was added to external catalog requests
- New `PortalContext` was added as a valid context type for external catalog integration requests

## 2026-02-05 Automation API

- New `NewEmailThreadTrigger` trigger type was added to automation flows

## 2026-02-05 Query API

- New `GET /v2/query/semantic-model` endpoint was added, returning available entity tables, relationships, and query capabilities

## 2026-02-05 Contract Entity

- New `assets` relation was added

## 2026-02-05 Order Entity

- New `opportunities` and `contracts` relations were added

## 2026-02-04 Entity API

- New `exclude` query parameter was added to `GET /v1/entity/schemas` for excluding schemas by slug
- `POST /v1/entity:graph` now returns `null` for `cardinality="one"` nodes when no entity is found

## 2026-02-04 Customer Portal API

- New `PUT /v2/portal/notifications/entity:status` endpoint was added for batch-updating notification status

## 2026-02-03 Webhooks API

- New `NONE` auth type was added, allowing webhook endpoints using standard signature auth only

## 2026-02-03 Core Events

- New `OnDemandSyncContractRequested` event was introduced
- New `OnDemandSyncCustomerRequested` event was introduced
- `MeterReadingAdded` event payload restructured — single `reading_value`/`obis_number`/`direction` fields replaced by `meter_readings` array supporting multiple counters per submission

## 2026-01-30 ERP Integration API

- Monitoring endpoints split — `POST .../monitoring/events` replaced by separate `POST .../monitoring/inbound-events` and `POST .../monitoring/outbound-events` endpoints
- Monitoring stats response restructured — flat fields replaced by `inbound` and `outbound` sub-objects

## 2026-01-30 Customer Portal API

- New `GET /v2/portal/metering/reading/allowed-range/{meter_id}` endpoint was added

## 2026-01-30 Core Events

- New required `_ack_id` field was added to all event payloads for delivery acknowledgement tracking

## 2026-01-29 Partner Directory API

- New `POST /v2/partners/{orgId}/roles` and `PUT /v2/partners/{orgId}/roles/{roleId}` endpoints were added for partner role management

## 2026-01-28 ERP Integration API

- New `GET /v1/integrations/{integrationId}/outbound-status` endpoint was added
- `event_catalog_event` and `mappings` are now required fields on `OutboundUseCase` configuration

## 2026-01-27 ERP Integration API

- New `POST /v1/integrations/{integrationId}/monitoring/access-logs` endpoint was added for API access log analytics

## 2026-01-27 Workflows Definition API

- New `message_email_address` attribute type and `attribute_sub_field` were added to decision task conditions

## 2026-01-27 Event: Service Meter Reading Added

- Payload restructured — single reading fields replaced by `meter_readings` array; `reason`/`note` removed; `counter_id`, `direction`, `status`, `reading_source` added; `meter_counter` replaced by `meter_counters` array

## 2026-01-26 User API

- New `POST /v2/user/navigations` and `GET /v2/user/navigations/{id}` endpoints were added for navigation configurations

## 2026-01-23 ERP Integration API

- New `POST .../monitoring/events` and `POST .../monitoring/stats` endpoints were added for integration monitoring

## 2026-01-23 Email Settings API

- New Microsoft 365/Outlook integration endpoints were added: connect, disconnect, connection status, shared mailbox management, and OAuth callback

## 2026-01-23 Pricing API

- New `POST /v1/public/external-catalog/products` and `POST /v1/public/external-catalog/products-recommendation` public endpoints were added

## 2026-01-22 Automation API

- New `TriggerEventAction` action type was added for explicitly triggering event catalog events from automation flows

## 2026-01-22 Permissions API

- New `parent_role` field was added to user roles, allowing inheritance from a parent role

## 2026-01-22 Notification Template Entity

- New `notification_template` entity was introduced

## 2026-01-22 Core Events

- `operation`, `activity_id`, `activity_type`, and `trigger_entity` fields were removed from event payloads

## 2026-01-21 Workflows Execution API

- New `AI_AGENT` task type was added with `AiAgentTask` schema

## 2026-01-21 Core Events

- New `_trigger_source_type` and `_trigger_source` fields were added to all event payloads, identifying the system and source that triggered each event

## 2026-01-20 Notification API

- New `POST /v1/notification/templates/send-preview` endpoint was added

## 2026-01-16 Notification API

- New notification template CRUD endpoints were added: list, create, get, update, patch, and delete

## 2026-01-15 ERP Integration API

- New v2 integration endpoints were added: `GET/PUT/DELETE /v2/integrations/{integrationId}` — v2 integrations embed use cases directly in the response
- `jsonataExpression` in meter reading configuration is now optional (previously required)

## 2026-01-15 Core Events

- New `CustomerDetailsUpdated` event was introduced
- New `ServiceMeterReadingAdded` event was introduced

## 2026-01-14 Data Management API

- **Breaking:** `related_entities_any_in_closed_or_cancelled_status` filter type was removed

## 2026-01-12 Blueprint Manifest API

- New `GET /v2/blueprint-manifest/blueprints:preview/{preview_id}` endpoint was added
- **Breaking:** `POST /v2/blueprint-manifest/blueprints:pre-install` response changed from `Blueprint` to `BlueprintPreview` schema

## 2026-01-09 Customer Portal API

- New v3 portal management endpoints were added: distribution config, email templates, entity access, extensions, external links, portal config, SSO login, user management, and CAA record validation

## 2026-01-09 Core Events

- New `BillingAccountConnectionRemoved` event was introduced
- New `GeneralRequestCreated` event was introduced
- New `LocationMoveRequested` event was introduced
- New `TerminateContractRequested` event was introduced

## 2026-01-08 Pricing API

- `postal_code` is now required in availability location filter objects

## 2026-01-08 Kanban API

- New `PUT /v1/kanban/org/default-board` and `DELETE /v1/kanban/org/default-board` endpoints were added

## 2026-01-08 Metering API

- New `POST /v1/metering/readings/{meter_id}` endpoint was added for portal-authenticated meter reading submissions

## 2026-01-07 Data Management API

- New `POST /data-management/v1/configs/{config_id}/jobs` endpoint was added to manually trigger job runs
- New `GET /data-management/v1/jobs/{job_id}` endpoint was added
- New `related_entities_workflows_only_in_closed_or_cancelled_status` filter type was added

## 2025-12-31 Event Catalog API

- New Event Catalog API launched with endpoints to list events, retrieve configurations and schemas, generate sample payloads, update configuration, search event history, and trigger events

## 2025-12-30 Customer Portal API

- `GET /v2/portal/user/files` and `GET /v2/portal/user/files/count-by-entity` are now deprecated

## 2025-12-30 Blueprint Manifest API

- New `GET /v2/blueprint-manifest/blueprints:marketplace` endpoint was added for listing installed marketplace blueprints

## 2025-12-30 Metering API

- `note` field was renamed to `remark` on meter reading create and update operations

## 2025-12-26 Location Entity

- New `location` entity was introduced with address, address_hash, and entity_relations properties

## 2025-12-23 Pricing API

- New public external catalog endpoints were added for products and product recommendations
- External catalog context now supports `CustomContext` alongside `JourneyContext`

## 2025-12-22 Customer Portal API

- **Breaking:** Meter reading `note` field was renamed to `remark`
- New `detail_schema` field was added to page configuration

## 2025-12-19 Customer Portal API

- New `self_registration_setting` values were added: `ALWAYS_CREATE_CONTACT`, `BLOCK_IF_PORTAL_USER_EXISTS`, `DISALLOW_COMPLETELY`

## 2025-12-19 Data Management API

- New endpoints were added: get config by ID, list jobs with filtering, and job report download URL
- **Breaking:** `lookback_period_months` was replaced by `lookback_period_days`
- `email` entity type was replaced by `message` in `relations_for_deletion`

## 2025-12-18 Customer Portal API

- `meter_id` is now optional (deprecated) on consumption, costs, and prices endpoints
- New `context_entities` parameter was added as a replacement

## 2025-12-17 ERP Integration API

- New `POST /v1/integrations/{integrationId}/events/replay` endpoint was added
- Use case responses now include required top-level fields: `id`, `name`, `type`, `enabled`, `integrationId`, `created_at`, `updated_at`

## 2025-12-14 Data Management API

- **Breaking:** Schedule schema simplified from daily/weekly/monthly variants to a single interval-based schedule with `frequency` and `interval_days`

## 2025-12-12 Customer Portal API

- New `assignment_mode` field was added to contract identification hook configuration
- New `EntityMatchingConfig` was added to SSO identity provider configuration

## 2025-12-12 Product API

- `tax` field on `Price` changed from an untyped schema to a `BaseRelation` reference
- `$relation` fields on coupon, price, product, and tax resources are now required

## 2025-12-11 Workflows Execution API

- New `DELETE /v2/flows/executions/{execution_id}/tasks/{task_id}/schedule` endpoint was added to cancel scheduled tasks

## 2025-12-11 Tax Entity

- `rate` property type changed from `string` to `number`

## 2025-12-10 File API

- Multiple deprecated folder and collection endpoints were removed

## 2025-12-10 Email Template API

- New `json_template` field was added to template create, update, and response schemas

## 2025-12-10 Core Events

- New `PaymentMethodUpdated` event was introduced
- New `BillingAddressUpdated` event was introduced

## 2025-12-09 ERP Integration API

- New `POST /v1/integrations/{integrationId}/events` endpoint was added for querying integration events

## 2025-12-09 Core Events

- New `InstallmentUpdated` event was introduced
- New `MeterReadingAdded` event was introduced

## 2025-12-08 Data Management API

- New `GET /data-management/v1/configs` and `POST /data-management/v1/{entity_schema}/configs` endpoints were added

## 2025-12-08 IBAN API

- **Breaking:** IBAN validation endpoint moved from `POST /v1/iban:validate` to `POST /v1/public/iban:validate`

## 2025-12-05 ERP Integration API

- New `POST /v2/erp/updates/mapping_simulation` endpoint was added for v2 mapping format simulation
- New `_append_all` operation and `relation_refs` field were added to use case field configuration

## 2025-12-02 ERP Integration API

- **Breaking:** Use case create/update request body changed to a discriminated union (`CreateInboundUseCaseRequest | CreateOutboundUseCaseRequest`)
- New `GET .../use-cases/{useCaseId}/history` endpoint was added for use case configuration history

## 2025-12-02 Webhooks API

- New `POST /v1/webhooks/configs/{configId}/events/replay-batch` endpoint was added for batch event replay
- `GET /v1/webhooks/configs/{configId}/events` was deprecated

## 2025-12-01 ERP Integration API

- New `POST /v2/erp/updates/events` endpoint was added — v2 event processing using `integration_id`
- New `PUT/DELETE /v1/integrations/{integrationId}/app-mapping` endpoints were added
- `UseCase` schema split into `InboundUseCase` and `OutboundUseCase` discriminated variants

## 2025-11-30 Data Management API

- New `POST /data-management/v1/{entity_schema}/query` endpoint was added

## 2025-11-28 Template Variables API

- New `POST /v2/template:replace` endpoint was added, preserving original data types instead of stringifying

## 2025-11-27 Workflows Execution API

- New `ON_HOLD` status value was added to step and task status enum
- `update_entity_attributes` was replaced by `entity_sync` with a richer schema including typed trigger events

## 2025-11-26 Customer Portal API

- New `POST /v3/portal/partner/{id}/disable` and `POST /v3/portal/partner/{id}/enable` endpoints were added
- `USER_ACCOUNT_SELF_MANAGEMENT` was removed from `self_registration_setting` enum and replaced by a dedicated boolean

## 2025-11-26 Partner Directory API

- New partner user management endpoints were added: list users, create user, delete user, list roles, assign/unassign roles

## 2025-11-26 GenAI API

- New `POST /v1/genai/erp/mapping:generate` endpoint was added for AI-generated ERP mapping configurations

## 2025-11-25 File API

- New File Collections API was introduced with CRUD endpoints, replacing the deprecated File Folders API
- New slug-based collection endpoints were added alongside entity-based endpoints

## 2025-11-25 Pricing API

- New `POST /v1/public/integration/{integrationId}/products-recommendation` endpoint was added

## 2025-11-25 Pricing API External Catalog

- **Breaking:** `catalog_type` field is now required in the request context
- Response body changed from a plain array to a discriminated union based on `catalog_type`

## 2025-11-24 Entity API

- New `POST /v1/entity:graph` endpoint was added for traversing entity relationship graphs with configurable node schemas, edges, and cardinality

## 2025-11-23 Customer Portal API

- **Breaking:** `app_id`, `hook_id`, and `extension_id` fields are now required in extension hook configuration (previously optional)

## 2025-11-20 Portal User Entity

- New `represents` relation was added

## 2025-11-20 Contact Entity

- `represents_contact` relation was removed

## 2025-11-19 Pricing API

- `days` was added as a billing duration unit across all duration fields (billing, notice, renewal, termination)

## 2025-11-19 Ticket Entity

- `title` was renamed to `ticket_title`
- `number` was renamed to `ticket_number`

## 2025-11-19 Notes API

- `created_by` field changed from a plain string/number ID to a structured object with `type`, `user_id`, `display_name`, and other fields

## 2025-11-18 Workflows Execution API

- New `revert_execution` option was added to task patch — resets succeeding tasks to PENDING when updating a previous task

## 2025-11-17 Pricing API

- New `reference_date` parameter was added to compute-price requests
- `tax` field type changed from a free-form object to a `Tax` schema reference

## 2025-11-17 Webhooks API

- Three deprecated v1 failure endpoints were removed

## 2025-11-17 Journey Config API

- New `logicsV4` field was added, supporting a more expressive logic rule format with per-rule IDs, conditions, actions, and settings

## 2025-11-14 ERP Integration API

- New Integration management CRUD endpoints were added: `GET/POST/PUT/DELETE /v1/integrations`
- New Use Case management CRUD endpoints were added: `GET/POST/PUT/DELETE /v1/integrations/{id}/use-cases`

## 2025-11-12 Asset Entity

- New `asset` entity was introduced with properties including title, serial number, manufacturer, model, maintenance dates, and relations to customer, contract, meter, and ticket

## 2025-11-10 ERP Integration API

- `payload` field in event processing and mapping simulation now accepts a JSON object directly (previously only serialised strings)

## 2025-11-10 Customer Portal API

- New partner management endpoints were added: invite, list, resend invitation, and revoke

## 2025-11-07 Customer Portal API

- New `POST /v2/portal/entity:get` endpoint was added for retrieving a single entity by ID

## 2025-11-06 Customer Portal API

- **Breaking:** Enum constraints on the `schema` field in page configuration were removed — now accepts any string slug

## 2025-11-06 Core Entities

- New `external_id` property was added to Contact, Contract, Billing Account, Meter, and Meter Counter entities

## 2025-11-06 Billing Account Entity

- `billing_address` field type changed from a relation reference to an inline address object
- `payment_method` items restructured to include a typed `type` enum and structured `data` object

## 2025-11-04 Email Settings API

- New `GET /v2/email-settings/inbox-buckets` endpoint was added

## 2025-11-03 Webhooks API

- New `POST /v2/webhooks/configs/{configId}/events` endpoint was added for listing and filtering webhook events

## 2025-10-31 Message API

- New `POST /v1/message/threads/{id}:move` endpoint was added for moving threads between inboxes

## 2025-10-30 ERP Integration API

- v2 mapping format support was added to mapping simulation with `events` mapping object
- Relation `operation` field restricted to enum values `_set` and `_append`

## 2025-10-29 Automation API

- New `entity_exists` and `entity_does_not_exist` condition operations were added

## 2025-10-22 ERP Integration API

- New `POST /v1/erp/updates/mapping_simulation` endpoint was added for dry-running payload transformations

## 2025-10-22 GenAI API

- New `GET /v1/genai/entity/{slug}/{entity_id}/summary` endpoint was added for retrieving AI-generated entity summaries

## 2025-10-17 ERP Integration API

- New `deduplication_id` field was added to event payloads for idempotency control
- New `skipped` status was added for deduplicated events

## 2025-10-15 Customer Portal API

- New `GET /v2/portal/billing/accounts/{id}` endpoint was added

## 2025-10-14 Customer Portal API

- **Breaking:** `contracts` and `filters_schema` were removed from entity search request; replaced by `filters_context`

## 2025-10-13 Blueprint Manifest API

- All v1 blueprint manifest endpoints were deprecated in favor of v2

## 2025-10-09 Workflows Definition API

- New `JourneyAutomationTrigger` was added for journey-based automation triggers on flow templates

## 2025-10-08 Customer Portal API

- **Breaking:** `END_CUSTOMER_PORTAL` and `INSTALLER_PORTAL` enum values were removed from the `origin` parameter — now accepts any string
- New `POST /v3/portal/config/swap` endpoint was added

## 2025-10-08 Email Settings API

- New email address management endpoints were added: list, create, get, update, delete, provision, and set primary
