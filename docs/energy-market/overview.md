---
title: German Energy Market
sidebar_position: 1
description: "Background on the German energy market for developers and AI agents working with epilot: why the market is unbundled, the market roles, and the location identifiers (MaLo, MeLo) that appear in epilot data."
---

# German Energy Market

epilot customers are energy suppliers, grid operators and solution providers in Germany and Austria. Their processes follow the rules of a regulated market, and much of the data you meet in epilot (MaLo IDs, meter numbers, switching dates, installments) only makes sense with that market in mind.

This section explains the background for developers, integrators and AI agents. It is not a specification: the binding rules are published by the Bundesnetzagentur (BNetzA) and the BDEW, linked at the end of each page. German terms and abbreviations are given in brackets because customers use them.

| Page | What it covers |
|---|---|
| This page | Why the market is split up, the market roles, the location identifiers |
| [Market Communication (MaKo)](/docs/energy-market/market-communication) | How market partners exchange data: processes, message types, deadlines, format releases |
| [Where epilot Fits](/docs/energy-market/epilot-and-mako) | What epilot does and does not do in these processes, and what that means for integrations |

## An unbundled market

Until 1998 a local utility (*Stadtwerk*) generated the power, ran the grid, read the meter and sent the bill. Liberalisation split those jobs into separate businesses (unbundling, *Entflechtung*). Often they are separate companies; sometimes they are departments of the same utility that are legally required to treat each other as strangers.

**Because no single party holds all the data, every energy process is a standardised message exchange.** A supplier that wants to serve a customer owns neither the cable nor the meter. It registers the customer with the grid operator, receives meter readings from the metering point operator, and books the energy into a balancing group. Each step is a regulated message with a regulated deadline: see [Market Communication](/docs/energy-market/market-communication).

Two consequences:

- **Switching supplier moves no electrons.** It only changes which supplier and balancing group a delivery point is assigned to.
- **Not every commodity works like electricity.** Gas converts volume to energy, water has no supplier switching, and district heating has no nationwide market.

## Market roles

Market communication addresses parties by **role and market partner ID**, not by company name. One company can hold several roles.

| Role | German (abbr.) | Main job | Can the customer switch? |
|---|---|---|---|
| Supplier | Lieferant (LF) | Sells energy to the customer and bills it | Yes, at any time |
| Distribution grid operator | Verteilnetzbetreiber (VNB / NB) | Runs the local grid, assigns customers to suppliers, charges grid fees | No, local monopoly |
| Transmission system operator | Übertragungsnetzbetreiber (ÜNB) | Runs the high-voltage grid and balancing settlement | No |
| Metering point operator | Messstellenbetreiber (MSB) | Installs and reads meters. By default the local grid operator (gMSB); the customer may choose another (wMSB) | Yes |
| Balancing group manager | Bilanzkreisverantwortlicher (BKV) | Keeps the energy bought and consumed in balance | Indirectly, via the supplier |
| Default supplier | Grundversorger | Supplies households that have no contract | No, set by law |

A municipal utility is often grid operator, default metering point operator, default supplier **and** competitive supplier at once, and still has to exchange messages with itself under separate market partner IDs.

## Locations and identifiers

The grid operator describes every supply point with a set of objects, each with its own ID:

| Object | German (abbr.) | ID format | Answers |
|---|---|---|---|
| Market location | Marktlokation (MaLo) | 11 digits, the last one a check digit | Where is energy delivered or generated? Contracts, balancing and billing hang off it |
| Metering location | Messlokation (MeLo) | 33 characters, starting with `DE` | Where is it measured? |
| Grid location | Netzlokation (NeLo) | 11 characters | Where is energy handed over to the grid? |
| Technical resource | Technische Ressource (TR) | 11 characters | Which device sits behind it: PV system, battery, heat pump, charge point |
| Controllable resource | Steuerbare Ressource (SR) | 11 characters | What may the grid operator control under § 14a EnWG? |

For a simple household, MaLo, MeLo and grid location coincide. They are still separate objects, so the same model works for a house with PV, battery and heat pump.

**The MaLo ID is the key that matters most for epilot.** A supplier cannot register a customer without it. Journeys capture it with the order, together with the meter number; [contracts and meters](/docs/entities/core-entities#meter) synced from the ERP carry it. Validate it as early as possible: a typo caught in a journey costs nothing, the same typo found by the grid operator delays the customer's supply start.

## The three contracts behind one bill

A household signs one contract and receives one bill. Behind it sit three legal relationships:

| Contract | Between | Regulates |
|---|---|---|
| Supply contract (*Energieliefervertrag*) | Customer and supplier | Price, term, notice period, installments |
| Supplier framework contract (*Lieferantenrahmenvertrag*) | Supplier and grid operator | Grid usage for all of the supplier's customers in that grid. The customer pays the grid fees but never sees this contract |
| Metering contract (*Messstellenvertrag*) | Customer and metering point operator | Operating and reading the meter |

That is why one energy bill contains grid fees, metering charges, levies and taxes collected on behalf of others.

## Sources

- [BDEW: market communication and EDI@Energy documents](https://www.bdew.de/energie/marktkommunikation-edi-energy-dokumente-/)
- [BNetzA: data formats for market communication](https://www.bundesnetzagentur.de/DE/Beschlusskammern/BK06/BK6_83_Zug_Mess/835_mitteilungen_datenformate/Datenformate-node.html)
- [BO4E: an open data model for the German energy market](https://bo4e.github.io/BO4E-python/latest/)
