# Costco Product Category Scraper - Playwright (Python)

This Python-based scraper leverages the Playwright framework to efficiently extract comprehensive product listing data from Costco category pages. By utilizing asynchronous automation and ScrapeOps residential proxies, it reliably captures product details, pagination metadata, and category hierarchies while navigating Costco's dynamic web environment.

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

- **appliedFilters (array)**: List of active filters applied to the current view (e.g., Delivery, Stock status).
- **bannerImage (string)**: URL of the category's promotional header image.
- **breadcrumbs (array)**: Navigation path showing the category hierarchy.
- **categoryId (null)**: Internal category identifier (if present).
- **categoryName (string)**: The display name of the current category.
- **categoryUrl (string)**: The canonical URL of the category page.
- **description (string)**: SEO text and category descriptions found on the page.
- **pagination (object)**: Metadata including current page, total pages, and total result counts.
- **products (array)**: Detailed list of items including brand, price, currency, and availability.
- **subcategories (array)**: Links and names for related sub-sections within the category.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install playwright beautifulsoup4
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/playwright/product_category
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
- `https://www.costco.com/desktops-servers.html`
- General Costco category and sub-category listing pages.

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
| `appliedFilters` | array | Array of objects containing filter names and values |
| `bannerImage` | string | URL to the category banner image |
| `breadcrumbs` | array | List of parent categories with names and URLs |
| `categoryId` | null | Unique identifier for the category |
| `categoryName` | string | Name of the category being scraped |
| `categoryUrl` | string | Full URL of the category page |
| `description` | string | Text description of the category |
| `pagination` | object | Object containing current page, total results, and next page links |
| `products` | array | List of product objects found on the page |
| `subcategories` | array | List of related sub-category links and names |

### Field Descriptions

- **appliedFilters** (array): Contains a list of object items representing active UI filters.
- **bannerImage** (string): The source URL for the main category image.
- **breadcrumbs** (array): Navigation links used to trace the path from the home page.
- **categoryId** (null): Usually null unless specifically found in the page metadata.
- **categoryName** (string): Example: "Desktop Computers & PCs".
- **categoryUrl** (string): The direct link to the scraped category.
- **description** (string): The long-form text describing the products in the category.
- **pagination** (object): Includes `currentPage`, `totalPages`, and `totalResults`.
- **products** (array): Each item contains fields like `brand`, `price`, and `availability`.
- **subcategories** (array): Links to deeper niche categories.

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

This scraper uses **Playwright** for browser automation, allowing it to render JavaScript content just like a real user. 
1. **Initialization**: It launches a headless Chromium browser and applies `playwright-stealth` to minimize detection.
2. **Navigation**: It navigates to the provided Costco category URL using ScrapeOps residential proxies for IP rotation.
3. **Extraction**: It uses a combination of Playwright locators and BeautifulSoup to parse the page DOM. It specifically targets product grids, pagination controls, and filter sidebars.
4. **Data Processing**: Extracted data is structured into a `ScrapedData` dataclass, ensuring type safety and consistency.
5. **Storage**: The `DataPipeline` class checks for duplicates and appends each category result into a JSONL file, ensuring memory efficiency even for large crawls.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, increase the `timeout` in the `goto` function.
- **Selector Failures**: Costco frequently updates its CSS classes. If data returns empty, verify the CSS selectors in the extraction logic.
- **Proxy Issues**: Ensure your ScrapeOps API key is active and has remaining credits if using residential proxies.
- **Empty Results**: Some categories require a zip code to show pricing; the scraper may need to simulate a "Set Delivery Location" action.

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

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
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