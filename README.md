[Allrecipes Review Scraper](https://apify.com/easyapi/allrecipes-review-scraper?fpr=data)

Extract detailed recipe reviews from AllRecipes.com with ease! This powerful scraper collects comprehensive review data for any recipe URL on AllRecipes.com.

## 🎯 Use Cases

- Analyze recipe ratings and user feedback
- Track recipe popularity and trends
- Collect user sentiments and cooking experiences
- Research recipe modifications and improvements
- Monitor customer satisfaction for specific recipes

## ✨ Features

- **Detailed Review Data**: Captures complete review information including:

- Review text and star ratings
- User information
- Timestamps
- Helpful votes count
- Made it status
- **Flexible Configuration**: Set custom limits for number of reviews
- **Clean Output**: Structured JSON data ready for analysis
- **Efficient Processing**: Uses advanced browser automation
- **Rate Limiting**: Built-in delays to respect website limits

## 📊 Output Format

Each review is saved as a JSON object containing:

- Recipe URL
- Review ID and details
- User information
- Rating data
- Timestamps
- Engagement metrics

## 💡 Input Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| recipeUrls | Array | List of AllRecipes.com recipe URLs to scrape |
| maxItems | Integer | Maximum number of reviews to collect per recipe (optional) |

## 🚀 Getting Started

1. Enter one or more AllRecipes.com recipe URLs
2. Set the maximum number of reviews to collect (optional)
3. Run the actor and get structured review data

## 📝 Notes

- Respects website's robots.txt and implements polite scraping
- Processing time depends on the number of reviews and recipes
- Some reviews might be filtered by the website's moderation system

### Input Example

A full explanation of an input example in JSON.

```
{
    "recipeUrls": [
        "https://www.allrecipes.com/recipe/14522/pizza-on-the-grill-i/"
    ],
    "maxItems": 50
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "recipeUrl": "https://www.allrecipes.com/recipe/14522/pizza-on-the-grill-i/",
        "data": {
            "id": 26567436,
            "docId": 6737818,
            "userId": "ee95f40b7162885e7f2cdae96e601262debafba2",
            "created": "2020-07-03T23:06:12.450Z",
            "review": "I’ve been wanting to make grilled pizza for a few months now and I was not disappointed with the pizza, that is. The crust had a very nice flavor and I’m very finicky with crusts. I’m also a horrible cook, but even I made this!! The sauce I got from another recipe was a whole other story.",
            "starRating": 5,
            "madeIt": 0,
            "photos": [
                {
                    "url": "https://images.media-allrecipes.com/userphotos/8298018.jpg",
                    "mimeType": "jpg",
                    "width": 3024,
                    "height": 3024
                }
            ],
            "helpfulCount": 0,
            "displayName": "songnverse"
        },
        "scrapedAt": "2025-02-10T03:18:58.010Z"
    },
    ...
]
```

## Related Actors

- 🍳 [AllRecipes Search Scraper](https://apify.com/easyapi/allrecipes-search-scraper) - Scrape recipe search results with detailed recipe information and ratings.
- 🍳 [AllRecipes Detail Scraper](https://apify.com/easyapi/allrecipes-detail-scraper) - Extract comprehensive recipe details including ingredients, instructions and nutritional facts.
- 🍽️ [Grubhub Restaurant Reviews Scraper](https://apify.com/easyapi/grubhub-restaurant-reviews-scraper) - Extract customer reviews and ratings from Grubhub restaurant pages.
- 🍽️ [Zomato Restaurant Reviews Scraper](https://apify.com/easyapi/zomato-restaurant-reviews-scraper) - Scrape restaurant reviews with ratings and user information.
- 🛍️ [Flipkart Review Scraper](https://apify.com/easyapi/flipkart-review-scraper) - Extract detailed product reviews and ratings from Flipkart.
- 🛍️ [Meesho Reviews Scraper](https://apify.com/easyapi/meesho-reviews-scraper) - Collect product reviews with ratings and author information.
- 🛍️ [Noon.com Reviews Scraper](https://apify.com/easyapi/noon-com-reviews-scraper) - Extract customer feedback and ratings from product listings.
- 🏨 [Hotels.com Review Scraper](https://apify.com/easyapi/hotels-com-review-scraper) - Scrape detailed hotel reviews and management responses.
- 🏨 [Hostelworld Reviews Scraper](https://apify.com/easyapi/hostelworld-reviews-scraper) - Extract hostel reviews with comprehensive ratings.
- 🎬 [IMDB Reviews Scraper](https://apify.com/easyapi/imdb-reviews-scraper) - Extract user reviews and ratings from IMDB titles.
- 📚 [Goodreads Review Scraper](https://apify.com/easyapi/goodreads-review-scraper) - Collect book reviews with user information and ratings.
- 🛍️ [Etsy Reviews Scraper](https://apify.com/easyapi/etsy-reviews-scraper) - Extract product reviews with ratings and reviewer information.
- 🛍️ [Lidl Reviews Scraper](https://apify.com/easyapi/lidl-reviews-scraper) - Scrape product reviews from Lidl's online store.
- 🎮 [Steam Reviews Scraper](https://apify.com/easyapi/steam-reviews-scraper) - Extract game reviews with helpfulness ratings and play time data.
- 📱 [App Store Reviews Scraper](https://apify.com/easyapi/app-store-reviews-scraper) - Collect user reviews from iOS app store listings.
- 🛍️ [Houzz Product Reviews Scraper](https://apify.com/easyapi/houzz-product-reviews-scraper) - Extract detailed product reviews from Houzz marketplace.