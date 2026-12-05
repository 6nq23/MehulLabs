---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify Returning Customer Rate: A Worked Example"
description: "See how Shopify calculates returning customer rate, why it can rise when growth stalls, and how to check it against repeat purchase rate with a worked example."
publishedOn: "2026-12-05"
updatedOn: "2026-12-05"
category: "Ecommerce profit & finance"
author: "Mehul"
coverImage: "/Blogs/shopify-returning-customer-rate/returning-customer-rate-hero.svg"
coverImageAlt: "Shopify returning customer rate formula with an illustrative month of 200 returning and 800 first-time customers"
faqs:
  - question: "Is returning customer rate the same as customer retention rate in Shopify?"
    answer: "No. Returning customer rate describes the mix of buyers in one period. The customer retention rate you can select in the Customer cohort analysis report follows a group of customers from their first order and shows how many come back in later weeks, months or quarters. Use the first to read the period and the second to judge loyalty."
  - question: "Should POS, wholesale or marketplace orders be included?"
    answer: "Only if they describe the same customer relationship you are trying to measure. A wholesale buyer reordering every month will inflate the rate for a D2C store, and marketplace orders often arrive without a usable customer identity. Filter the report by sales channel and track the D2C online store figure on its own, then look at the blended number separately."
---

Shopify's returning customer rate is the share of customers in a period who already had at least one earlier order: returning customers divided by returning plus first-time customers. It is a mix figure, not a loyalty score. It can rise because more people came back, or simply because fewer new people bought.

<figure class="blog-feature-image"><img src="/Blogs/shopify-returning-customer-rate/returning-customer-rate-hero.svg" alt="Shopify returning customer rate formula with an illustrative month of 200 returning and 800 first-time customers" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>The formula is simple. The trouble starts when you read it without the counts underneath.</figcaption></figure>

That difference matters when you decide how much to spend on acquisition. A founder who sees the number climb from one month to the next may cut ad spend or shift budget to email. Sometimes that is right. Sometimes the number climbed only because the ads were already off.

## How Shopify counts first-time and returning customers

Shopify's [Customers reports documentation](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/customers-reports) defines the two groups. A first-time customer placed their first order with your store. A returning customer placed an order when their order history already included at least one order.

