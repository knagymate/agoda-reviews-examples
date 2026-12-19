# Agoda Reviews: Python & JavaScript examples

Download guest reviews of any Agoda hotel as JSON, CSV or Excel, with ratings, stay dates, room type, traveler type and reviewer country.

These examples use the [Agoda Reviews Scraper](https://apify.com/knagymate/fast-agoda-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Agoda.

## What you get

- Overall rating (out of 10), rating label, title and review text
- Original text of reviews that Agoda shows in translation, plus the language the guest wrote in
- Review date, check-in and check-out date, room type, length of stay and traveler type
- Reviewer country (Agoda reviews)
- The hotel's reply and its date, when there is one
- Hotel level scores by category next to every review (`aggregateRatings`)
- Agoda and Booking.com reviews as listed on Agoda, labelled with their provider

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Reviewer, host and review identifiers, links and reply texts are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Reputation management:** follow new guest reviews of your own hotels and react to complaints quickly
- **Revenue management:** read scores next to your prices and see where guests feel they got poor value
- **Academic NLP and sentiment research:** collect review text with ratings and dates as labels
- **Competitor monitoring:** compare what guests praise and criticise at nearby hotels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "hotelUrl": "https://www.agoda.com/baiyoke-sky-hotel/hotel/bangkok-th.html",
    "enabledProviders": [
        "Agoda"
    ],
    "maxReviewsPerHotel": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/fast-agoda-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("reviewDate"), item.get("rating"), item.get("reviewTitle"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  hotelUrl: "https://www.agoda.com/baiyoke-sky-hotel/hotel/bangkok-th.html",
  enabledProviders: [
    "Agoda"
  ],
  maxReviewsPerHotel: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/fast-agoda-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.reviewDate, item.rating, item.reviewTitle);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $6.02 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.32 | $0.15 |
| 1,000 reviews | $6.02 | $3.00 |
| 10,000 reviews | $60.02 | $30.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/fast-agoda-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Newest reviews since a date. Move `cutoffDate` forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/fast-agoda-reviews-scraper) |
| Find complaints | Only the lowest rating band, in English, to see what goes wrong most often. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/fast-agoda-reviews-scraper) |
| Benchmark a competitor | Recent reviews together with the hotel's category scores. | [benchmark-competitor.json](examples/benchmark-competitor.json) | [Run it](https://apify.com/knagymate/fast-agoda-reviews-scraper) |
| Build an NLP sample in one language | Reviews written on the German Agoda site. Check `reviewLanguage` for the language of the text itself. | [german-nlp-sample.json](examples/german-nlp-sample.json) | [Run it](https://apify.com/knagymate/fast-agoda-reviews-scraper) |
| Compare Agoda and Booking.com guests | Both review providers of the same hotel. Group by `reviewProviderText`. | [compare-providers.json](examples/compare-providers.json) | [Run it](https://apify.com/knagymate/fast-agoda-reviews-scraper) |

## FAQ

**What are the limits?** One hotel per run. Agoda serves up to 10,000 reviews per provider for one query. For larger hotels, split the work with the `language` or `rating` input. The Actor returns 100 reviews by default; `maxReviewsPerHotel` changes that.

**Which languages are covered?** All of them by default. `language` narrows the run to one of 45 languages and regional variants.

**Why are some fields empty for Booking.com reviews?** Booking.com reviews have separate positive and negative texts instead of one comment, and no reviewer country, stay dates or room type.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Agoda and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Part of the Hotel Review Suite

The same author maintains review Actors for other hotel sites. Each one keeps the field names of its own site, so map the fields you need before you merge the results.

- [Trip.com & Ctrip Reviews Scraper](https://apify.com/knagymate/trip-com-reviews-scraper): hotel reviews from Trip.com and Ctrip (携程), with original and translated text and sub-ratings.
- [Traveloka Reviews Scraper](https://apify.com/knagymate/traveloka-reviews-scraper): hotel and activity reviews from Traveloka, with original and translated text and business replies.
- [Despegar Reviews Scraper](https://apify.com/knagymate/despegar-reviews-scraper): hotel reviews from Despegar and Decolar in Latin America, with separate positive and negative comments.
- [Hostelworld Reviews Scraper](https://apify.com/knagymate/hostelworld-reviews-scraper): hostel reviews from Hostelworld, with reviewer country, age range, trip type and category ratings.
- [HRS Reviews Scraper](https://apify.com/knagymate/hrs-reviews-scraper): hotel reviews from HRS, with separate positive and negative comments and category ratings.
- [TripAdvisor Reviews Scraper](https://apify.com/knagymate/tripadvisor-reviews-scraper): hotel, restaurant and attraction reviews from TripAdvisor, with exact timestamps and owner replies.
- [Zoover Reviews Scraper](https://apify.com/knagymate/zoover-reviews-scraper): hotel reviews and scores from Zoover.nl, with travel dates and hotel replies.
- [Agoda Hotel Scraper](https://apify.com/knagymate/fast-agoda-scraper): hotel prices, discounts and availability on Agoda for any city and travel dates.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
