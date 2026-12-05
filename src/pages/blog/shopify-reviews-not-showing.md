---
layout: ../../layouts/BlogPostLayout.astro
draft: false
title: "Shopify Reviews Not Showing: 7 Causes and Fixes"
description: "Shopify reviews not showing on your product pages? Run five quick tests, then fix the app embed, theme block or review status that is hiding them."
publishedOn: "2026-12-04"
updatedOn: "2026-12-04"
category: "Shopify conversion"
author: "Mehul"
coverImage: "/Blogs/shopify-reviews-not-showing/reviews-not-showing-hero.svg"
coverImageAlt: "Product page mockup with an empty reviews area beside three checks: app embed, theme block and review status"
faqs:
  - question: "Why do I see my reviews in the admin but customers do not see them on the store?"
    answer: "The reviews exist, but the widget is not being drawn on the live theme. The usual reasons are an app embed that is switched off, a block that was added to a draft theme and never saved or published, or a review that is still pending, hidden or archived. Open the product in a private window to see what a stranger sees."
  - question: "Do I need to edit theme code to show reviews?"
    answer: "Not on a theme that supports app blocks. Shopify says theme app extensions let merchants add elements such as product reviews without touching Liquid. You add the block in the theme editor and save. Older themes without block support may still need the app's own snippet, which its help centre explains."
---

Shopify reviews not showing almost always comes down to one of three things: the app embed is off in the live theme, the review block was never saved into the product template, or the review itself is not published. Check them in that order and you will usually find the cause quickly. The rest of this page gives you the tests that tell you which one it is.

<figure class="blog-feature-image"><img src="/Blogs/shopify-reviews-not-showing/reviews-not-showing-hero.svg" alt="Product page mockup with an empty reviews area beside three checks: app embed, theme block and review status" width="1600" height="900" fetchpriority="high" decoding="async"><figcaption>An empty reviews area usually traces back to one of three switches, and each takes a minute to check.</figcaption></figure>

Reviews are social proof that sits right where a shopper decides. A blank box there is worse than no box, because it looks broken. Fix it before you spend more on traffic.

## Run five tests before changing anything

Do not open the theme code yet. Five quick tests narrow the problem down so you change one thing, not ten.

1. **Open the product in a private window.** Logged out of Shopify, with no extensions. If reviews appear, the problem is only in your own browser.
2. **Try a product you know has published reviews.** If it works there but not on the page you care about, the issue is the product, not the theme.
3. **Try a product with zero reviews.** Some apps hide the widget on empty products by design.
4. **Check phone and desktop.** Some sections render differently by device.
5. **Check the collection page.** Star badges on product cards are a separate block from the widget on the product page.

Write down which tests pass. The pattern tells you the cause.

<figure class="blog-feature-image"><img src="/Blogs/shopify-reviews-not-showing/reviews-diagnosis-flow.svg" alt="Four-step order for diagnosing missing Shopify reviews, from private window test to Google markup" width="1600" height="900" loading="lazy" decoding="async"><figcaption>Work down the list. Google markup comes last because it only matters once shoppers can see the reviews.</figcaption></figure>

## Seven causes, in the order to check them

### 1. The app embed is switched off

Many review apps have two parts: a block that draws the widget and an app embed that loads its script. Shopify's help page says app embeds can be activated, deactivated and customized in the theme editor, and that they work with any theme version. The Judge.me help centre lists a missing embed as a cause of the widget not showing and says the Widgets admin shows an "App embeds missing from live theme" warning. Open the theme editor, go to app embeds, switch the review app on and save.

### 2. The block is not in the product template

Shopify's help center says app blocks can only be used with compatible themes, and that some sections may not support them. Shopify's developer documentation describes theme app extensions as the way merchants add product reviews and similar elements through the theme editor, without editing Liquid. If your theme is compatible, add the app block to the product template. If the section will not accept it, the app's own help page will have a manual snippet.

### 3. You changed themes

This one catches stores after a redesign. Shopify's help page says that if you later change your published theme, you need to re-activate those apps in the new theme, since they are not active by default. Reviews that worked yesterday vanish after you publish the new theme. Repeat steps 1 and 2 on the new theme.

### 4. The theme change was never saved

The theme editor does not publish edits for you. Shopify's own steps for adding an app block or embed end with "Click Save". Editing a duplicate theme and previewing it is also common: the preview looks right, the live store does not.

### 5. The individual review is not published

Apps hold reviews in states. The Judge.me article says the widget can appear empty or broken if the specific review is pending, hidden or archived. If you turned on moderation, new reviews wait for approval and nothing shows until you approve them.

### 6. The review collection setting hides the widget

