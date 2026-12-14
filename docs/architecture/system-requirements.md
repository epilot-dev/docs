---
sidebar_position: 8
title: System Requirements
description: "Hardware, operating system and browser requirements for epilot 360, epilot Portals and epilot Journeys."
---

# System Requirements

epilot is a web application: there is nothing to install. Everything runs in the browser, for your own users in epilot 360 as well as for your customers and partners in Portals and Journeys.

## Hardware & Operating System

[epilot recommends](https://www.epilot.cloud/en) a business-grade desktop or laptop from the past 5 years running a currently supported version of Windows or macOS (a version that still receives security updates from its vendor).

## Supported Browsers for epilot 360

Use a recent version of one of these browsers to access the epilot 360 portal (`portal.epilot.cloud`):

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Apple Safari

Keep automatic browser updates turned on so you always run a supported version.

:::warning Internet Explorer is not supported

Legacy browsers like Internet Explorer are incompatible with epilot's modern web stack.

:::

The 360 portal also works in mobile browsers, but not all experiences are optimized for mobile use. For day-to-day work, use a desktop or laptop.

## Mobile & Tablet Browsers

[epilot Portals](/docs/portals/customer-portal), including the B2B and installer portals, and [epilot Journeys](/docs/journeys/journey-builder) have responsive web designs. They work directly in modern mobile browsers, such as Safari on iOS and Chrome on Android, without requiring a separate app download.

On desktop, Portals and Journeys support the same browsers as epilot 360.

:::tip

To ship your customer portal as a native app in the App Store and Google Play on top of the web version, see [Mobile App](/docs/portals/mobile-app).

:::

### Embedded Journeys

When you [embed a Journey](/docs/journeys/embedding) on your own website, the Journey runs in your visitor's browser, so the same browser support applies to your website's visitors.

## Network

epilot needs outbound HTTPS access to epilot domains (`*.epilot.cloud`, `*.sls.epilot.io`), including WebSocket connections over TLS (`wss://`) for real-time updates. If your organization uses a firewall or proxy with TLS inspection, make sure these connections are allowed. See the [epilot Help Center](https://help.epilot.cloud) for the full list of domains.
