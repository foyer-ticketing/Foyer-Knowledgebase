---
title: Getting started
description: A quickstart guide.
sidebar:
  order: 1
---
Foyer is a ticketing app for Shopify that lets venues sell timed-entry and event tickets directly from their online store. Customers choose a date and entry time on the product page, and you manage capacity and attendance from within Shopify.

Before you start, you'll need:

- A Shopify store with Foyer installed.
- A product template with the Foyer App Theme Extension added
- Access to the Online Store theme editor, Shopify Admin and Shopify Flow

## Quick Setup

### Create the product

In Shopify, add a new product for your tickets. Set the theme template to foyer-product and tag the product foyer-ticket to connect it to Foyer.

See:

- [How to set up a product template with Foyer ticket](https://guide.foyerticketing.xyz/guides/how-to-set-up-a-product-template-with-foyer-ticket-selector/)  
- [Create your ticket product in Shopify](https://guide.foyerticketing.xyz/guides/create-tickets/)
- [Inventory and shipping section](https://guide.foyerticketing.xyz/guides/inventory-and-shipping/)

### Add ticket types as variants, and set their variant metafields.

Add each ticket type (for example Adult, Under 18s, Concession) as a variant of your product. Then set the variant metafields: add a Ticket Description for each ticket and set its Gift Aid eligibility. You can also offer an optional with/without donation view, which requires Giftaidable to be set.

**Additional metafields for integrations are covered in Advanced setup" linking to that section.**

See:

- Ticket variants (this bit includes a link to Shopify’s Variants)
- [Ticket descriptions](https://guide.foyerticketing.xyz/ticket-settings/variant-settings/#ticket-description)
- [Gift Aid](https://guide.foyerticketing.xyz/ticket-settings/variant-settings/#gift-aid)
- [With/without donation view](https://guide.foyerticketing.xyz/ticket-settings/variant-settings/#withwithout-donation-view) (add the note that this requires the Gift Aid product metafields to be set)

### Set product metafields(optional).

Product metafields add extras to the ticket selector: a donation ask message, an upsell suggestion, a discount banner, a cap on tickets per order, and your Gift Aid wording. Foyer also has further metafields for more advanced setups. These are optional and covered in Advanced setup.

See:

- [Donation ask](https://guide.foyerticketing.xyz/ticket-settings/product-settings/#donation-message)
- [Upselling](https://guide.foyerticketing.xyz/ticket-settings/product-settings/#upselling)
- [Discounts](https://guide.foyerticketing.xyz/ticket-settings/product-settings/#discounts)
- [Gift Aid heading and text](https://guide.foyerticketing.xyz/ticket-settings/product-settings/#gift-aid)

\*Then add the notes: The Gift Aid heading and text require Giftaidable to be set in step 2 and Discounts also need a matching discount created in Shopify Admin.

### Add entry timeslots in Foyer.

Open the Foyer app and find your product under Events requiring entry timeslots. Choose Add entry timeslots, then pick the event type. Use Recurring for ongoing opening hours, with one timeslot, multiple timed entries, or closed days. Use One-off for a single event with its own capacity and timings. Save to create your timeslots, and customers can then choose a date and time at checkout.

See:

- [Find your product in Foyer]()
- [Creating a recurring event](https://guide.foyerticketing.xyz/guides/configure-timeslots/#creating-a-recurring-event)
- [Creating a one-off event](https://guide.foyerticketing.xyz/guides/configure-timeslots/#creating-a-one-off-event)
