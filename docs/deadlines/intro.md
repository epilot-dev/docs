---
title: Switching Deadlines
sidebar_position: 0
description: "Calculate contract switching deadlines for power and gas in the German energy market, based on regulatory rules, working days and holidays, via API or a standalone library."
---

# Contract Switching Deadlines

[[API Docs](/api/deadlines)] [[Standalone Library](https://www.npmjs.com/package/@epilot/switching-deadlines)]

German energy market regulations impose strict deadlines for power and gas contract switching. Since June 2025, power contracts without minimum terms can switch within 24 hours. Gas switching takes 10-13 working days, with retrospective switches possible within six weeks for relocation and new registration scenarios.

For background on the processes and the working-day calendar behind these deadlines, see [German Energy Market](/docs/energy-market/overview) and [Market Communication (MaKo)](/docs/energy-market/market-communication#deadlines).

epilot provides two ways to calculate and validate these deadlines:

- **Switching Deadlines API** -- a [REST API](/api/deadlines) that calculates and validates supplier switching deadlines for power and gas.
- **Open-source library** -- the [Switching Deadlines library](https://github.com/epilot-dev/switching-deadlines) for Node.js. This library powers the API and is freely available. See the [library documentation](/docs/deadlines/deadlines-library/) for usage.
