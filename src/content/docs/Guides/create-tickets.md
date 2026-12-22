---
title: Create tickets
description: Creating Foyer tickets in Shopify
sidebar:
  order: 105
---
## Create your product in Shopify

Before configuring your event type and timeslots in Foyer, you’ll need to create your ticketed product in Shopify.

Once created, the product will become available in the Foyer app, where you can select it, configure the event type, and set your available timeslots.

::::steps

1. In Shopify select **Products** from the side menu then click **Add product**.

See Shopify’s guide on [**Adding and updating products**](https://help.shopify.com/en/manual/products/add-update-products).

2. Set your **Theme template** to **foyer-product**

![Screenshot of the Foyer product tag](../../../assets/foyer-product-tag.png)

3. Tag your new product with **foyer-ticket**

![Screenshot of the Foyer ticket tag](../../../assets/foyer-ticket-tag.png)

4. The **Foyer Order** tag must then be added to the order for it to be recognised as a Foyer ticket order and appear on the Timeslot page in the app.
5. The **Foyer Order** tag can be added to orders manually, or automatically using Shopify Flow.

::::

:::note
Type the **foyer-ticket** and **foyer-single-event** tags in manually on your first Foyer product. Shopify will remember them for next time.
:::

:::note
Orders must be tagged **foyer order** to appear on the timeslot page. Set this up in Shopify Flow: New order Tag → tag is equal to **foyer-ticket** → add **foyer order** tag.
:::

## Inventory and shipping

In the **Inventory block**, toggle to **Inventory not tracked**.

In the **Shipping block**, toggle to **Not a physical product**.

![Screenshot of setting up Inventory and Shipping block](../../../assets/inventory_shipping.png)

## Create your ticket types

Add your **ticket types** as product **variants** of your new product. For example, you might create variants for Adults, Under 18s, and Concession tickets.

See Shopify's guide on [**Variants**](https://help.shopify.com/en/manual/products/variants).

![Screenshot of the Variants block](../../../assets/variants.png)


## With/without donation view

You can present your ticket options in a toggle view, allowing customers to choose between prices with or without donations. This makes it easier for them to select their preferred pricing option.

:::note
This view will only work if the Gift Aid product metafields have been set up.
:::

![Screenshot of with and without donations tabs”](../../../assets/with_without_donation_tabs.png)

To set this up:

In your product **Variants** block after you have created your **ticket type variants** (Adults, Under 18’s, Concessions etc), create another "custom option" with the name "**Donation**" and add the variants "**with donation**" and "**without donation**".

![Screenshot of with and without donations variants”](../../../assets/with_without_donation_tab_2.png)

Add the prices for each variant.

**Note:** If a ticket type is not available with both donation settings (with donation and without donation), select the relevant variant and delete from the **More options** (•••) menu

![Screenshot of deleting donations variant”](../../../assets/with_without_donation_tab_3.png)

![Screenshot of deleting donations variant”](../../../assets/with_without_donation_tab_4.png)

You can add a message to encourage customers to book their ticket with a donation. To set this up, follow the instructions in the metafields section below.