# Costco Product Category Scraper - BeautifulSoup (Python)

This efficient Python scraper is designed to extract comprehensive product listing data from Costco category pages using the BeautifulSoup library. It seamlessly integrates with the ScrapeOps Proxy to bypass anti-bot detections, allowing you to collect structured data including product details, pricing, availability, and pagination info from Costco's catalog.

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

- **appliedFilters (array)**: List of active filters applied to the category view.
- **bannerImage (string)**: URL of the category header or promotional banner image.
- **breadcrumbs (array)**: Navigation path including names and URLs (e.g., Home > Computers).
- **categoryId (string/null)**: The unique identifier for the specific category.
- **categoryName (string)**: The human-readable name of the category (e.g., "Desktop Computers & PCs").
- **categoryUrl (string)**: The direct link to the category page.
- **description (string)**: The SEO or marketing description of the category.
- **pagination (object)**: Includes current page, total pages, total results, and next/prev page URLs.
- **products (array)**: Detailed list of products containing:
    - Product Name (string)
    - Price (number)
    - Product ID (string)
    - Rating & Review Count
    - Availability Status
    - Image URL
- **subcategories (array)**: List of related sub-categories found on the page.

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
cd python/beautifulsoup/product_category
```

2. Edit the URLs in `scraper/costco_scraper_product_category_v1.py`:

```python
# In costco_scraper_product_category_v1.py
url = "https://www.costco.com/desktops-servers.html"
```

3. Run the scraper:

```bash
python costco_scraper_product_category_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Costco_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.costco.com/[category-name].html`
- `https://www.costco.com/[parent-category]/[child-category].html`

**Example URLs:**
- `https://www.costco.com/desktops-servers.html`
- `https://www.costco.com/laptops-notebooks.html`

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
| `appliedFilters` | array | Array of filter names currently active |
| `bannerImage` | string | URL of the category banner image |
| `breadcrumbs` | array | Array of objects containing 'name' and 'url' |
| `categoryId` | null | Internal category identifier (if available) |
| `categoryName` | string | Name of the category being scraped |
| `categoryUrl` | string | The URL of the category page |
| `description` | string | Text description of the category |
| `pagination` | object | Object containing nested fields: currentPage, totalPages, totalResults |
| `products` | array | Array of objects containing product details (price, name, rating, etc.) |
| `subcategories` | array | Array of objects representing child categories |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the view.
- **bannerImage** (string): The primary image link for the category header.
- **breadcrumbs** (array): Navigation trail mapping the site hierarchy.
- **categoryId** (null): Usually null on main category pages but reserved for internal IDs.
- **categoryName** (string): e.g., "Desktop Computers & PCs".
- **categoryUrl** (string): The canonical URL of the page.
- **description** (string): Marketing text describing the product range.
- **pagination** (object): Metadata about the list size and current position.
- **products** (array): The core list of items, including price, brand, and availability.
- **subcategories** (array): Links and names for further narrowing the search.

### Field Details
The `products` array contains objects with the following structure:
- `productId`: Unique string identifier.
- `price`: Numeric value (float).
- `availability`: String (e.g., "in_stock").
- `rating`: Float (e.g., 4.6).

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

- **Navigation**: The scraper takes a starting category URL and uses the `requests` library to fetch the HTML content via the ScrapeOps Proxy.
- **Extraction**: It utilizes **BeautifulSoup** with the `lxml` or `html.parser` to locate specific CSS selectors and data attributes containing product information.
- **Data Processing**: The script cleans currency strings into floats, resolves relative URLs into absolute ones, and structures the raw HTML into a `ScrapedData` dataclass.
- **Storage**: Data is streamed to a `.jsonl` file using the `DataPipeline` class, which also performs basic deduplication to ensure data integrity.
- **Concurrency**: It uses `ThreadPoolExecutor` to handle multiple page requests simultaneously, significantly increasing scraping speed.

## Error Handling & Troubleshooting

- **Connection Errors**: If the scraper cannot reach Costco, verify your internet connection and ScrapeOps API key status.
- **Selector Failures**: If the output is empty, Costco may have updated their HTML structure. Check the logs to see if selectors are returning `None`.
- **Rate Limiting**: If you receive 403 or 429 errors, reduce the number of concurrent threads or check your ScrapeOps dashboard for usage limits.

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

This repository provides multiple implementations for scraping Costco Product Category pages:

### Python Implementations

- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
- [Playwright - Product Category](./node/playwright/product_category/README.md)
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
- **Framework Documentation**: See framework-specific documentation
- **Example Output**: See `example-data/product_category.json` for sample data structure
- **Scraper Code**: See `scraper/costco_scraper_product_category_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.