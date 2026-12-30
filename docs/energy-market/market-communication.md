---
title: Market Communication (MaKo)
sidebar_position: 2
description: "How German energy market partners exchange data (Marktkommunikation, MaKo): the regulated processes, EDIFACT message types, Prüfidentifikatoren, deadlines and the twice-yearly format releases."
---

# Market Communication (MaKo)

Market communication (*Marktkommunikation*, MaKo) is the regulated exchange of messages between [market partners](/docs/energy-market/overview#market-roles): registrations, master data, meter readings and invoices. It runs behind every customer-facing energy process. epilot does not send or receive these messages; see [Where epilot Fits](/docs/energy-market/epilot-and-mako).

## The rules: processes set by the BNetzA

The BNetzA sets the processes in decisions (*Festlegungen*):

| Rules | Covers |
|---|---|
| **GPKE** | Supplying electricity customers, including supplier switching, move-in and move-out |
| **GeLi Gas** | The same for gas |
| **WiM** | Switching the metering point operator, meter changes |
| **MaBiS** / **GaBi Gas** | Balancing settlement for electricity and gas |
| **MPES** | Generation units, such as PV systems feeding into the grid |

Since **6 June 2025**, a supplier switch in electricity must be possible within 24 hours (LFW24, § 20a EnWG): supply with the new supplier can start the next day.

## Messages

The messages are **EDIFACT**, a standard text format for business documents. The most common types:

| Message | Used for |
|---|---|
| **UTILMD** | Master data: registration, deregistration, supplier switch, master data changes |
| **MSCONS** | Meter readings and load curves |
| **INVOIC** / **REMADV** | Invoices between market partners (for example grid fees) and the payment advice |
| **APERAK** / **CONTRL** | Acceptance or rejection of a message / syntax errors |
| **ORDERS** / **ORDRSP** | Orders and responses, for example to a metering point operator |
| **UTILTS** | Time windows and formulas, for example for time-variable grid fees |

Messages travel over **AS4**, a secured web-service protocol, mandatory since 1 April 2024 for electricity and 1 April 2025 for gas. Some newer steps use JSON APIs alongside EDIFACT, such as the MaLo identification a supplier calls before registering a customer.

### MIG, AHB and Prüfidentifikator

Each message type is specified in two documents, updated with every format release:

- the **MIG** (Message Implementation Guide): the syntax, which segments and fields exist;
- the **AHB** (*Anwendungshandbuch*): the rules per use case, which fields are mandatory and which codes are allowed.

The link between them is the **Prüfidentifikator (PID)**, a five-digit number in each message that names its exact use case. For example, **55001** is a supplier registering a consuming market location in electricity. The receiver checks the message against the AHB rules for that PID. Utility staff often refer to cases by PID, so it is worth asking for it when a process fails.

## A supplier switch, simplified

1. The customer signs with a new supplier, for example in an epilot journey.
2. The new supplier identifies the market location (MaLo ID) and **registers** it with the grid operator (UTILMD).
3. The grid operator **confirms or rejects** the registration. Until it confirms, the supply start is not certain.
4. The previous supplier is told that its supply ends, and sends the customer a final bill.
5. The metering point operator sends the **meter reading** for the switching date (MSCONS) to both suppliers.

Typical reasons for a rejection: the MaLo ID is wrong or unknown, another supplier already has the period, the requested date breaks a deadline, or a required field is missing. Open debts with the previous supplier are not a valid reason to reject a switch.

## Deadlines

MaKo deadlines count **working days** on the energy market's own calendar:

- Saturdays, Sundays and public holidays are not working days.
- A public holiday in **any one federal state** counts as a holiday for the whole market.
- **24 and 31 December** are always non-working days.

Lead times differ by commodity and case: one or two working days for an electricity switch, 10 to 13 working days for gas. The [Switching Deadlines API and library](/docs/deadlines/intro) calculate the earliest possible start date, including this calendar.

Replies have deadlines too: for most messages the receiver must send its APERAK by 12:00 on the next working day.

## Format releases: every April and October

On **1 April and 1 October** each year, new versions of the message formats become binding for every market partner at once. The BNetzA publishes the final versions about six months ahead. Utilities and their software vendors implement and test the change with their market partners in that window.

For anyone building for utilities, **March/April and September/October are freeze periods**: ERP teams are busy, test data is rebuilt, and go-lives are best planned around them.

## Newer processes

- **Energy sharing (§ 42c EnWG):** since 1 June 2026, consumers can share electricity from a jointly operated plant, typically PV, within one distribution grid; from 1 June 2028 also with directly neighbouring grids. It works within the existing supplier and balancing-group system.
- **E-mobility (NZR-EMob):** a charge point operator can run a virtual balancing area, so the energy of each charging session can go to the driver's own supplier (BNetzA decision BK6-20-160).
- **Controllable devices (§ 14a EnWG):** grid operators may dim heat pumps, wallboxes and batteries in exchange for reduced grid fees, optionally with time-variable grid fees.

## Sources

- [BNetzA: data formats for market communication (Mitteilungen)](https://www.bundesnetzagentur.de/DE/Beschlusskammern/BK06/BK6_83_Zug_Mess/835_mitteilungen_datenformate/Datenformate-node.html)
- [BDEW: market processes](https://www.bdew.de/service/marktprozesse/) · [EDI@Energy documents](https://www.bdew.de/service/edi-at-energy-dokumente/)
- [§ 20a EnWG: supplier switching](https://www.gesetze-im-internet.de/enwg_2005/__20a.html) · [§ 42c EnWG: energy sharing](https://www.gesetze-im-internet.de/enwg_2005/__42c.html)
- [BNetzA BK6-21-282: AS4 in electricity](https://www.bundesnetzagentur.de/DE/Beschlusskammern/1_GZ/BK6-GZ/2021/BK6-21-282/BK6-21-282_Beschluss_vom_31.03.2022.html)