Judge.me's troubleshooting says that if its review collection setting is set to "No one", the Write a review button is hidden on all products and the widget is hidden on products with no reviews. Settings like this exist in most apps. Open yours and read every visibility option.

### 7. The app itself is gone

Shopify's own Product Reviews app page now reads: "This app is not currently available on the Shopify App Store." If your reviews came from it, plan a move to a supported reviews app, and export your existing reviews first.

## Match the symptom to the likely cause

| What you see | Most likely cause | First fix |
|---|---|---|
| Visible in admin, blank for shoppers | Embed off, or theme never saved | Turn on the embed, save, test in a private window |
| Works on some products only | Review status, or the template differs by product | Check the review's status and the product's template |
| Stars on product page, none on collections | Badge block missing from product cards | Add the badge block to the collection section |
| Worked until a redesign | New theme, app not re-activated | Re-activate the app in the new theme |
| Write a review button also gone | Collection setting or discontinued app | Check collection settings, then app status |
| Looks right in preview, wrong live | Edits saved to an unpublished theme | Make the change on the live theme and save |

## Why Google stars may still be missing

Fixing the page does not guarantee star ratings in search results. Google's review snippet documentation asks that review content marked up is readily available to users from the marked-up page, and that if you use aggregate ratings, users can see them on the page. So if your widget was hidden, your markup was probably out of line with what shoppers could see too.

The same page adds that pages controlling reviews about themselves under LocalBusiness or other Organization markup are ineligible for the star review feature. Check what markup your app outputs, and test it with Google's own tools after the widget is back. Do not expect instant changes in results.

## What a blank reviews box can cost: an illustrative example

Say a product page gets 4,000 visits a month and converts at 2%, which is 80 orders. At a $40 / £32 / ₹3,300 order value, that is $3,200 a month. If missing reviews were holding conversion back by even 5% relative, restoring them is worth four orders, or $160 a month on one page. These numbers are illustrative, not a forecast. What matters is the shape: a one-hour fix on a high-traffic page pays for itself quickly, and a [store conversion audit](/guides/shopify-conversion-audit-checklist) tells you which pages to fix first.

If shoppers see reviews but still do not buy, the cause lies elsewhere. Our guide on [why shoppers add to cart but do not buy](/blog/shopify-add-to-cart-no-sales) covers the funnel after the product page.

## Same fix, any market

The troubleshooting steps do not depend on country. Shopify's theme editor, app embeds and Google's review snippet rules apply the same way for stores selling in the US, UK, EU, Canada, Australia, India, the Middle East and Southeast Asia. What does differ is the app: check that yours supports the languages and review request channels your shoppers use, such as email or WhatsApp, before you choose a replacement.

When variants, not reviews, are what disappear, the [variant troubleshooting guide](/blog/shopify-variant-not-showing) is the next place to look.

## Frequently asked questions

### Why do I see my reviews in the admin but customers do not see them on the store?

The reviews exist, but the widget is not being drawn on the live theme. The usual reasons are an app embed that is switched off, a block that was added to a draft theme and never saved or published, or a review that is still pending, hidden or archived. Open the product in a private window to see what a stranger sees.

### Do I need to edit theme code to show reviews?

Not on a theme that supports app blocks. Shopify says theme app extensions let merchants add elements such as product reviews without touching Liquid. You add the block in the theme editor and save. Older themes without block support may still need the app's own snippet, which its help centre explains.

<section class="blog-cta">
  <h2>Get your product page proof working before the next campaign</h2>
  <p>MlabsGrowth audits product pages for broken trust elements such as missing reviews, then fixes the order of what shoppers see so paid traffic lands on a page that sells.</p>
  <p><a href="/services/store-conversion">Book a Shopify conversion review of your product pages</a> or browse <a href="/services">all MlabsGrowth services</a>.</p>
</section>

## Sources

- [Shopify Dev Docs, *About theme app extensions*](https://shopify.dev/docs/apps/build/online-store/theme-app-extensions), retrieved 2026-12-04; no publication date shown.
- [Shopify Help Center, *Extending themes with apps*](https://help.shopify.com/en/manual/online-store/themes/theme-structure/extend/apps), retrieved 2026-12-04; no publication date shown.
- [Shopify App Store, *Product Reviews* (app listing)](https://apps.shopify.com/product-reviews), retrieved 2026-12-04; no publication date shown.
- [Judge.me Help Center, *Adding the Review Widget on your product page*](https://judge.me/help/en/articles/11424925-adding-the-review-widget-on-your-product-page), retrieved 2026-12-04; shows "Updated this week", no date.
- [Google Search Central, *Review snippet structured data*](https://developers.google.com/search/docs/appearance/structured-data/review-snippet), retrieved 2026-12-04; no publication date shown.
