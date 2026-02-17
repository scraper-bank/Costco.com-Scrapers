# Costco Product Search Scraper - Cheerio (Node.js)

This high-performance Node.js scraper is designed to extract comprehensive product listing data from Costco search result pages. Utilizing Axios for HTTP requests and Cheerio for lightning-fast HTML parsing, it efficiently captures product details, pricing, ratings, and pagination metadata while integrating with ScrapeOps for robust proxy management and anti-bot bypass.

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

- **breadcrumbs (array)**: Navigation path including names and URLs.
- **pagination (object)**: Current page, total pages, and next/previous page status.
- **products (array)**: Detailed list of items including:
    - Product name (string)
    - Product ID (string)
    - Price (number) and Currency (string)
    - Aggregate Rating (object with value and review count)
    - Availability status (string)
    - Images (array of objects with URL and alt text)
    - Product URL (string)
    - Seller information (object)
    - Badges/Deals (array)
- **searchMetadata (object)**: Metadata related to the search query performed.
- **sponsoredProducts (array)**: List of promoted items appearing in search results.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install cheerio axios
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/cheerio-axios/product_search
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

- `https://www.costco.com/s?keyword=[QUERY]`
- `https://www.costco.com/CatalogSearch?keyword=[QUERY]`
- `https://www.costco.com/[CATEGORY-NAME].html` (Search/Listing pages)

Examples:
- `https://www.costco.com/s?keyword=laptop`
- `https://www.costco.com/s?keyword=organic+coffee`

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
| `pagination` | object | Object containing navigation state like `currentPage` and `hasNextPage` |
| `products` | array | Array of objects containing individual product details |
| `searchMetadata` | object | Object containing nested data about the search execution |
| `sponsoredProducts` | array | Array of objects representing paid search placements |

### Field Descriptions

- **breadcrumbs** (array): Contains a list of object items, each with a `name` and `url`.
- **pagination** (object): Contains nested data including `currentPage` (number), `totalPages` (number), and boolean flags for page availability.
- **products** (array): Contains a list of object items representing the organic search results.
- **searchMetadata** (object): Contains nested data regarding the query context.
- **sponsoredProducts** (array): Contains a list of object items for products promoted via advertising.

### Field Details

- **products.aggregateRating**: Includes `ratingValue` (float), `reviewCount` (integer), and scale bounds (`bestRating`, `worstRating`).
- **products.images**: An array of objects containing absolute URLs to high-resolution product imagery.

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

This scraper uses a static extraction approach optimized for speed:
- **Request Management**: It uses `axios` to send GET requests to Costco search URLs via the ScrapeOps Proxy API.
- **HTML Parsing**: Once the HTML is retrieved, `cheerio` loads the document into a virtual DOM, allowing for jQuery-like selection of elements.
- **Data Extraction**: It targets specific CSS selectors to extract product names, prices (cleaned of currency symbols), and metadata.
- **Pipeline**: Extracted data is passed through a `DataPipeline` class which handles deduplication and streams results into a `.jsonl` file to maintain a low memory footprint.
- **URL Handling**: A helper function `makeAbsoluteURL` ensures all relative links (product pages, images) are converted to full URLs.

## Error Handling & Troubleshooting

- **Empty Results**: If the scraper returns no products, Costco may have updated their CSS selectors or you may be blocked. Check the `log` output.
- **403 Forbidden**: This usually indicates anti-bot detection. Ensure your ScrapeOps API key is active and consider enabling advanced proxy headers.
- **Network Timeouts**: Increase the `timeout` value in the `CONFIG` object if you are on a slow connection.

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
- **Scraper Code**: See `scraper/costco_scraper_product_search_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.