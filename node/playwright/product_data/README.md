# Costco Product Data Scraper - Playwright (Node.js)

The Costco Product Data Scraper is a powerful Node.js solution designed to extract comprehensive product information from Costco.com. Utilizing Playwright for browser automation and Cheerio for high-speed parsing, this scraper efficiently captures pricing, specifications, and availability. It features built-in ScrapeOps integration to navigate anti-bot protections and ensure reliable data collection at scale.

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

- **Product Identification**: Name (string), Product ID (string), and Brand (string).
- **Pricing & Currency**: Current Price (number), Pre-discount Price (number), and Currency (string).
- **Availability**: Stock status (string).
- **Ratings & Reviews**: Aggregate rating (object including rating value and review count) and individual reviews (array).
- **Media**: High-resolution product images (array of objects with URLs and alt text) and Videos (array).
- **Product Details**: Full description (string), key features (array of strings), and technical specifications (array of objects).
- **Seller Info**: Seller details (object).
- **Metadata**: Product URL and Serial Numbers (array).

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
cd node/playwright/product_data
```

2. Edit the URLs in `scraper/costco_scraper_product_data_v1.js`:

```javascript
// In costco_scraper_product_data_v1.js
const url = "https://example.com/product";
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

- `https://www.costco.com/p/` (Standard product pages)
- `https://www.costco.com/[product-name].product.[id].html`
- Example: `https://www.costco.com/p/-/dell-inspiron-156-touchscreen-laptop-amd-ryzen-7-7730u-fhd-1920-x-1080-windows-11/4000262474?langId=-1`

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
| `aggregateRating` | object | Contains `bestRating`, `ratingValue`, `reviewCount`, and `worstRating` |
| `availability` | string | Current stock status (e.g., "in_stock") |
| `brand` | string | The manufacturer/brand name |
| `category` | string | Product category breadcrumbs |
| `currency` | string | ISO currency code (e.g., "USD") |
| `description` | string | Detailed product description text |
| `features` | array | List of bullet-point highlights |
| `images` | array | List of image objects containing `url` and `altText` |
| `name` | string | Full product title |
| `preDiscountPrice` | number | Original price before any savings |
| `price` | number | Current selling price |
| `productId` | string | Unique Costco item identifier |
| `reviews` | array | List of individual customer review objects |
| `seller` | object | Information about the merchant/fulfillment |
| `serialNumbers` | array | Associated model or serial numbers |
| `specifications` | array | List of objects containing technical attribute pairs |
| `url` | string | The source URL of the product |
| `videos` | array | List of associated product video links |

### Field Descriptions

- **aggregateRating** (object): Contains nested data related to user sentiment and score.
- **availability** (string): in_stock or out_of_stock status.
- **brand** (string): e.g., Dell, Apple, Kirkland Signature.
- **category** (string): The department or product group.
- **currency** (string): Typically USD.
- **description** (string): Full text content describing the item.
- **features** (array): Contains a list of string items highlighting key selling points.
- **images** (array): Contains a list of object items with direct CDN links.
- **name** (string): The full marketing name of the product.
- **preDiscountPrice** (number): The "MSRP" or original price.
- **price** (number): The final price the user pays.
- **productId** (string): The internal Costco Item Number.
- **reviews** (array): Contains a list of individual feedback items.
- **seller** (object): Information about the entity selling the product.
- **serialNumbers** (array): Contains a list of object items for specific hardware identification.
- **specifications** (array): Contains technical details like dimensions, weight, and materials.
- **url** (string): The canonical URL of the product page.
- **videos** (array): Contains a list of object items including video URLs.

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

The scraper follows a hybrid extraction approach for maximum efficiency. It uses **Playwright** to navigate the Costco website, handling JavaScript execution and any necessary interactions. Once the page is loaded, the HTML is passed to **Cheerio**, which performs rapid parsing of the DOM to extract structured data.

1. **Initialization**: Configures Playwright with a `StealthPlugin` to minimize detection.
2. **Navigation**: Requests the target URL through the **ScrapeOps Residential Proxy** network to bypass IP-based blocking.
3. **Extraction**: Uses CSS selectors and Cheerio to pull data from the page source, including nested objects like specifications and ratings.
4. **Data Pipeline**: Checks for duplicates and saves the valid data into a `.jsonl` file in real-time to prevent data loss.

## Error Handling & Troubleshooting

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

The scraper includes retry logic with configurable retry attempts and exponential backoff. If a request fails due to network issues or proxy timeouts, the `maxRetries` setting in the `CONFIG` object determines how many times the scraper will re-attempt the request.

## Alternative Implementations

This repository provides multiple implementations for scraping Costco Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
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