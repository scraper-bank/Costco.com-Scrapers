# Costco Product Data Scraper - Cheerio (Node.js)

This specialized tool efficiently extracts comprehensive product information from Costco.com using Node.js and the Cheerio library. It is designed to navigate product pages, parse complex HTML structures, and deliver structured data including pricing, specifications, and media assets while utilizing ScrapeOps for enhanced request reliability.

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

- **Product Identification**: Name, Product ID, Brand, and Category
- **Pricing Data**: Current Price, Pre-discount Price, and Currency (USD)
- **Product Details**: Full Description, Features list, and Specifications
- **Media Assets**: High-resolution Images (URLs and alt text) and Video links
- **Availability**: Stock status and Seller information
- **Social Proof**: Aggregate Ratings (value and count) and individual Reviews
- **Technical Info**: Serial Numbers and Source URL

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
cd node/cheerio-axios/product_data
```

2. Edit the URLs in `scraper/costco_scraper_product_data_v1.js`:

```javascript
// In costco_scraper_product_data_v1.js
const url = "https://www.costco.com/p/-/dell-inspiron-156-touchscreen-laptop-amd-ryzen-7-7730u-fhd-1920-x-1080-windows-11/4000262474";
```

3. Run the scraper:

```bash
node costco_scraper_product_data_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Costco_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.costco.com/p/-/product-name/product-id`
- `https://www.costco.com/[category-path]/[product-name].product.[id].html`
- Valid Costco product detail pages containing structured schema or standard product selectors.

Example: `https://www.costco.com/p/-/dell-inspiron-156-touchscreen-laptop-amd-ryzen-7-7730u-fhd-1920-x-1080-windows-11/4000262474?langId=-1`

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
- **availability** (string): Current stock status (e.g., "in_stock").
- **brand** (string): The manufacturer name (e.g., "Dell").
- **category** (string): Breadcrumb or category classification.
- **currency** (string): Three-letter currency code (e.g., "USD").
- **description** (string): Full text description of the product.
- **features** (array): Highlights or bullet points found on the page.
- **images** (array): List of image objects containing `url` and `alt_text`.
- **name** (string): The full product title.
- **preDiscountPrice** (number): The original price before any savings.
- **price** (number): The final checkout price.
- **productId** (string): Unique identifier for the item.
- **reviews** (array): A list of individual customer review objects.
- **seller** (object): Details about the merchant selling the item.
- **serialNumbers** (array): List of related serial or model numbers.
- **specifications** (array): Technical attribute pairs (e.g., "Processor": "AMD Ryzen 7").
- **url** (string): The source URL of the scraped page.
- **videos** (array): Links to product demonstration videos.

### Field Details
- **Images/Videos**: These are arrays of objects containing absolute URLs, ensuring that relative paths are automatically converted to full `https://www.costco.com` links.
- **Specifications**: Typically structured as key-value pairs representing the "Product Details" table on Costco.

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

This scraper uses a high-performance **Node.js** stack featuring **Axios** for HTTP requests and **Cheerio** for HTML parsing. 

1. **Navigation**: The script sends GET requests to the specified Costco URLs via the ScrapeOps Proxy API.
2. **Parsing**: Once the HTML is retrieved, Cheerio loads the DOM. The scraper specifically targets JSON-LD schema scripts (LD+JSON) which often contain clean, structured product data, falling back to CSS selectors if schema data is missing.
3. **URL Normalization**: A helper function `makeAbsoluteURL` ensures all image and link paths are fully qualified.
4. **Data Pipeline**: The `DataPipeline` class manages the flow of information, checking for duplicate `productId` entries before appending the result as a new line in a JSONL file.
5. **Persistence**: Data is saved incrementally, ensuring that even if the process is interrupted, previously scraped data remains safe.

## Error Handling & Troubleshooting

- **Timeout Errors**: Increase the `CONFIG.timeout` value if the connection is slow.
- **Empty Fields**: Costco sometimes updates its DOM structure. If fields return `null`, check if the CSS selectors in the `extractData` function need updating.
- **Blocking**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and consider reducing `maxConcurrency`.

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

This repository provides multiple implementations for scraping Costco Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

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
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/costco_scraper_product_data_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using this scraper.