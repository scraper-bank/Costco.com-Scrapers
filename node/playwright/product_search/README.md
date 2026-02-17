# Costco Product Search Scraper - Playwright (Node.js)

This powerful Node.js scraper allows you to extract comprehensive product listing data from Costco search result pages using the Playwright framework. It is designed to handle dynamic content, bypass basic bot detection with the Stealth plugin, and structure search results into clean, actionable JSON data for market analysis or price monitoring.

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

- **Breadcrumbs (array)**: Navigation path leading to the search results.
- **Pagination (object)**: Details on current page, total pages, and links to next/previous pages.
- **Product Details (array)**:
    - **Name (string)**: Full title of the product.
    - **Product ID (string)**: Unique identifier for the item.
    - **Price (number)**: Current listing price in numeric format.
    - **Currency (string)**: Detected currency (e.g., USD).
    - **Ratings (object)**: Aggregate rating value, review count, and scale.
    - **Images (array)**: High-resolution image URLs and descriptive alt text.
    - **Badges (array)**: Labels like "Instant Savings" or "Online Only".
    - **Promotions (array)**: Specific discount descriptions and end dates.
- **Search Metadata (object)**: Information regarding the search query and result counts.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install playwright cheerio
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/playwright/product_search
```

2. Edit the URLs in `scraper/costco_scraper_product_search_v1.js`:

```javascript
// In costco_scraper_product_search_v1.js
const url = "https://www.costco.com/s?keyword=laptop";
```

3. Run the scraper:

```bash
node costco_scraper_product_search_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Costco_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.costco.com`
- `https://www.costco.com/s?keyword=laptop`
- `https://www.costco.com/CatalogSearch?keyword=[QUERY]`
- `http://residential-proxy.scrapeops.io:8181` (Proxy entry point)

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```javascript
// ScrapeOps proxy configuration
const proxyUrl = `https://proxy.scrapeops.io/v1/?api_key=${API_KEY}`;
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
| `breadcrumbs` | array | Array of objects representing the site navigation path |
| `pagination` | object | Object containing current page, total pages, and navigation URLs |
| `products` | array | Array of objects containing detailed product information |
| `searchMetadata` | object | Object containing metadata about the search result set |

### Field Descriptions

- **breadcrumbs** (array): Contains a list of object items with `name` and `url`.
- **pagination** (object): Contains nested data including `currentPage`, `totalPages`, and `hasNextPage` boolean.
- **products** (array): Contains a list of object items including `name`, `price`, `productId`, and `images`.
- **searchMetadata** (object): Contains nested data regarding the search execution and result count.

**Field Details:**
- **products.aggregateRating**: Includes `ratingValue` (float) and `reviewCount` (int).
- **products.promotions**: Includes `description` (e.g., "After $300 OFF") and `type`.
- **products.images**: Includes `url` (string) and `altText` (string).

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

The scraper utilizes **Playwright** with the **Stealth Plugin** to launch a headless browser instance that mimics human behavior. It navigates to the specified Costco search URL and waits for the product grid to render. 

Once the page is loaded, the script uses **Cheerio** to parse the HTML source code for high-performance data extraction. It identifies product containers and iterates through them to extract IDs, prices, and ratings. The data is passed through a **DataPipeline** class which handles de-duplication and saves results incrementally to a JSONL file. This hybrid approach combines the reliability of browser automation for JavaScript-heavy sites with the speed of static parsing.

## Error Handling & Troubleshooting

### Common Issues
- **Timeout Errors**: Occur if the page takes too long to load. Increase the `timeout` value in the `CONFIG` object.
- **Empty Results**: Costco often updates its CSS selectors. If no products are found, check if the selectors in the extraction logic still match the website's HTML.
- **IP Blocking**: If you receive 403 errors, ensure your ScrapeOps API key is valid and you are using the residential proxy configuration.

### Debugging

Enable detailed logging:

```javascript
// Enable debug logging
console.log('Debug mode enabled');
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

- [BeautifulSoup - Product Search](./python/BeautifulSoup/product_search/README.md)
- [Playwright - Product Search](./python/playwright/product_search/README.md)
- [Selenium - Product Search](./python/selenium/product_search/README.md)

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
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
- **Scraper Code**: See `scraper/costco_scraper_product_search_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.