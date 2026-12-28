# Website SEO updates to apply by hand

Based on a copy of socializemedia.co.in taken on 28 December 2026. Work from top to bottom.

## 1. Remove the block on the site

Automated services cannot reach the site, although it opens for visitors. In Google Search Console, test the homepage with **Test live URL**. If Google fails too, fix this before anything else.

Message for the hosting company:

> Visitors can open socializemedia.co.in, but automated services such as WPWriter get connection resets or timeouts. Please check whether your firewall is blocking them, allow WPWriter, and confirm that Googlebot is not blocked.

## 2. Add the two area pages

Do these steps once for each file in the `drafts` folder.

1. In WordPress, open **Pages > Add New**.
2. Enter the title from the `<h1>` line. Leave that line out of the page body if the theme already shows the title.
3. Add a **Custom HTML** block and paste everything below the `<h1>` line.
4. Set the web address (slug) shown at the top of the file.
5. Add the SEO title and meta description from the top of the file, in the same place as your other pages.
6. Preview it on a phone, then publish. Publish the Shahdara page first, because the East Delhi page links to it.

## 3. Link to the new pages

Pages with no links to them are harder for Google to find. In Elementor, make these changes:

| Page | Change |
|---|---|
| Home | In "From our office in Shahdara, we work with businesses in Delhi, Noida", link **Shahdara** to `/digital-marketing-agency-in-shahdara/` |
| SEO & Google Business Profile | Add: "Based nearby? See our work as a [digital marketing agency in East Delhi](/digital-marketing-agency-in-east-delhi/)." |
| Contact | Under the address, add a link to the Shahdara page |
| Services | Add a link to `/best-digital-marketing-agency-in-delhi/` with the text "How to choose a digital marketing agency in Delhi" |

## 4. Make the experience claim match

The site says both "7+ years" and "more than five years". Decide which is true. If it is 7+, change these:

| Page | Text to change | Change to |
|---|---|---|
| Home and all 9 service pages | More than five years helping businesses grow online. | More than seven years helping businesses grow online. |
| Home, founder section | With more than five years of experience | With more than seven years of experience |
| About Us, our story | Over more than five years and 200+ customers | Over more than seven years and 200+ customers |
| About Us, founder | With more than five years of experience | With more than seven years of experience |
| About Us, why choose us | With over five years of experience | With over seven years of experience |

If five is true, change every "7+ years" to "5+ years" instead, on these same pages plus Industries and Services.

## 5. Add missing Google descriptions

| Page | Meta description |
|---|---|
| Article: best-digital-marketing-agency-in-delhi | Comparing digital marketing agencies in Delhi? Use these 8 checks on results, account ownership, fees, reports and reviews before you sign or pay. |
| Category: Meta Ads | Simple guides to Facebook and Instagram ads for local businesses: campaign types, targeting, budgets and better leads. |
| Category: Personal Branding | Practical personal branding advice for founders, doctors, coaches and experts who want to build trust online. |
| Category: Social Media | Learn how to turn social media followers into enquiries with clear positioning, useful content and a simple next step. |
| Category: Marketing Guides | Step-by-step marketing guides for business owners in Delhi, from choosing an agency to getting better enquiries. |

Suggested SEO title for the article: **Best Digital Marketing Agency in Delhi: 8 Checks**

## 6. Speed

Pages took about 1 second to start loading, and up to 3.7 seconds on the homepage, with no sign of page caching. The server runs LiteSpeed. Install **LiteSpeed Cache**, turn on page caching, then check the forms, menu and WhatsApp buttons still work.

## 7. After publishing

In Search Console, use **Request indexing** for the article and both area pages.
