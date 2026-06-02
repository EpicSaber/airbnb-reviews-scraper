[Airbnb Reviews Scraper](https://apify.com/crawlio/airbnb-reviews-scraper?fpr=data)

## What does Airbnb Reviews Scraper do?

Airbnb Reviews Scraper extracts review data from public [Airbnb](https://www.airbnb.com) listing URLs.

Airbnb Reviews Scraper can scrape:

- Review text
- Review author first name
- Review date
- Star rating
- Reviewer location and tenure when available
- Host responses when available
- Total review count
- Rating breakdowns such as cleanliness, accuracy, check-in, communication, location, and value

## Why scrape Airbnb reviews?

Airbnb reviews are useful for hospitality research, guest experience analysis, competitor monitoring, and listing quality checks.

Here are some ways you can use the data:

- Track guest sentiment across one or more listings
- Monitor recurring complaints or praised amenities
- Compare review volume and ratings between competing properties
- Build hospitality datasets for analytics or machine learning
- Audit listing quality and guest experience over time

If you would like more inspiration on how scraping Airbnb could help your business or organization, check out our [industry pages](https://apify.com/industries).

## How to scrape Airbnb reviews

It's easy to scrape Airbnb reviews with Airbnb Reviews Scraper. Just follow these steps:

1. Click on **Try for free**.
2. Select operation:

- **Reviews** -> fetch paginated review records
- **Reviews summary** -> fetch review count and rating breakdown
3. Enter one Airbnb room URL or a list of URLs.
4. Click on **Run**.
5. When the Actor has finished, preview or download your data from the **Dataset** tab.

## How much will it cost to scrape Airbnb reviews?

Apify gives you $5 free usage credits every month on the [Apify Free plan](https://apify.com/pricing). The `reviews` operation returns one row per scraped review, so usage scales with the number of reviews you request and the number of reviews Airbnb returns.

For regular review monitoring or larger batches, use an Apify paid plan. See [Apify pricing](https://apify.com/pricing) for current options.

## Results

The `reviews` operation returns one dataset row per scraped review.

Here is a sample review item returned by the Actor:

```
{
  "url": "https://www.airbnb.com/rooms/992970965790772607",
  "review_offset": 0,
  "author": "Amal",
  "date": "2026-05-04",
  "text": "Had a very nice stay here; Lily was helpful and friendly. The room was clean and was tidied daily. I would recommend Lily as a host.",
  "star_rating": "5",
  "reviewer_location": "N/A",
  "reviewer_tenure": "10 years on Airbnb",
  "stay_type": "N/A",
  "avatar_url": "https://a0.muscache.com/im/pictures/user/3e441f05-ab47-49e8-a3b2-773b388dfb08.jpg"
}
```

## Supported operations

The Actor supports two operations:

- `reviews` -> fetch review records from one or more Airbnb listing URLs
- `reviews_summary` -> fetch total review count and rating breakdown

---

### Reviews

Use this operation when you need individual review records.

The dataset contains one row per review. For example, `limit: 500` can return up to 500 rows for each listing URL. Leave `limit` empty to scrape all available reviews.

**Limit:** Optional. Actual returned reviews may be lower if the listing has fewer reviews or Airbnb stops pagination earlier.

**Example input:**

```
{
  "operation": "reviews",
  "reviews": {
    "url": "https://www.airbnb.com/rooms/992970965790772607",
    "offset": 0,
    "limit": 20
  }
}
```

**Batch input:**

```
{
  "operation": "reviews",
  "reviews": {
    "urls": [
      "https://www.airbnb.com/rooms/11710116",
      "https://www.airbnb.com/rooms/22463977"
    ],
    "offset": 0,
    "limit": 10
  }
}
```

---

### Reviews summary

Use this operation when you only need review counts and rating breakdowns.

**Example input:**

```
{
  "operation": "reviews_summary",
  "reviews_summary": {
    "url": "https://www.airbnb.com/rooms/992970965790772607"
  }
}
```

**Example summary row:**

```
{
  "url": "https://www.airbnb.com/rooms/992970965790772607",
  "rating_breakdown": {
    "overall": "4.94",
    "cleanliness": "5.0",
    "accuracy": "4.9",
    "check_in": "4.9",
    "communication": "4.9",
    "location": "4.8",
    "value": "4.9",
    "star_distribution": {}
  },
  "reviews_count": 515
}
```

## Proxy support

Airbnb may show temporary verification pages or rate-limit traffic. If that happens, enable Apify Proxy in the **Proxy configuration** section. The Actor supports Apify proxy configuration and rotates to a fresh proxy session when it detects a temporary upstream block.

## Tips for scraping Airbnb reviews

- Use `limit` to control cost and runtime.
- Leave `limit` empty only when you want all available reviews for each listing.
- Use `offset` to continue from a later review page.
- Use `reviews_summary` first if you only need counts and ratings.
- Use batch URLs when comparing multiple listings.
- Schedule regular runs to monitor changes over time.

## Is it legal to scrape Airbnb?

Note that personal data is protected by GDPR in the European Union and by other regulations around the world. You should not scrape personal data unless you have a legitimate reason to do so. If you're unsure whether your reason is legitimate, consult your lawyers.

We also recommend that you read our blog post: [is web scraping legal?](https://blog.apify.com/is-web-scraping-legal/)