---
sidebar_position: 1
title: Overview
---

# Integrations

epilot provides multiple integration paths depending on your use case -- from high-level ERP synchronization to low-level API batching and custom form submissions.

## Integration Options

| Approach | Use case | Entry point |
|---|---|---|
| **[Integration Toolkit](/docs/integrations/integration-toolkit/overview)** | Standardized ERP integration with mapping, monitoring, and event-driven sync | Best for energy-sector ERP systems (SAP, Wilken, Schleupen) |
| **[Batch API](/docs/integrations/batch-api)** | Execute multiple API calls in a single request | Best for bulk data operations and middleware with message quotas |
| **[3rd Party Journeys](/docs/integrations/3rd-party-journeys)** | Submit data from external forms and frontends | Best for custom checkout flows and headless integrations |
| **[HEMS Provider API](/docs/integrations/hems-provider-api)** | Connect a home energy management platform as the device layer behind epilot's HEMS experience | Best for HEMS and device-cloud partners |
| **[Webhooks](/docs/integrations/webhooks)** | Receive real-time event notifications | Best for event-driven architectures |
| **[Public APIs](/api)** | Direct API access to all platform capabilities | Best for custom integrations with full control |

## Business Events

epilot emits business events for the things that happen in your organization. [Core Events](/docs/integrations/core-events) ship with the platform; [Custom Events](/docs/integrations/custom-events) are authored by your organization and projected from your own entity attributes. Both are consumed the same way — through [webhooks](/docs/integrations/webhooks), automations, or the [Event Catalog API](/api/event-catalog).

## Rate Limits

All epilot APIs enforce [rate limits](/docs/integrations/rate-limits) to ensure fair usage. Use the Batch API or Integration Toolkit for high-volume operations.

## Authentication

Integration APIs support two authentication methods:

| Method | Use case |
|---|---|
| **[Access Tokens](/docs/auth/access-tokens)** | Server-to-server integrations with scoped permissions |
| **[Publishable Tokens](/docs/auth/token-types)** | Client-side integrations (e.g., journey embeds, public cart checkout) |

See [Authentication](/docs/auth/authentication) for details.
