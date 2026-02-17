# Costco Product Category Scraper - Playwright (Node.js)

This specialized Node.js scraper is designed to extract comprehensive product listing data from Costco category pages using the Playwright framework. It efficiently handles dynamic content, pagination, and anti-bot measures to deliver structured product data, including pricing, availability, and category metadata, in a ready-to-use format.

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

- **appliedFilters (array)**: List of active filters applied to the search/category results.
- **bannerImage (string)**: URL of the category's header or promotional banner image.
- **breadcrumbs (array)**: Navigation path leading to the current category.
- **categoryId (string/null)**: The internal unique identifier for the category.
- **categoryName (string)**: The human-readable name of the category (e.g., "Desktop Computers & PCs").
- **categoryUrl (string)**: The direct canonical URL of the category page.
- **description (string)**: The SEO or marketing description provided for the category.
- **pagination (object)**: Details including Current Page, Total Pages, and Total Results count.
- **products (array)**: List of products containing names, prices, IDs, ratings, review counts, and availability status.
- **subcategories (array)**: List of related sub-categories or child links found on the page.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install playwright cheerio playwright-extra puppeteer-extra-plugin-stealth
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/playwright/product_category
```

2. Edit the URLs in `scraper/costco_scraper_product_category_v1.js`:

```javascript
// In costco_scraper_product_category_v1.js
const url = "https://www.costco.com/desktops-servers.html";
```

3. Run the scraper:

```bash
node costco_scraper_product_category_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Costco_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following Costco URL patterns:

- `https://www.costco.com/[category-name].html`
- `https://www.costco.com/CatalogSearch?keyword=[query]` (Search results often share the category layout)

**Example URL:** `https://www.costco.com/desktops-servers.html`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```javascript
// ScrapeOps residential proxy configuration
const PROXY_CONFIG = {
    server: 'http://residential-proxy.scrapeops.io:8181',
    username: 'scrapeops',
    password: API_KEY
};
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
| `appliedFilters` | array | List of active filter objects with name and value |
| `bannerImage` | string | URL of the main category banner |
| `breadcrumbs` | array | List of objects containing navigation names and URLs |
| `categoryId` | null | The unique ID of the Costco category |
| `categoryName` | string | Name of the category being scraped |
| `categoryUrl` | string | Full URL of the category page |
| `description` | string | Category marketing or descriptive text |
| `pagination` | object | Nested object with currentPage, totalPages, and totalResults |
| `products` | array | List of objects containing detailed product information |
| `subcategories` | array | List of clickable sub-category links and names |

### Field Descriptions

- **appliedFilters** (array): Contains a list of object items representing active UI filters.
- **bannerImage** (string): The URL path to the promotional image displayed at the top of the category.
- **breadcrumbs** (array): Navigation hierarchy used for site mapping.
- **categoryId** (null): Internal ID used by the site (may be null if not found in metadata).
- **categoryName** (string): The title of the category (e.g., "Desktop Computers & PCs").
- **categoryUrl** (string): The source URL of the page.
- **description** (string): Textual summary of the items found in this section.
- **pagination** (object): Contains nested data regarding result counts and page navigation.
- **products** (array): Contains a list of product objects (Price, Name, Rating, etc.).
- **subcategories** (array): Contains a list of related category links.

### Field Details
**Product Object Schema:**
- `productId`: Unique SKU or item number.
- `price`: Numeric value of the current price.
- `availability`: Status such as `in_stock` or `out_of_stock`.
- `rating`: Average customer star rating (0.0 to 5.0).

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

This scraper uses **Playwright** to launch a headless browser instance, which is essential for Costco as the site relies on JavaScript to render product grids and pricing. 

1. **Navigation**: It initializes a browser context using the `playwright-extra` stealth plugin to mimic real user behavior. 
2. **Proxying**: Requests are routed through ScrapeOps Residential Proxies to bypass IP-based rate limiting.
3. **Extraction**: Once the page is loaded, the scraper passes the HTML content to **Cheerio**. This allows for high-speed parsing of the DOM using jQuery-like selectors.
4. **Data Normalization**: It includes helper functions to detect currency symbols, convert relative URLs to absolute paths, and clean price strings into numeric formats.
5. **Pipeline**: Extracted items are passed through a data pipeline that checks for duplicates and writes results line-by-line into a `.jsonl` file.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load within 180 seconds, the scraper will trigger a retry. Increase the `timeout` in the `CONFIG` object for very slow connections.
- **Missing Prices**: Some Costco prices are only visible to members or after adding to a cart. The scraper handles missing prices by setting them to `null` to avoid breaking the pipeline.
- **Selector Failures**: If the site layout changes, update the CSS selectors in the extraction logic.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and consider reducing `maxConcurrency`.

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

The scraper includes retry logic with configurable retry attempts (default: 3) and exponential backoff.

## Alternative Implementations

This repository provides multiple implementations for scraping Costco Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
- [Puppeteer - Product Category](./node/puppeteer/product_category/README.md)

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
- **Framework Documentation**: [https://playwright.dev/](https://playwright.dev/)
- **Example Output**: See `example-data/product_category.json` for sample data structure
- **Scraper Code**: See `scraper/costco_scraper_product_category_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.