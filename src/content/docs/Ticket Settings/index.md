---
title: Metafields
description: How Foyer uses Shopify metafields to customise your tickets.
sidebar:
  order: 200
---
Foyer uses Shopify metafields to add extra information and copy to your ticket products. They control things like ticket descriptions, Gift Aid, donation messages, upsell suggestions and discount banners.

## Where to find them

Metafields are edited in the **Metafields** block in Shopify admin. All Foyer metafields start with "Foyer -", so you can spot them easily in the list.

See Shopify's guide on [Metafields](https://help.shopify.com/en/manual/custom-data/metafields).

## Product and variant metafields

Metafields exist at two levels.

**Product metafields** apply to the whole ticket product, for example the donation ask or the upsell message.

![Screenshot of product metafields](../../../assets/product%20metafields.png)

**Variant metafields** apply to a single ticket type, like Adult or Concession. Use them for details that differ between tickets, such as the ticket description or Gift Aid eligibility.

![Screenshot of ticket metafields](../../../assets/ticket_metafields.png)

:::note  
Most metafields are optional. You only need the ones for the features you want to use. The fields covered in this section are the ones relevant to setting up your tickets. The remaining metafields are used for app administration and are configured internally for higher-tier plans.
:::

## How to set up metafields in Shopify Admin

ADD SCREENSHOTS

## All Foyer metafields

|  |  |  |
| ------------------------------------- | -------------------- | ------------------------------------------------------------------------------------- |
| **Variant metafield definitions** |  |  |
| **Foyer - SOR Commission Percentage** | **Single line text** | **Sale-or-return commission %. Overrides the product value.** |
| **Foyer - Xero Tax Rate** | **Single line text** | **Exact Xero tax rate NAME. Overrides the product value.** |
| **Foyer - Xero Account Code** | **Single line text** | **Xero nominal. Overrides the product value. Foyer reads the leading 4 digits only.** |
| **Foyer - Membership Type** | **Single line text** |  |
| **Foyer - Product Type** | **Single line text** |  |
| **Foyer - Membership Card** | **True or false** |  |
| **Foyer - Ticket Description** | **Single line text** |  |
| **Foyer - Giftaidable** | **True or false** |  |
| **Product metafield definitions** |  |  |
| **Foyer - Max Tickets** | **#Integer** |  |
| **Foyer - Membership Type** | **Single line text** |  |
| **Foyer - Donation Ask** | **Single line text** |  |
| **Foyer - Upsell Heading** | **Single line text** |  |
| **Foyer - Upsell Text** | **Multi-line text** |  |
| **Foyer - Upsell Product** | **Product** |  |
| **Foyer - Discount Icon** | **Single line text** |  |
| **Foyer - Discount Message** | **Single line text** |  |
| **Foyer - Discount Type** | **Single line text** |  |
| **Foyer - Gift Aid Heading** | **Single line text** |  |
| **Foyer - Gift Aid Text** | **Multi-line text** |  |
| **Foyer - Product Type** | **Single line text** |  |