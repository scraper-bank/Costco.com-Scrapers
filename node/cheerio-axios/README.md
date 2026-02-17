# Costco Scrapers - Cheerio (Node.js)

Efficiently extract product, category, and search data from Costco using these high-performance Node.js scrapers built with Cheerio and Axios. This suite provides a lightweight, fast, and reliable solution for gathering large-scale retail data from Costco's web platform.

## Overview

This directory contains Node.js scrapers built with **Cheerio**.

## Available Scrapers

- [Product Category](./product_category/README.md)
- [Product Data](./product_data/README.md)
- [Product Search](./product_search/README.md)

## Why Cheerio?

The combination of **Cheerio and Axios** is the gold standard for high-performance web scraping in the Node.js ecosystem when dealing with server-side rendered (SSR) content. Unlike browser-based tools like Puppeteer or Playwright, Cheerio does not render JavaScript or load heavy assets like images and CSS, making it significantly faster and less resource-intensive.

**Key features and capabilities:**
- **Extreme Speed:** By parsing raw HTML strings rather than spinning up a full browser instance, Cheerio can process hundreds of pages in the time it takes a headless browser to load one.
- **Low Resource Overhead:** Ideal for running on low-cost VPS instances or serverless functions where RAM and CPU are limited.
- **jQuery Syntax:** Uses a familiar, industry-standard API to traverse the DOM and extract data with CSS selectors.
- **Predictable Performance:** Axios provides a robust HTTP client with built-in support for timeouts, interceptors, and custom headers.

**When to use this stack:**
This stack is best used for Costco pages where the primary data is contained within the initial HTML response. It is the preferred choice for bulk data extraction where speed and cost-efficiency are the highest priorities.

## Prerequisites

- **Node.js**: Node.js 14 or higher
- **npm**: npm
- **ScrapeOps API Key**: For anti-bot protection (free tier available)

## Installation

1. Navigate to the specific scraper directory:
```bash
cd product_category  # or product_data, product_search
```

2. Install dependencies:
```bash
npm install cheerio axios
```

3. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

4. Update the API key in the scraper file:
```node
API_KEY = 'YOUR-API-KEY'
```

## Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Costco's anti-bot measures:
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## Output Format

All scrapers output data in **JSONL format** (one JSON object per line):
- Each line represents one product/result
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools

Example output files:
- `costco_com_product_category_page_scraper_data_20260114_120000.jsonl`
- `costco_com_product_page_scraper_data_20260114_120000.jsonl`
- `costco_com_product_search_page_scraper_data_20260114_120000.jsonl`

## Alternative Implementations

This repository provides multiple implementations for different use cases:

### Node.js Alternatives
- [Playwright (Node.js)](../playwright/README.md)
- [Puppeteer (Node.js)](../puppeteer/README.md)

### Python Alternatives
- [BeautifulSoup (Python)](../../python/BeautifulSoup/README.md)
- [Selenium (Python)](../../python/selenium/README.md)
- [Playwright (Python)](../../python/playwright/README.md)

## Project Structure

```
cheerio-axios/
- product_category/
  - example-data/
    - product_category.json
  - README.md
  - scraper/
    - costco_scraper_product_category_v1.js
- product_data/
  - example-data/
    - product_data.json
  - README.md
  - scraper/
    - costco_scraper_product_data_v1.js
- product_search/
  - example-data/
    - product_search.json
  - README.md
  - scraper/
    - costco_scraper_product_search_v1.js
```

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Costco pages before scraping
5. **Update Selectors**: Costco may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early
7. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Cheerio Documentation**: https://cheerio.js.org/
- **Example Outputs**: See `example/` folders in each scraper directory

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using these scrapers.