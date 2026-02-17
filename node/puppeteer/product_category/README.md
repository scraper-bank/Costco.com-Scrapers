# Costco Product Category Scraper - Puppeteer (Node.js)

Automate the extraction of comprehensive product listing data from Costco category pages using Node.js and Puppeteer. This high-performance scraper captures product details, pricing, availability, and pagination metadata while navigating Costco's dynamic web structure. It features integrated stealth plugins and ScrapeOps proxy support to reliably bypass anti-bot detections.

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

- **Category Metadata**: Category name, ID, URL, and full breadcrumb path (array).
- **Product Listings**: Array of products found on the page including IDs and names.
- **Pricing & Availability**: Currency (USD) and stock status (string).
- **Navigation Data**: Full pagination details including current page and next page URLs.
- **Filtering Info**: Active filters applied during the crawl (e.g., Delivery, Stock status).
- **Media**: Banner images (string) and associated video/image arrays.
- **Seller Details**: Information regarding the merchant or fulfillment provider.
- **Technical Specs**: Product specifications, serial numbers, and feature lists.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install puppeteer-extra puppeteer-extra-plugin-stealth cheerio puppeteer
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/puppeteer/product_category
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

The scraper supports the following URL patterns:

- `https://www.costco.com/[category-name].html`
- `https://www.costco.com/[category-name].html?page=[number]`

**Examples:**
- `https://www.costco.com/desktops-servers.html`
- `https://www.costco.com/laptops.html`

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
| `aggregateRating` | null | null value |
| `appliedFilters` | array | List of active filter objects (name/value) |
| `availability` | string | Stock status (e.g., "in_stock") |
| `bannerImage` | string | URL of the category header image |
| `brand` | string | Brand name if applicable |
| `breadcrumbs` | array | List of objects containing 'name' and 'url' |
| `category` | string | Primary category name |
| `categoryId` | string | Internal slug or ID for the category |
| `categoryName` | string | Display name of the category |
| `categoryUrl` | string | Canonical URL of the category |
| `currency` | string | Currency code (e.g., "USD") |
| `description` | string | SEO or header description text |
| `features` | array | List of specific category features |
| `images` | array | Array of category-related images |
| `name` | string | Name field |
| `pagination` | object | Contains `currentPage` and `nextPageUrl` |
| `preDiscountPrice` | null | Placeholder for pricing |
| `price` | null | Placeholder for pricing |
| `productId` | string | ID of the item |
| `products` | array | Array of objects representing items in the list |
| `reviews` | array | Review data if present |
| `seller` | object | Nested object with seller information |
| `serialNumbers` | array | List of serial numbers |
| `specifications` | array | List of product specifications |
| `subcategories` | null | Nested sub-category links |
| `url` | string | Current page URL |
| `videos` | array | Related video links |

### Field Descriptions

- **aggregateRating** (null): Currently not populated for category-level summaries.
- **appliedFilters** (array): Captures what filters were active during the scrape (e.g., "In Stock Only").
- **availability** (string): Indicates if the items in the category are generally available.
- **bannerImage** (string): The promotional image URL found at the top of the category.
- **breadcrumbs** (array): Hierarchical navigation links leading to the current page.
- **pagination** (object): Critical for crawling; identifies if more results exist.
- **products** (array): The core list of product items extracted from the grid.
- **seller** (object): Details about the entity selling the products (usually Costco).

### Field Details
- **pagination**: Includes `currentPage` (integer) and `nextPageUrl` (string).
- **appliedFilters**: Array of objects with `filterName` and `filterValue`.
- **breadcrumbs**: Array of objects with `name` and `url`.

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

This scraper uses **Puppeteer** combined with the **Stealth Plugin** to launch a headless browser instance that mimics human behavior. 
1. **Navigation**: It navigates to the specified Costco category URL using a residential proxy via ScrapeOps.
2. **Extraction**: Once the page is loaded, it passes the HTML to **Cheerio** for fast, synchronous parsing of the DOM.
3. **Data Processing**: It identifies product grids, extracts attributes like names, prices (where visible), and IDs, and processes breadcrumbs and pagination links.
4. **Persistence**: The `DataPipeline` class manages the output, checking for duplicates and saving records line-by-line into a `.jsonl` file to ensure data safety even if the process is interrupted.

## Error Handling & Troubleshooting

### Troubleshooting
- **Empty Results**: Costco often hides prices or products behind a login or specific zip code. Ensure the residential proxy is set to a US location.
- **Selector Failures**: If the layout changes, update the `extractData` function.
- **Timeout Errors**: The `CONFIG.timeout` is set to 180 seconds; increase this if the network is slow or proxies are rotating heavily.
- **Rate Limiting**: If you see 403 errors, decrease `maxConcurrency` or verify your ScrapeOps API key status.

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

This repository provides multiple implementations for scraping Costco Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
- [Playwright - Product Category](./node/playwright/product_category/README.md)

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
- **Example Output**: See `example-data/product_category.json` for sample data structure
- **Scraper Code**: See `scraper/costco_scraper_product_category_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.