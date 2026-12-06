---
date: '2026-12-05T00:00:00+09:00'
draft: false
title: 'An Introduction to Microservices — Why Split an Application into Services?'
categories: [backend]
tags: [microservices, software-architecture]
series: [msa]
series_weight: 1
---

{{< series >}}

We use websites to read about a company, post on a forum, get work done, and buy or sell things. For a site that handles payments or other transactions, even a short outage can interrupt a sale or cost the business revenue.

What if a small change to the forum took down the whole site? What if you had to redeploy the order functionality every time you added a payment method? When features change at different rates and their failures affect different parts of the site, it's worth looking at how those features are deployed and operated together.

That's one reason to split an application into services. Let's use orders and payments in an online store to see what that changes for the people who build and run it.

## What if you could deploy the payment service on its own?

A microservices architecture (MSA) divides an application into services with distinct business responsibilities, each designed to be deployed independently. In an online store, the order service accepts orders and tracks their status. The payment service processes payments and records the results. Once the order service learns that a payment was authorized, it confirms the order.

Suppose you want to add a payment method. If the payment API continues to behave as the order service expects, you can deploy just the payment service. Customers can still browse products and use their carts during the deployment if those features don't depend on the payment service. If the deployment causes a brief error in the payment service, customers trying to pay may still be affected.

Suppose a sale drives a surge in order status lookups while payment traffic stays about the same. You can add instances of just the order service. If orders and payments are deployed as a single application, scaling by adding instances means running more copies of the whole application. Separate services let you allocate more CPU and memory where demand has increased.

Independent deployment also depends on compatibility with existing clients. Say you add a required field to the payment API that the current order service doesn't send. If you deploy the payment service first, payment requests from the order service may fail. You can keep accepting the old request format for a while or coordinate the order of the two deployments.

## When a function call becomes a network request

Within one application, the order code can call a payment function directly. Once orders and payments run as separate services and the order service calls the payment API, the request and response travel over the network. The response can be delayed, or the connection can drop.

Suppose a customer clicks the order button and the payment service gets authorization for the card payment. Before the response arrives, the order service times out. All the order service knows is that it didn't receive a response in time. If it immediately marks the payment as failed, the order status no longer matches the authorization record. If it submits another payment request without checking the outcome, the customer could be charged twice.

If each service manages its own database, it can use a transaction to update that database. Keeping the payment outcome and order status in sync takes coordination across the two services. For example, after a timeout the order service can mark the order as 'Checking payment status,' then verify whether the payment went through and update the order accordingly. What the customer sees while waiting is part of that design, too.

## When is it worth splitting services?

Frequent changes to payment features or a spike in demand for one part of the application can justify splitting services. If your team usually changes and deploys orders and payments together, weigh the benefits of independent deployment and scaling against the work of tracing requests through several services' logs and resolving incidents.

Start by writing down a specific problem you already have. For example, if every payment change requires the order team to coordinate a release, ask whether deploying the payment service on its own would actually reduce that coordination.

So where should you draw the line between orders and payments? If the payment service keeps the authorization record, which service should the order page get its payment status from? In the next post, we'll use that question to work out what each service should own.