The formula itself is not spelled out on that page. A Shopify staff reply in the [Shopify Community thread on the returning customer rate](https://community.shopify.com/t/how-is-the-returning-customer-rate-calculated-in-analytics/217973) gives it as returning customers divided by the sum of returning and first-time customers. The worked example in that reply uses 90 returning customers out of 1,070 classified customers, which gives 8.41%.

Two details change how you should read the figure.

**Unclassified customers drop out.** Triple Whale's documentation (a vendor source) says Shopify sorts customers into first-time, returning and N/A, and calculates the rate only from the first two. In Triple Whale's own example, 60 returning orders out of 160 classified orders give about 37.5% in Shopify, while dividing by all 200 orders gives 30%. [Triple Whale's comparison of new versus returning counts](https://triplewhale.readme.io/docs/why-is-my-new-vs-returning-customer-count-different-in-triple-whale-vs-shopify) walks through the same numbers.

**History reaches outside the date range.** Shopify notes that customer reports use a customer's entire order history, not only orders inside the timeframe you picked. Its example: a customer who first bought in November and came back in December can still show as a repeat customer when you open November alone.

## A worked example with two months

The figures below are an illustrative example for a single D2C store. They are not benchmarks.

**Month 1.** The store runs its normal ad budget. Shopify classifies 800 first-time customers and 200 returning customers. Another 50 orders come from customers it cannot classify.

- Returning customer rate: 200 / (200 + 800) = 20.0%
- If you put the 50 unclassified customers in the denominator: 200 / 1,050 = 19.0%

**Month 2.** Ad spend is cut by half. First-time customers fall to 400. Returning customers stay at 200, exactly as before.

- Returning customer rate: 200 / (200 + 400) = 33.3%

The rate went from 20.0% to 33.3%. Not one extra customer came back. Retention did not improve at all; acquisition shrank, and the share of returning buyers rose because the denominator got smaller.

<figure class="blog-feature-image"><img src="/Blogs/shopify-returning-customer-rate/returning-rate-denominator-trap.svg" alt="Bar chart comparing two illustrative months where returning customers stay at 200 while the rate rises from 20 to 33 percent" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Same 200 returning customers in both months. Only the first-time count changed.</figcaption></figure>

This is the mistake to avoid. A higher returning customer rate after a cut in ad spend tells you very little on its own. Read it next to the count of returning customers, and ideally next to the revenue those customers produced.

## Returning customer rate vs repeat purchase rate

These two get mixed up constantly, and they answer different questions.

| Metric | Question it answers | How to calculate it | Main weakness |
|---|---|---|---|
| Returning customer rate | What share of this period's buyers had bought before? | Returning / (returning + first-time), for one period | Moves when acquisition moves |
| Repeat purchase rate | Of the customers who first bought in a period, how many ordered again? | Customers in a first-order group with 2+ orders / customers in that group | Needs time to mature |
| Count of returning customers | How many existing customers bought this period? | Returning customers, as a number | Grows with the size of your customer base |

The repeat purchase rate formula follows a group, usually called a cohort. Take the 800 first-time customers from Month 1 in the example. If 96 of them place a second order within 90 days, the 90-day repeat purchase rate for that group is 96 / 800 = 12% (illustrative). That number does not care whether you spent more or less on ads in Month 2.

Shopify's Customer cohort analysis report, described on the same [Shopify help page for customer reports](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/customers-reports), groups customers by the date of their first order and shows their later orders by week, month or quarter. It is the closest built-in view to a true repeat purchase rate.

## A decision rule before you act on the number

Use this order whenever the returning share changes by more than a few points:

1. **Check the first-time count.** If it fell, the rate rose for that reason first. Do not credit email, loyalty or product quality yet.
2. **Check the returning count.** If it is flat, nothing changed on the retention side. If it grew, something did.
3. **Check the cohort.** Open the cohort report and compare the repeat rate of recent first-order months against older ones at the same age, for example 60 days against 60 days.
4. **Check the N/A share.** If many orders cannot be classified, the rate covers only part of your buyers. Fix identity first.
5. **Only then change budget.** Use the [unit economics calculator](/tools/unit-economics) to see whether the repeat contribution covers the cost of acquiring the first order.

Step five is where the money is. A returning order usually carries no acquisition cost, so the [unit economics guide](/blog/unit-economics-guide) treats first orders and repeat orders as separate economics. If the cohort shows that repeat purchases do recover a thin first-order margin, you can defend a higher acquisition cost. If it does not, a rising returning share is a warning sign, not a win.

## Why the same buyer can count twice

A returning customer has to be recognised as the same person. Several things break that match in any market:

- Guest checkout with a different email address on each order.
- Phone numbers entered with and without a country code, common where cash on delivery and phone-first checkout are popular.
- Orders imported from marketplaces or other channels without customer details.
- A customer who uses a work email once and a personal email later.

Each split record turns one returning customer into two first-time customers. That pushes the rate down and makes retention look worse than it is. Merging duplicate customer records and asking for one consistent identifier at checkout makes the number more trustworthy than any dashboard change.

Rules on customer data differ by country. Treat merging as an internal record-keeping task, and follow the privacy and marketing consent rules that apply where your customers live.

## Frequently asked questions

### Is returning customer rate the same as customer retention rate in Shopify?

No. Returning customer rate describes the mix of buyers in one period. The customer retention rate you can select in the Customer cohort analysis report follows a group of customers from their first order and shows how many come back in later weeks, months or quarters. Use the first to read the period and the second to judge loyalty.

### Should POS, wholesale or marketplace orders be included?

Only if they describe the same customer relationship you are trying to measure. A wholesale buyer reordering every month will inflate the rate for a D2C store, and marketplace orders often arrive without a usable customer identity. Filter the report by sales channel and track the D2C online store figure on its own, then look at the blended number separately.

<section class="blog-cta">
  <h2>Turn returning customers into a number you can budget on</h2>
  <p>MlabsGrowth sets up a cohort view of first and repeat orders for D2C brands, cleans the customer identity problems that distort it, and links the result to how much you can afford to spend on new customers.</p>
  <p><a href="/services/b2c">See how MlabsGrowth works with D2C brands on retention and profit</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- [Shopify Help Center, *Customers reports*](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/customers-reports), retrieved 2026-12-05; no publication date shown.
- [Shopify Community, *How is the Returning Customer Rate calculated in analytics?*](https://community.shopify.com/t/how-is-the-returning-customer-rate-calculated-in-analytics/217973), Shopify staff reply dated 2023-05-22, retrieved 2026-12-05.
- [Triple Whale Docs, *Why Is My New vs. Returning Customer Count Different in Triple Whale vs. Shopify?*](https://triplewhale.readme.io/docs/why-is-my-new-vs-returning-customer-count-different-in-triple-whale-vs-shopify) (vendor documentation), updated 2025-02-12, retrieved 2026-12-05.
