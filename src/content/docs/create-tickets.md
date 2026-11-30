---
title: Create tickets
description: Creating Foyer tickets in Shopify
sidebar:
  order: 10
---
## Part 1: Create your ticket product in Shopify

<br>

Before configuring your event type and timeslots in Foyer, you’ll need to create your ticketed product in Shopify.\

Once created, the product will become available in the Foyer app, where you can select it, configure the event type, and set your available timeslots.

<br>

:::steps

1. In Shopify select **Products** from the side menu then click **Add product**.

<br>

See Shopify’s guide on [**Adding and updating products**](https://help.shopify.com/en/manual/products/add-update-products).

<br>

2. Set your **Theme template** to **foyer-product**

<br>

![Screenshot of the Foyer product tag](../../assets/foyer-product-tag.png)

<br>

3. Tag your new product with **foyer-ticket**

<br>

![Screenshot of the Foyer ticket tag](../../assets/foyer-ticket-tag.png)

<br>

4. The **Foyer Order** tag must then be added to the order for it to be recognised as a Foyer ticket order and appear on the Timeslot page in the app.
5. The **Foyer Order** tag can be added to orders manually, or automatically using Shopify Flow.

<br>

:::note
Type the **foyer-ticket** and **foyer-single-event** tags in manually on your first Foyer product. Shopify will remember them for next time.
:::

<br>

:::note
Orders must be tagged **Foyer Order** to appear on the timeslot page. Set this up in Shopify Flow: New order &gt Tag is equal to **foyer-ticket** > Add order tag **Foyer Order**.
:::
<br>

6. Add your **ticket types** as product **variants** of your new product. For example, you might create variants for Adults, Under 18s, and Concession tickets.
:::
<br>
:::

See Shopify’s guide on [**Variants**](https://help.shopify.com/en/manual/products/variants).

<br>

![Screenshot of the Variants block](../../assets/variants.png)