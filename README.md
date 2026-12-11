# Xbox Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

This repository shows how to collect public Xbox data with Oxylabs’ [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877): the request below points the API’s Universal source at a Xbox URL, and the API handles proxy selection, rendering and retries before returning the page. There is no dedicated Xbox endpoint — Universal is the supported route, and the code examples below are ready to run.

- [What is the Xbox Scraper?](#what-is-the-xbox-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Xbox Scraper?

The Xbox store is a digital storefront, so there is no stock to track — the interesting variables
are price, regional availability and subscription status. The same game is priced per region in
local currency, and regional price differences on digital goods are often much larger than on
physical ones.

Subscription membership is the other moving part. A title can be included with Game Pass, leave
the catalogue on a set date, or be discounted specifically for members, so "what does this cost"
depends on who is asking. Sales are frequent and time-boxed. There is no dedicated Xbox endpoint;
Web API's Universal source is the supported route, which is what the example below uses.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877) instead.

## How it works

You can get Xbox results by providing your own URLs to our service. We can return the HTML for any page you like.

### Python code example

The example below illustrates how you can get HTML of Xbox page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.xbox.com/en-us/games'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/xbox-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!doctype html>\n    <html lang=\"en\" dir=\"ltr\" data-platform=\"\">\n      <head>\n          <meta http-eq ... </html>",
      "created_at": "2025-02-20 12:15:29",
      "updated_at": "2025-02-20 12:15:31",
      "page": 1,
      "url": "https://www.xbox.com/en-us/games",
      "job_id": "7165680360011904001",
      "status_code": 200
    }
  ]
}
```
With our Xbox Scraper, you can seamlessly pull public data from any Xbox web page. Gather the necessary product details, including game statistics, user ratings, or game descriptions, to evaluate the gaming industry and remain ahead of your competitors. If you encounter any issues, reach out to our support team through live chat or send an email to us at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Regional price comparison | A title's price across regional storefronts and currencies |
| Sale tracking | Discount periods and depth against the standard price |
| Catalogue monitoring | Which titles enter and leave a subscription catalogue |
| Release research | Listings, editions and pricing tiers from announcement through launch |
| Edition and bundle analysis | How standard, deluxe and bundled editions are priced against each other |
| Add-on and DLC pricing | Downloadable content listed against the base game |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How do I collect prices for different regions?

Request the regional storefront you want and geo-target to match it. Digital pricing varies widely by region, so the storefront is part of the record, not a detail.

### Can I see what is included with a subscription?

Inclusion is shown on the public store page where it applies. Treat it as a state that changes — titles rotate in and out, often with a stated leave date.

### Does it render JavaScript?

Yes. Store pages load client-side, so request a rendered page. The example below handles this through the Universal source.

### Is there a dedicated Xbox endpoint?

No. Use Web API's Universal source, as the example does, and parse what you need or supply your own parsing instructions.

### Is scraping the Xbox store legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Check the site's terms and take your own legal advice.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877) — the product this example calls, and its Universal source
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877) — retailers with a dedicated endpoint
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=xbox-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
