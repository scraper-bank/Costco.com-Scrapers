# Costco Scrapers - Python

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Comprehensive Python-based web scrapers for Costco.com using BeautifulSoup, Playwright, and Selenium to extract product data, search results, and category listings.

This repository provides a collection of professional Python scrapers designed to extract high-quality data from Costco. Whether you need to monitor prices via BeautifulSoup, handle dynamic content with Playwright, or automate browser interactions with Selenium, these tools offer robust solutions for e-commerce data extraction. Each scraper is optimized for performance and includes built-in support for ScrapeOps to manage proxy rotation and anti-bot bypass.

## 📊 What Data You Can Scrape

These Python scrapers extract data from Costco.com:

- **Product Data**: Extract detailed information from individual product pages, including SKU, price, specifications, images, and availability.
- **Product Search**: Scrape search result pages to gather lists of products, rankings, and basic pricing for specific keywords.
- **Product Category**: Automatically crawl through Costco category pages to discover and extract all products listed within specific departments.

## 📁 Scraper Structure

Each scraper type in the Costco repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── costco_scraper_product_v1.py
│   ├── example/
│   │   └── product.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── costco_scraper_product_search_v1.py
│   ├── example/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── costco_scraper_product_category_v1.py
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

- **Multiple Framework Support**: BeautifulSoup, Playwright, Selenium
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Costco's changing HTML structure

## 📋 Requirements

- **Python**: Python 3.7 or higher
- **pip**: pip
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [BeautifulSoup](./BeautifulSoup/README.md)
- [Playwright](./playwright/README.md)
- [Selenium](./selenium/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| BeautifulSoup | HTTP | Static pages, Price monitoring | Fast | Easy | No |
| Playwright | Browser | Dynamic SPAs, High-scale | Medium | Medium | Yes |
| Selenium | Browser | Complex interactions, Legacy apps | Slow | Medium | Yes |

### Framework Documentation

- **BeautifulSoup**: [README](./BeautifulSoup/README.md) | [Official Docs](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Selenium**: [README](./selenium/README.md) | [Official Docs](https://www.selenium.dev/documentation/)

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

Choosing the right Python framework depends on your specific Costco scraping goals:

*   **When to use BeautifulSoup**: Use this for high-speed scraping of static content. It’s ideal for simple product data extraction where the data is already present in the initial HTML response. It consumes the fewest resources.
*   **When to use Playwright**: This is the modern standard for browser automation. Use it if Costco's content is rendered via JavaScript or if you need to bypass sophisticated anti-bot systems that require a real browser fingerprint. It is generally faster and more reliable than Selenium.
*   **When to use Selenium**: Best for developers already familiar with its ecosystem or those needing to support legacy browser automation scripts. It is excellent for complex user flows like clicking through multiple menus to reveal pricing.
*   **Performance vs. Capability**: BeautifulSoup is the fastest but cannot execute JS. Playwright offers the best balance of capability and modern performance. Selenium is the most versatile for UI testing but the slowest for data extraction.

## ⚠️ Common Issues & Solutions

*   **Installation Problems**: Ensure you have run `pip install -r requirements.txt`. For Playwright, remember to run `playwright install` to download the necessary browser binaries.
*   **Anti-Bot Blocking**: Costco uses sophisticated bot detection. If you receive 403 Forbidden errors, ensure you have integrated your ScrapeOps API key to enable proxy rotation and header spoofing.
*   **Selector Changes**: E-commerce sites frequently update their HTML structure. If a scraper stops returning data, check the `README.md` in the specific scraper folder for updated CSS/XPath selector instructions.
*   **Dependency Conflicts**: Always use a Python virtual environment (`venv` or `conda`) to avoid conflicts between different versions of libraries like `urllib3` or `selenium`.
*   **Timeout Issues**: Browser-based scrapers (Playwright/Selenium) may timeout on slow connections. Increase the `timeout` parameters in the scraper scripts if you are scraping high-resolution product images.

## 🔗 Alternative Implementations

This repository also provides Node.js implementations:

- [Node.js Scrapers](../node/README.md)

## 📖 Best Practices

1. **Use Virtual Environments**: Isolate dependencies per project
2. **Respect Rate Limits**: Use appropriate delays and concurrency settings
3. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
4. **Handle Errors Gracefully**: Implement proper error handling and logging
5. **Validate URLs**: Ensure URLs are valid Costco pages before scraping
6. **Update Selectors Regularly**: Costco may change HTML structure
7. **Test Regularly**: Test scrapers regularly to catch breaking changes early
8. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately
9. **Browser Management**: For browser automation, ensure proper cleanup and resource management
10. **Use JSONL Format**: Efficient for large datasets and streaming processing

## 📚 Resources & Documentation

### Framework Documentation
- **BeautifulSoup**: [Official Docs](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [Official Docs](https://playwright.dev/python/docs/intro)
- **Selenium**: [Official Docs](https://www.selenium.dev/documentation/webdriver/)

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Python Documentation**: https://docs.python.org/3/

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