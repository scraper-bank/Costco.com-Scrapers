# Costco Product Search Scraper - BeautifulSoup (Python)

This powerful Python scraper is designed to efficiently extract comprehensive product listing data from Costco search result pages using BeautifulSoup. It leverages the ScrapeOps Proxy API to bypass anti-bot protections, allowing you to collect product details, pricing, ratings, and availability at scale while handling Costco's complex web architecture.

## Table of Contents

- [What This Scraper Extracts](#what-this-scraper-extracts)
- [Quick Start](#quick-start)
- [Supported URLs](#supported-urls)
- [Configuration](#configuration)
- [Output Schema](#output-schema)
- [Anti-Bot Protection](#anti-bot-protection)
- [How It Works](#how-it-works)
- [Error Handling & Troubleshooting](#error-handling--troubleshooting)
- [Alternative Implementations](#alternative-implementations)

## What This Scraper Extracts

- **breadcrumbs (array)**: Navigation path including home and search categories.
- **pagination (object)**: Current page status, total pages, and next/previous page URLs.
- **products (array)**: Detailed product information including:
    - Product Name (string)
    - Product ID (string)
    - Price (number) and Currency (string)
    - Aggregate Ratings (rating value and review count)
    - Availability Status and Shipping messages
    - Product Images (URLs and alt text)
    - Badges and Promotions (e.g., "Instant Savings")
    - Seller Information
- **recommendations**: Suggested items based on the search.
- **relatedSearches (array)**: List of related search terms provided by Costco.
- **searchMetadata (object)**: Metadata regarding the search query and result count.
- **sponsoredProducts (array)**: List of promoted items appearing in search results.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install -r requirements.txt
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/beautifulsoup/product_search
```

2. Edit the URLs in `scraper/costco_scraper_product_search_v1.py`:

```python
# In costco_scraper_product_search_v1.py
url = "https://www.costco.com/s?keyword=laptop"
```

3. Run the scraper:

```bash
python costco_scraper_product_search_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Costco_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.costco.com/s?keyword=[QUERY]`
- `https://www.costco.com/s?keyword=[QUERY]&page=[PAGE_NUMBER]`
- General Costco search result pages.

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
proxy_url = f"https://proxy.scrapeops.io/v1/?api_key={API_KEY}"
```

**ScrapeOps Features:**
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management
- Note: CAPTCHA challenges may occur depending on site behavior and cannot be guaranteed to be resolved automatically

## Output Schema

The scraper outputs data in JSONL format (one JSON object per line). Each object contains:

| Field | Type | Description |
| :--- | :--- | :--- |
| `breadcrumbs` | array | Array of objects containing name and url |
| `pagination` | object | Object containing currentPage, hasNextPage, and navigation URLs |
| `products` | array | Array of objects representing individual items found |
| `recommendations` | null | Currently placeholder for suggested items |
| `relatedSearches` | array | Array of strings for similar search queries |
| `searchMetadata` | object | Object containing search-specific metrics |
| `sponsoredProducts` | array | Array of objects for paid product placements |

### Field Descriptions

- **breadcrumbs** (array): Contains a list of object items showing the user's path.
- **pagination** (object): Contains nested data like `currentPage` and `nextPageUrl`.
- **products** (array): Contains a list of object items including `productId`, `price`, and `name`.
- **recommendations** (null): Reserved for future implementation of recommended items.
- **relatedSearches** (array): Contains a list of strings for related search keywords.
- **searchMetadata** (object): Contains nested data regarding the search execution.
- **sponsoredProducts** (array): Contains a list of object items that are marked as sponsored.

### Field Details
- **products.aggregateRating**: Nested object containing `ratingValue` (float) and `reviewCount` (int).
- **products.promotions**: Array of objects describing active discounts like "Instant Savings".

## Anti-Bot Protection

This scraper can integrate with ScrapeOps to help handle Costco's anti-bot measures:

### Why ScrapeOps?

Costco may employ various anti-scraping measures including:
- Rate limiting and IP blocking
- Browser fingerprinting
- CAPTCHA challenges (may occur depending on site behavior)
- JavaScript rendering requirements
- Request pattern analysis

### ScrapeOps Integration

The scraper can use ScrapeOps proxy service which may provide:

1. **Proxy Rotation**: May help distribute requests across multiple IP addresses
2. **Request Optimization**: May optimize headers and request patterns to reduce detection
3. **Retry Logic**: Built-in retry mechanism with exponential backoff

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

### Getting Started with ScrapeOps

1. Sign up for a free account at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
2. Get your API key from the dashboard
3. Replace `YOUR-API-KEY` in the scraper code
4. The scraper can use ScrapeOps for requests (if configured)

**Free Tier**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## How It Works

This scraper uses **Python** and **BeautifulSoup** to parse the HTML structure of Costco search pages. It follows a structured workflow:
1. **Request Generation**: It constructs URLs based on search keywords and sends them through the **ScrapeOps Proxy Port** to mask the scraper's identity and handle IP rotation.
2. **HTML Parsing**: Using BeautifulSoup, it targets specific CSS selectors and HTML tags to extract product details, pricing, and metadata.
3. **Data Cleaning**: Includes helper functions like `strip_html` to clean text and `detect_currency` to normalize price data.
4. **Data Normalization**: It uses Python `dataclasses` (`ScrapedData`) to ensure the extracted data follows a consistent schema.
5. **Deduplication**: The `DataPipeline` class checks for duplicate products within a session using a hashing mechanism to ensure data quality.
6. **Storage**: Data is streamed into a `.jsonl` file, ensuring that even large search results are saved without consuming excessive memory.

## Error Handling & Troubleshooting

If the scraper fails to return data, consider the following:
- **Selector Breakdown**: Costco frequently updates their frontend. If fields return `null`, check if the HTML classes in the code still match the live site.
- **Rate Limiting**: If you receive 403 or 429 errors, increase the retry count or check your ScrapeOps dashboard for usage limits.
- **Empty Results**: Ensure the search keyword used actually returns results on the Costco website.

### Debugging

Enable detailed logging:

```python
# Enable debug logging
import logging
logging.basicConfig(level=logging.DEBUG)
```

This will show:
- Request URLs and responses
- Extraction steps
- Parsing errors
- Retry attempts

### Retry Logic

The scraper includes retry logic with configurable retry attempts and exponential backoff.

## Alternative Implementations

This repository provides multiple implementations for scraping Costco Product Search pages:

### Python Implementations

- [Playwright - Product Search](./python/playwright/product_search/README.md)
- [Selenium - Product Search](./python/selenium/product_search/README.md)

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
- [Playwright - Product Search](./node/playwright/product_search/README.md)
- [Puppeteer - Product Search](./node/puppeteer/product_search/README.md)

### Choosing the Right Implementation

**Use BeautifulSoup/Cheerio** when:
- You need fast, lightweight scraping
- JavaScript rendering is not required
- You want minimal dependencies
- You're scraping simple HTML pages

**Use Playwright** when:
- You need modern browser automation with excellent API
- You want built-in waiting and auto-waiting features
- You need cross-browser support (Chromium, Firefox, WebKit)
- You want reliable network interception

**Use Puppeteer** when:
- You only need Chromium/Chrome support
- You want a mature, stable API
- You need Chrome DevTools Protocol features
- You prefer a smaller dependency footprint

**Use Selenium** when:
- You need maximum browser compatibility
- You're working with legacy systems
- You need WebDriver standard compliance
- You want the most widely-used framework


## Performance Considerations

### Concurrency

The scraper supports concurrent requests. See the scraper code for configuration options.

**Recommendations:**
- Start with minimal concurrency for testing
- Gradually increase based on your ScrapeOps plan limits
- Monitor for rate limiting or blocking

### Output Format

Data is saved in JSONL format (one JSON object per line):
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools
- Each line is a complete, valid JSON object

### Memory Usage

The scraper processes data incrementally:
- Products are written to file immediately after extraction
- No need to load entire dataset into memory
- Suitable for scraping large pages

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Costco pages before scraping
5. **Update Selectors**: Costco may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Framework Documentation**: See framework-specific documentation
- **Example Output**: See `example-data/product_search.json` for sample data structure
- **Scraper Code**: See `scraper/costco_scraper_product_search_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.