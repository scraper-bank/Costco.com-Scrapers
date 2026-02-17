# Costco Product Data Scraper - Selenium (Python)

This powerful Python scraper is designed to extract comprehensive product information from Costco.com using Selenium and the Undetected Chromedriver. By leveraging Selenium's browser automation capabilities and ScrapeOps residential proxies, it effectively navigates Costco's dynamic web pages to collect detailed specifications, pricing, and availability data while bypassing common anti-bot protections.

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

- **Product Identity**: Name, Product ID, Brand, and Category
- **Pricing**: Current Price (number), Pre-Discount Price (number), and Currency (string)
- **Availability**: Stock status (e.g., "in_stock", "out_of_stock")
- **Content**: Full product description (string) and Features list (array of strings)
- **Media**: Product images with alt text (array of objects) and Video links (array)
- **Technical Specs**: Detailed specifications and Serial Numbers (arrays)
- **Ratings**: Aggregate rating value, review count, and rating scales
- **Source Info**: Product URL and Seller information

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4 undetected-chromedriver selenium-wire
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_data
```

2. Edit the URLs in `scraper/costco_scraper_product_data_v1.py`:

```python
# In costco_scraper_product_data_v1.py
url = "https://www.costco.com/p/-/dell-inspiron-156-touchscreen-laptop-amd-ryzen-7-7730u-fhd-1920-x-1080-windows-11/4000262474?langId=-1"
```

3. Run the scraper:

```bash
python costco_scraper_product_data_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Costco_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.costco.com/p/*` (Individual product pages)
- `https://www.costco.com/[product-slug]/[product-id].html`
- Example: `https://www.costco.com/p/-/dell-inspiron-156-touchscreen-laptop-amd-ryzen-7-7730u-fhd-1920-x-1080-windows-11/4000262474?langId=-1`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
PROXY_CONFIG = {
    'proxy': {
        'http': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'https': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'no_proxy': 'localhost:127.0.0.1'
    }
}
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
| `aggregateRating` | object | Contains ratingValue, reviewCount, bestRating, and worstRating |
| `availability` | string | Current stock status (e.g., "in_stock") |
| `brand` | string | The manufacturer/brand name (e.g., "Dell") |
| `category` | string | Product category breadcrumb path |
| `currency` | string | Three-letter currency code (e.g., "USD") |
| `description` | string | Full text description of the product |
| `features` | array | List of key product feature strings |
| `images` | array | Array of objects containing `url` and `alt_text` |
| `name` | string | Full title of the product |
| `preDiscountPrice` | number | Original price before any savings |
| `price` | number | Current selling price |
| `productId` | string | Unique Costco product identifier |
| `reviews` | array | List of individual review objects |
| `seller` | object | Details about the merchant selling the item |
| `serialNumbers` | array | List of model or serial number objects |
| `specifications` | array | Technical specs list (e.g., RAM, Processor) |
| `url` | string | The source URL of the product page |
| `videos` | array | Links to product demonstration videos |

### Field Descriptions

- **aggregateRating** (object): Contains nested data regarding user feedback scores.
- **availability** (string): Indicates if the item is currently purchasable (in_stock).
- **brand** (string): The brand associated with the product.
- **category** (string): The primary category the product belongs to.
- **currency** (string): The currency used for pricing (default: USD).
- **description** (string): Comprehensive text describing the product.
- **features** (array): A bulleted list of marketing highlights or features.
- **images** (array): High-resolution URLs for product gallery images.
- **name** (string): The official product title.
- **preDiscountPrice** (number): The MSRP or "was" price.
- **price** (number): The final checkout price.
- **productId** (string): Internal SKU or product ID used by Costco.
- **reviews** (array): A collection of customer review data.
- **seller** (object): Information regarding the fulfillment entity.
- **serialNumbers** (array): Model-specific identifiers.
- **specifications** (array): Deep technical details organized as key-value pairs.
- **url** (string): Canonical URL of the scraped page.
- **videos** (array): Embedded or linked video content for the product.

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

This scraper uses **Selenium** with the **undetected-chromedriver** to mimic real human browsing behavior. It initializes a headless (or headed) browser instance that loads the Costco product page, ensuring all JavaScript-heavy elements (like pricing and dynamically loaded features) are fully rendered. 

The extraction process follows these steps:
1. **Initialization**: Sets up a thread-local WebDriver instance with ScrapeOps residential proxy credentials.
2. **Navigation**: Visits the product URL and waits for key elements (like the product title or price) to appear using `WebDriverWait`.
3. **Data Extraction**: Uses a combination of Selenium selectors and BeautifulSoup to parse the page source into the `ScrapedData` dataclass.
4. **Data Pipeline**: Checks for duplicate Product IDs and appends the structured data to a JSONL file.
5. **Concurrency**: Utilizes `ThreadPoolExecutor` to handle multiple product URLs simultaneously, significantly increasing throughput.

## Error Handling & Troubleshooting

- **TimeoutException**: Occurs if the page takes too long to load or a selector isn't found. The scraper includes a retry mechanism to attempt the load again.
- **NoSuchElementException**: If Costco updates their HTML structure, selectors may fail. Check the logs to identify which field failed and update the CSS/XPath selectors.
- **Proxy Authentication**: Ensure your ScrapeOps API key is correct; otherwise, the residential proxy will return a 403 Forbidden error.
- **StaleElementReferenceException**: Handled by the scraper's internal logic to re-locate elements if the DOM refreshes during extraction.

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

This repository provides multiple implementations for scraping Costco Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
- [Playwright - Product Data](./node/playwright/product_data/README.md)
- [Puppeteer - Product Data](./node/puppeteer/product_data/README.md)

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

The scraper supports concurrent requests via Python's `ThreadPoolExecutor`. 

**Recommendations:**
- Start with 2-3 threads for testing.
- Gradually increase based on your ScrapeOps plan limits.
- Monitor for rate limiting; residential proxies help mitigate this, but excessive speed can still trigger site-side blocks.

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
- Suitable for scraping large volumes of product pages

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Costco pages before scraping
5. **Update Selectors**: Costco may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Framework Documentation**: [Selenium Documentation](https://www.selenium.dev/documentation/)
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/costco_scraper_product_data_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.