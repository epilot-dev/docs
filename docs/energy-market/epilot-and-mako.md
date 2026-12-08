---
title: Where epilot Fits
sidebar_position: 3
description: "What epilot does and does not do in German energy market processes: epilot runs the customer-facing side and hands off to the ERP or billing system, which handles market communication (MaKo)."
---

# Where epilot Fits

**epilot does not send or receive market communication (MaKo) messages.** It runs the customer-facing side of energy processes: sales journeys, the customer portal, service in epilot 360. Market communication, energy billing and balancing run in the customer's ERP or billing system, often with a specialised MaKo service.

The hand-off point is that ERP. epilot delivers clean, validated orders and requests to it, and receives contracts, meters, readings and billing data back through the [Integration Toolkit](/docs/integrations/integration-toolkit/use-cases).

## Who does what

| Process | epilot | ERP / billing system and MaKo |
|---|---|---|
| New customer or supplier switch | Journey collects the order with MaLo ID, meter number, previous supplier and desired start date, [checked against switching deadlines](/docs/deadlines/intro) | Registers the market location with the grid operator, handles confirmation or rejection |
| Move-in, move-out | Portal or journey captures the move | Registers or deregisters the market location |
| Meter reading | Portal or journey captures the reading | Validates it and passes it on to market partners where required |
| Termination, tariff change | Portal or journey captures the request | Terminates or changes the contract; tariff changes with the same supplier need no market communication |
| Installments, invoices, payments | Shows billing data and installment plans; captures changes such as a new installment amount or bank details | Bills energy, collects payments, sets installment plans |
| Grid fees, balancing, metering point operation | Not involved | Exchanged with grid operator, metering point operator and balancing parties |

See [Integration Toolkit use cases](/docs/integrations/integration-toolkit/use-cases) for the inbound and outbound flows behind each row.

## What this means when you build

- **A switch has an uncertain outcome.** The contract is signed in the journey, but the supply start is only fixed once the grid operator confirms. Give the order its own state (such as "registration running") and treat a rejection as a case to clarify with the customer, not as an error.
- **Validate early.** A wrong MaLo ID or an impossible start date costs nothing to fix in the journey and causes a rejection, a delay or a wrong bill later.
- **Use the market calendar.** Switching dates count working days on the energy market's calendar, not a regional one. Use the [Switching Deadlines API](/docs/deadlines/intro) instead of calculating by hand.
- **Expect data to arrive later.** Confirmations, meter readings and invoices come back from the ERP after market partners have answered. Design portal pages and automations for data that is not there yet.
- **Plan around format releases.** In March/April and September/October, customers' ERP and MaKo teams are busy with the twice-yearly format change; integration go-lives fit better outside those weeks.

## Further reading

- [German Energy Market](/docs/energy-market/overview): roles and identifiers
- [Market Communication (MaKo)](/docs/energy-market/market-communication): processes, messages and deadlines
- [Integration Toolkit](/docs/integrations/integration-toolkit/use-cases): connecting epilot to ERP and billing systems
