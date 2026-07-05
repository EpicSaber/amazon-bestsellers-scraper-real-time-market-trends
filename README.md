[Amazon Bestsellers Scraper Real Time Market Trends](https://apify.com/oza-dev/amazon-bestsellers-scraper-real-time-market-trends?fpr=data)

# Amazon Bestsellers Scraper: Real-Time Market Trends & Top Products

Unlock the power of Amazon's market data with the **Amazon Bestsellers Scraper**. This high-performance Apify Actor allows you to extract top-selling products from any Amazon category across global marketplaces. Whether you are a seller, researcher, or brand manager, this tool provides the actionable insights you need to dominate your niche.

## 🚀 Why Choose This Amazon Bestsellers Scraper?

Unlike generic scrapers, this tool is optimized for **speed, reliability, and depth**. By leveraging a dedicated real-time API, it bypasses common scraping hurdles like CAPTCHAs and IP bans, delivering clean data every time.

### Key Features:

- **Comprehensive Data**: Extract rank, ASIN, product title, price, star rating, number of reviews, and high-resolution product images.
- **Global Reach**: Support for all major Amazon marketplaces including US, UK, DE, FR, ES, IT, CA, and JP.
- **Category Deep-Dive**: Simply provide a category URL, and the scraper handles the rest.
- **SEO & Trend Analysis**: Perfect for identifying trending products and monitoring competitor rankings.
- **Export Ready**: Get your data in JSON, CSV, Excel, or XML via the Apify platform.

## 📊 Actionable Business Insights

- **Identify Winning Products**: Spot trending items before they go mainstream.
- **Competitor Benchmarking**: Track how top sellers price their products and manage their ratings.
- **Niche Discovery**: Explore subcategories to find low-competition, high-demand opportunities.
- **Inventory Optimization**: Align your stock with current market demand based on bestseller rankings.

## 📥 How to Configure (Input)

The scraper is designed for ease of use. You can use the intuitive Apify UI or provide a JSON configuration:

```
{
  "categoryUrls": [
    { "url": "https://www.amazon.com/Best-Sellers-Electronics/zgbs/electronics/" }
  ],
  "maxItemsPerStartUrl": 100,
  "country": "US",
  "detailedInformation": false
}
```

### Input Parameters Table:

| Parameter | Type | Description |
| --- | --- | --- |
| `categoryUrls` | Array | List of Amazon Bestsellers category URLs to scrape. |
| `maxItemsPerStartUrl` | Integer | Maximum number of products to extract per category (up to 100). |
| `country` | Enum | Target Amazon marketplace (e.g., US, FR, GB). |
| `detailedInformation` | Boolean | Enable to fetch additional product metadata. |

## 📤 Sample Output Data

Each product in the dataset is returned with detailed attributes:

```
{
  "rank": 1,
  "asin": "B08L5V63S8",
  "product_title": "All-new Echo Dot (4th Gen) | Smart speaker with Alexa",
  "product_price": "$49.99",
  "product_star_rating": "4.7",
  "product_num_ratings": 158200,
  "product_url": "https://www.amazon.com/dp/B08L5V63S8",
  "product_photo": "https://m.media-amazon.com/images/I/714S3sS1LSL._AC_SL1500_.jpg",
  "category_id": "electronics"
}
```

---

*Optimized for E-commerce Entrepreneurs, Market Researchers, and Data-Driven Brands.*