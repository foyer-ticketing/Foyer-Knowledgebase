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

:::steps

1. In your Shopify admin, go to **Settings &gt; Metafields and metaobjects** (this may appear as **Custom data**).
2. Choose **Products** or **Variants**, depending on which table the metafield is in.
3. Click **Add definition**.
4. In **Name**, enter the name exactly as shown in the table, for example `Foyer - Ticket Description`.
5. Edit **Namespace and key** so it matches the table exactly, for example `custom.description`. Shopify fills this in automatically, so replace the whole value.
6. Select the type shown in the table, for example **Single line text**.
7. Check the key again, then click **Save**.

For more detail, see Shopify's guide to [creating custom metafield definitions](https://help.shopify.com/manual/metafields/metafield-definitions/creating-custom-metafield-definitions).

:::

:::caution
You only get one chance to set the namespace and key. Once the definition is saved, they can't be edited.
:::

### Adding a value

Open the product or variant, find the **Metafields** section, fill in the field and click **Save**.

ADD SCREENSHOTS

## Metafield reference

### Product metafields

| Name | Key | Type | Description |
| --------------------------------- | ------------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Foyer - Ticket Note | foyer.ticket\_note | Multi-line text | Shown in the ticket email under the event's date, and in the calendar entry. Plain text. Leave blank for no note. |
| Foyer - SOR Commission Percentage | foyer.sor\_commission\_pct | Single line text | Sale-or-return commission %. Must pair with the matching T10/T11/T12 rate. |
| Foyer - Xero Tax Rate | foyer.xero\_tax\_type | Single line text | Exact Xero tax rate NAME. Resolved against the client's own org. |
| Foyer - Xero Account Code | foyer.xero\_account\_code | Single line text | Xero nominal. Foyer reads the leading 4 digits only. |
| Foyer - Max Tickets | foyer.max\_tickets | #Integer |  |
| Foyer - Membership Type | foyer.beacon\_membership\_type | Single line text |  |
| Foyer - Donation Ask | custom.donation\_ask | Single line text |  |
| Foyer - Upsell Heading | custom.upsell\_heading | Single line text |  |
| Foyer - Upsell Text | custom.upsell\_text | Multi-line text |  |
| Foyer - Upsell Product | custom.upsell\_product | Product |  |
| Foyer - Discount Icon | custom.foyer\_discount\_icon | Single line text |  |
| Foyer - Discount Message | custom.foyer\_discount\_message | Single line text |  |
| Foyer - Discount Type | custom.foyer\_discount\_type | Single line text |  |
| Foyer - Gift Aid Heading | custom.gift\_aid\_heading | Single line text |  |
| Foyer - Gift Aid Text | custom.gift\_aid\_text | Multi-line text |  |
| Foyer - Product Type | foyer.product\_type | Single line text |  |
| Foyer - Xero Tracking Category | foyer.xero\_tracking\_category | Single line text | The Xero tracking option for this product's sales, exactly as it's named in Xero. Leave blank to use the tracking set in Foyer Admin's Settings under Xero. |

### Variant metafields

| Name | Key | Type | Description |
| --------------------------------- | ------------------------------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Foyer - Direct Debit Price | foyer.dd\_price | True or false | True if this variant is the reduced price for members who will pay by Direct Debit. A till sale of it adds the set-up line to the Welcome email. |
| Foyer - SOR Commission Percentage | foyer.sor\_commission\_pct | Single line text | Sale-or-return commission %. Overrides the product value. |
| Foyer - Xero Tax Rate | foyer.xero\_tax\_type | Single line text | Exact Xero tax rate NAME. Overrides the product value. |
| Foyer - Xero Account Code | foyer.xero\_account\_code | Single line text | Xero nominal. Overrides the product value. Foyer reads the leading 4 digits only. |
| Foyer - Membership Type | foyer.beacon\_membership\_type | Single line text |  |
| Foyer - Product Type | foyer.product\_type | Single line text |  |
| Foyer - Membership Card | foyer.issues\_card | True or false |  |
| Foyer - Ticket Description | custom.description | Single line text |  |
| Foyer - Giftaidable | foyer.giftaidable | True or false |  |