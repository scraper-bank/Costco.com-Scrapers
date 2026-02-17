# Costco Product Data Scraper - Playwright (Python)

This powerful Python-based scraper is designed to extract comprehensive product information from Costco.com using the Playwright framework. It leverages browser automation to handle dynamic content and integrates seamlessly with ScrapeOps to navigate anti-bot protections, ensuring reliable data extraction for product details, pricing, and specifications.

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

- **Product Identification**: Name (string), Product ID (string), Brand (string), and Category (string).
- **Pricing & Availability**: Current Price (number), Pre-discount Price (number), Currency (string), and Stock Availability (string).
- **Media**: Images (array of objects with URLs and alt text) and Videos (array of objects).
- **Product Details**: Full Description (string), Key Features (array of strings), and Specifications (array of key-value objects).
- **Ratings & Reviews**: Aggregate Rating (object containing rating value and review count) and detailed Reviews (array).
- **Seller Info**: Seller name and details (object).
- **Metadata**: Product URL (string) and Serial Numbers (array).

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
cd python/playwright/product_data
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

- `https://www.costco.com/p/{product-name}/{product-id}`
- `https://www.costco.com/{product-slug}.product.{id}.html`
- Valid product detail pages on `https://www.costco.com`

Example URL: `https://www.costco.com/p/-/dell-inspiron-156-touchscreen-laptop-amd-ryzen-7-7730u-fhd-1920-x-1080-windows-11/4000262474?langId=-1`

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
| `aggregateRating` | object | Object containing nested fields |
| `availability` | string | String value |
| `brand` | string | String value |
| `category` | string | String value |
| `currency` | string | String value |
| `description` | string | String value |
| `features` | array | Array of strings |
| `images` | array | Array of objects |
| `name` | string | String value |
| `preDiscountPrice` | number | Numeric value |
| `price` | number | Numeric value |
| `productId` | string | String value |
| `reviews` | array | Array |
| `seller` | object | Object containing nested fields |
| `serialNumbers` | array | Array of objects |
| `specifications` | array | Array of objects |
| `url` | string | String value |
| `videos` | array | Array of objects |

### Field Descriptions

- **aggregateRating** (object): Contains nested data like `ratingValue` and `reviewCount`.
- **availability** (string): Current stock status (e.g., `in_stock`, `out_of_stock`).
- **brand** (string): The manufacturer or brand name (e.g., Dell).
- **category** (string): The breadcrumb or product category.
- **currency** (string): Currency code (e.g., USD).
- **description** (string): Detailed text description of the product.
- **features** (array): Contains a list of key selling points or features.
- **images** (array): Contains a list of objects with `url` and `alt_text`.
- **name** (string): The full title of the product.
- **preDiscountPrice** (number): The original price before any savings.
- **price** (number): The current selling price.
- **productId** (string): Costco's unique identifier for the product.
- **reviews** (array): Contains a list of individual customer review items.
- **seller** (object): Details about the merchant (defaults to Costco Wholesale).
- **serialNumbers** (array): List of related serial or model numbers.
- **specifications** (array): Technical specs (e.g., Processor, RAM, Storage).
- **url** (string): The direct link to the product page.
- **videos** (array): Links to product video demonstrations.

### Additional Details
- **Images**: Each object in the array includes a high-resolution URL and descriptive alt text.
- **Specifications**: Typically structured as a list of objects with "label" and "value" keys.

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

1. **Initialization**: The scraper uses `playwright` to launch an asynchronous browser instance. It applies `stealth_async` to the page to minimize detection by mimicking real user behavior.
2. **Navigation**: It navigates to the specified Costco product URL using residential proxies configured via ScrapeOps.
3. **Extraction**:
   - It waits for essential elements to load.
   - It uses a combination of CSS selectors and JSON-LD parsing to extract structured data.
   - It processes complex fields like specifications and image galleries into clean Python dictionaries.
4. **Data Pipeline**: Extracted data is validated through a `DataPipeline` class which checks for duplicates based on `productId`.
5. **Storage**: Successfully scraped items are appended to a `.jsonl` file in real-time, ensuring data safety even if the process is interrupted.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, try increasing the `wait_until` timeout in the Playwright `goto` command.
- **Missing Selectors**: Costco updates its UI frequently. If fields return empty, check if the CSS selectors in the `ScrapedData` logic need updating.
- **Proxy Issues**: Ensure your ScrapeOps API key is valid and has remaining credits.
- **Rate Limiting**: If you receive 403 or 429 errors, increase the delay between requests or check your ScrapeOps dashboard for blocking patterns.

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
- [Selenium - Product Data](./python/selenium/product_data/README.md)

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

The scraper supports concurrent requests using Python's `asyncio`. See the scraper code for configuration options.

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
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/costco_scraper_product_data_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.