# Costco Scrapers - Node.js

[![Node.js](https://img.shields.io/badge/Node.js-14+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Efficient Node.js scrapers for Costco.com using Cheerio, Playwright, and Puppeteer to extract product details, search results, and category listings.

This repository provides a robust suite of Node.js-based web scrapers specifically designed for Costco. Utilizing industry-standard frameworks like Playwright, Puppeteer, and Cheerio-Axios, these tools allow you to extract comprehensive product data, pricing, and availability. Whether you need high-speed HTTP requests or full browser rendering for dynamic content, these scrapers are optimized for performance and reliability.

## 📊 What Data You Can Scrape

These Node.js scrapers extract data from Costco.com:

- **Product Data**: Extract detailed information from individual product pages, including SKU, price, specifications, images, and description.
- **Product Search**: Scrape search result pages to gather lists of products, including their titles, prices, and direct links based on specific keywords.
- **Product Category**: Systematically crawl category and sub-category pages to map out product catalogs and inventory levels.

## 📁 Scraper Structure

Each scraper type in the Costco repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── costco_scraper_product_data_v1.js
│   ├── example/
│   │   └── product_data.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── costco_scraper_product_search_v1.js
│   ├── example/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── costco_scraper_product_category_v1.js
│   ├── example/
│   │   └── product_category.json
│   └── README.md
├── reviews/          # Coming soon
└── sellers/          # Coming soon
```

Each scraper directory contains:
- `scraper/` - Implementation files
- `example/` - Sample JSON output files
- `README.md` - Detailed documentation for that scraper

## 🚀 Features

- **Multiple Framework Support**: Cheerio, Playwright, Puppeteer
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Costco's changing HTML structure

## 📋 Requirements

- **Node.js**: Node.js 14 or higher
- **npm**: npm
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [Cheerio](./cheerio-axios/README.md)
- [Playwright](./playwright/README.md)
- [Puppeteer](./puppeteer/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| **Cheerio** | HTTP Library | Static HTML, Speed | Fast | Easy | No |
| **Playwright** | Browser | Complex SPAs, Modern UI | Medium | Medium | Yes |
| **Puppeteer** | Browser | Chrome-specific tasks | Medium | Medium | Yes |

### Framework Documentation

- **Cheerio**: [README](./cheerio-axios/README.md) | [Official Docs](https://cheerio.js.org/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Puppeteer**: [README](./puppeteer/README.md) | [Official Docs](https://pptr.dev/)

## 🛡️ Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Costco's anti-bot measures:

- **Proxy Rotation**: May help distribute requests across multiple IP addresses
- **Request Header Optimization**: May optimize headers to reduce detection
- **Rate Limiting Management**: Built-in rate limiting and retry logic

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

Get your API key at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

## 📦 Output Format

All scrapers output data in **JSONL format** (one JSON object per line):

- **Efficient**: Each line is a complete JSON object
- **Streamable**: Process line-by-line without loading entire file
- **Database-Friendly**: Easy to import into databases
- **Large Dataset Support**: Handles millions of records efficiently

Example output file: `costco_com_product_page_scraper_data_20260114_120000.jsonl`

## 🤔 Choosing the Right Framework

Selecting the right framework for Costco depends on your specific requirements:

- **Use Cheerio (HTTP)** if you need maximum speed and the data is available in the initial HTML source. This is the most resource-efficient method and is ideal for large-scale category crawling.
- **Use Playwright or Puppeteer (Browser)** if Costco's pages are loading content dynamically via JavaScript (e.g., pricing that updates after zip code selection or infinite scroll search results).
- **Performance Considerations**: Browser-based scraping is significantly slower and more resource-intensive than HTTP-based scraping. Only use them if static extraction fails.
- **Complexity**: Cheerio is easier to maintain. Browser automation requires managing browser instances, timeouts, and headless configurations.

## ⚠️ Common Issues & Solutions

- **Installation Problems**: Ensure you run `npm install` in the specific framework directory. For Playwright/Puppeteer, ensure browser binaries are downloaded (`npx playwright install`).
- **Dependency Conflicts**: Use a clean `node_modules` folder and ensure your Node.js version meets the minimum requirement (v14+).
- **Anti-bot Blocking**: Costco uses sophisticated bot detection. If you receive 403 Forbidden errors, ensure your ScrapeOps API key is active and you are using the proxy rotation features.
- **Selector Changes**: E-commerce sites frequently update their HTML classes. If data returns as `null`, check the `scraper/` file and update the CSS selectors.
- **Performance Issues**: When using Puppeteer or Playwright, limit the number of concurrent browser contexts to avoid crashing your system or getting IP banned.

## 🔗 Alternative Implementations

This repository also provides Python implementations:

- [Python Scrapers](../python/README.md)

## 📖 Best Practices

1. **Use Virtual Environments**: Isolate dependencies per project to avoid version conflicts.
2. **Respect Rate Limits**: Use appropriate delays and concurrency settings to avoid overwhelming Costco's servers.
3. **Monitor ScrapeOps Usage**: Track your API usage and success rates in the ScrapeOps dashboard.
4. **Handle Errors Gracefully**: Implement proper try-catch blocks to handle network timeouts or missing elements.
5. **Validate URLs**: Ensure URLs are valid Costco pages (e.g., containing `/p/` for products) before scraping.
6. **Update Selectors Regularly**: Costco may change HTML structure during seasonal sales; keep your selectors updated.
7. **Test Regularly**: Test scrapers on a small batch of URLs regularly to catch breaking changes early.
8. **Handle Missing Data**: Some products may not have ratings or specific attributes; handle null values appropriately in your post-processing.
9. **Browser Management**: For browser automation, always close the browser instance in a `finally` block to prevent memory leaks.
10. **Use JSONL Format**: Efficient for large datasets, allowing you to append data without rewriting the entire file.

## 📚 Resources & Documentation

### Framework Documentation
- **Cheerio**: [https://cheerio.js.org/](https://cheerio.js.org/)
- **Playwright**: [https://playwright.dev/](https://playwright.dev/)
- **Puppeteer**: [https://pptr.dev/](https://pptr.dev/)

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Node.js Documentation**: https://nodejs.org/docs/

### Project Resources
- **Root README**: [../README.md](../README.md) - Overview of all implementations
- **Framework READMEs**: See individual framework directories for specific guides
- **Scraper READMEs**: See individual scraper directories for detailed documentation

## ⚖️ License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Costco's Terms of Service and robots.txt when using these scrapers.

See [LICENSE](../LICENSE) for full license details.

## ⚠️ Disclaimer

This software is provided for educational and commercial purposes. Users are responsible for ensuring their use complies with:

- Costco's Terms of Service
- Costco's robots.txt
- Applicable laws and regulations
- Rate limiting and respectful scraping practices

The authors and contributors are not responsible for any misuse of this software.