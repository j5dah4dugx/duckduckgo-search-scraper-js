# DuckDuckGo Search Scraper - JavaScript Web Scraper

## 🚀 Overview

Scrape DuckDuckGo search results without personalized results.


## 🔑 Keywords

- duckduckgo scraper
- private search
- serp data

## 🔧 Configuration

1. Get your API key from [ScraperAPI](https://scraperapi.enricho.io)
2. Copy `.env.example` to `.env`
3. Add your `SCRAPERAPI_KEY` to the `.env` file

## ✨ Features

- Extract search_result data from duckduckgo
- Automated proxy rotation and CAPTCHA handling
- Export data to JSON/CSV formats
- Configurable rate limiting and retry logic
- Promise-based async/await

## 🛠️ Tech Stack

- Node.js
- ScraperAPI for proxy management
- axios, cheerio
- dotenv

## 📦 Installation

```bash
# Clone the repository
git clone
cd duckduckgo-search-scraper-javascript

# Install dependencies
npm install
```

### Advanced Configuration

```javascript

const scraper = new Scraper({
    timeout: 30000,
    retries: 3,
    country: 'US',
    render: true,
    premium: false
});

```

## 🤝 Contributing

Contributions are welcome! Please read the contributing guidelines before submitting a PR.

## 📄 License

MIT License - see the [LICENSE](LICENSE) file for details

## 🔗 Resources

- [ScraperAPI Documentation](https://scraperapi.enricho.io)
- [duckduckgo Website](https://duckduckgo.com)

## ⭐ Support

If this project helps you, please consider giving it a star!

---
Built with ❤️ using [ScraperAPI](https://scraperapi.enricho.io)