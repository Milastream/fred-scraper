[Fred Scraper](https://apify.com/parseforge/fred-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/wTxwbnRh8X878EoDysptDr1AzClsoPHSsuMaYGmWENw/w:1800/cb:1/aHR0cHM6Ly9naXRodWIuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL2Jsb2IvYWQzNWNjYzEzZGRkMDY4YjlkNmNiYTMzZjMyMzk2MmUzOWFlZDViMi9iYW5uZXIuanBnP3Jhdz10cnVl.webp)

# 📊 FRED Scraper

> 🚀 **Collect economic data from the Federal Reserve (FRED) in minutes.** Search by keyword or category. Filter by frequency, units, and seasonal adjustment. Export time series with observations. No coding, no FRED API key required.

> 🕒 **Last updated:** 2026-04-23 · **📊 20+ fields** per series · **🔍 6 filters** · **📈 Time series observations** · **🚫 No auth** required

The **FRED Scraper** collects economic data series from the Federal Reserve Economic Data (FRED) database, returning **20+ fields per series**: series ID, title, frequency, units, seasonal adjustment, observation start/end dates, popularity, and optionally full time series observations (date + value pairs). Runs support up to 1,000,000 series on a paid plan.

FRED hosts over 800,000 economic time series from 100+ sources. The Actor supports keyword search with category, frequency, units, seasonal adjustment, and sort filters.

| 🎯 Target Audience | 💡 Primary Use Cases |
| --- | --- |
| Economists, data scientists, financial analysts, policy researchers, journalists, BI teams | Economic research, financial modeling, trend analysis, policy research, data journalism |

---

## 📋 What the FRED Scraper does

Keyword search with 6 filters:

- 🔍 **Keyword search.** Free-text search across series titles and descriptions.
- 📂 **Category filter.** Browse by FRED category ID.
- 📅 **Frequency filter.** Daily, weekly, monthly, quarterly, annual.
- 📊 **Units filter.** Levels, change, percent change, etc.
- 🌡️ **Seasonal adjustment.** Seasonally adjusted or not.
- 📈 **Observations toggle.** Optionally fetch full time series data points.

Each series record includes ID, title, frequency, units, seasonal adjustment, observation dates, popularity, and (when enabled) array of date-value observation pairs.

> 💡 **Why it matters:** downloading FRED data manually means clicking through the website series by series. This Actor exports structured economic data at scale, ready for your financial models, research databases, or BI dashboards.

---

## 🎬 Full Demo

*🚧 Coming soon: a 3-minute walkthrough showing how to go from sign-up to a downloaded dataset.*

---

## ⚙️ Input

| Input | Type | Default | Behavior |
| --- | --- | --- | --- |
| `maxItems` | integer | `10` | Max series. Free: limited. Paid: up to 1,000,000. |
| `searchText` | string | `""` | Keyword search across series. |
| `categoryId` | string | `""` | FRED category ID. |
| `frequency` | string | `""` | Daily, weekly, monthly, quarterly, annual. |
| `units` | string | `""` | Levels, change, percent change. |
| `seasonalAdjustment` | string | `""` | Seasonally adjusted or not. |
| `includeObservations` | boolean | `false` | Fetch full time series observations. |
| `sortOrder` | string | `""` | Sort by popularity, title, or date. |

**Example: GDP data with observations.**

```
{
    "searchText": "GDP",
    "frequency": "quarterly",
    "includeObservations": true,
    "maxItems": 10
}
```

**Example: monthly unemployment rate series.**

```
{
    "searchText": "unemployment rate",
    "frequency": "monthly",
    "seasonalAdjustment": "sa",
    "maxItems": 20
}
```

> ⚠️ **Good to Know:** FRED is maintained by the Federal Reserve Bank of St. Louis and hosts data from 100+ government and international sources. Enabling `includeObservations` adds full time series data but increases processing time.

---

## 📊 Output

Each series record contains **20+ fields**. Download the dataset as CSV, Excel, JSON, or XML.

### 🧾 Schema

| Field | Type | Example |
| --- | --- | --- |
| 🆔 `seriesId` | string | `"GDP"` |
| 📝 `title` | string | `"Gross Domestic Product"` |
| 📅 `frequency` | string | `"Quarterly"` |
| 📊 `units` | string | `"Billions of Dollars"` |
| 🌡️ `seasonalAdjustment` | string | `"Seasonally Adjusted Annual Rate"` |
| 📅 `observationStart` | string | `"1947-01-01"` |
| 📅 `observationEnd` | string | `"2026-01-01"` |
| ⭐ `popularity` | number | `95` |
| 📝 `notes` | string | `"BEA Account Code: A191RC"` |
| 📈 `observations` | array | null | `[{ "date": "2025-10-01", "value": 28900.5 }]` |
| 🔗 `fredUrl` | string | `"https://fred.stlouisfed.org/series/GDP"` |
| 🕒 `scrapedAt` | ISO 8601 | `"2026-04-16T00:00:00.000Z"` |

### 📦 Sample records

 
 
 

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 📊 | **800,000+ series.** Full FRED database from 100+ sources. |
| 🔍 | **6 filters.** Keyword, category, frequency, units, seasonal adjustment, sort. |
| 📈 | **Time series observations.** Optional full date-value pairs per series. |
| 📅 | **Frequency control.** Daily, weekly, monthly, quarterly, annual. |
| ⭐ | **Popularity ranking.** Sort by how popular each series is on FRED. |
| ⚡ | **Scalable.** From single series lookups to full category sweeps. |
| 🚫 | **No authentication.** No FRED API key needed. |

> 📊 FRED is the most widely used source of economic data in the world. Structured access powers every financial model, policy analysis, and economic research workflow.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Observations | Setup |
| --- | --- | --- | --- | --- | --- |
| **⭐ FRED Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full FRED | **Live per run** | Optional per series | ⚡ 2 min |
| FRED API (direct) | Free with rate limits | Full | Real-time | Yes | ⏳ Hours (API key + client) |
| Manual FRED website | Free | One series at a time | Manual | Manual CSV export | 🕒 Hours |
| Paid economic data platforms | $500-50,000/year | Multi-source | Varies | Yes | 🐢 Weeks |

Pick this Actor when you want FRED data on demand, with category and frequency filters, without writing API client code.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the FRED Scraper page on the Apify Store.
3. 🎯 **Set input.** Enter a keyword, pick frequency and units, toggle observations.
4. 🚀 **Run it.** Click **Start** and let the Actor collect your data.
5. 📥 **Download.** Grab your results in the **Dataset** tab as CSV, Excel, JSON, or XML.

> ⏱️ Total time from signup to downloaded dataset: **3-5 minutes.** No coding required.

---

## 💼 Business use cases

| ### 📊 Financial Modeling     - Pull GDP, CPI, and interest rate series - Build macro indicator dashboards - Track Fed policy metrics in real time - Power quantitative models with fresh data | ### 📈 Economic Research     - Analyze employment trends over decades - Compare regional economic indicators - Study monetary policy impact - Build longitudinal datasets |
| --- | --- |
| ### 📰 Data Journalism     - Track inflation and cost-of-living metrics - Visualize housing market trends - Report on labor market changes - Build interactive economic charts | ### 🏢 Business Intelligence     - Monitor consumer confidence and spending - Track industry-specific indicators - Build automated economic briefings - Feed dashboards with fresh macro data |

---

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20FRED%20Economic%20Data%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20FRED%20Economic%20Data%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20FRED%20Economic%20Data%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20FRED%20Economic%20Data%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

## ❓ Frequently Asked Questions

### 💳 Do I need a paid Apify plan to run this actor?

No. You can start right now on the free Apify plan, which includes **$5 in free monthly credit**. That is enough to run this actor several times and explore the output before committing to anything. Paid plans unlock higher limits, more concurrent runs, and larger datasets. [Create a free Apify account here](https://console.apify.com/sign-up?fpr=vmoqkp) to get started.

### 🚨 What happens if my run fails or returns no results?

Failed runs are not charged. If the source site changes, proxies get rate-limited, or a specific input matches nothing, re-run the actor or open our [contact form](https://tally.so/r/BzdKgA) and we will investigate. You can also check the run log in the Apify console to see why the run stopped.

### 📏 How many items can I scrape per run?

Free users are limited to **10 items per run** so you can preview the output and confirm the actor works for your use case. Paid users can raise `maxItems` up to **1,000,000** per run. [Upgrade here](https://console.apify.com/sign-up?fpr=vmoqkp) if you need full scale.

### 🕒 How fresh is the data?

Every run fetches live data at the moment of execution. There is no cache or delay: the records you get reflect what the source returned at that moment. Schedule the actor to maintain a rolling snapshot of the data you need.

### 🧑‍💻 Can I call this actor from my own code?

Yes. Apify exposes every actor as a REST endpoint and ships first-class SDKs for [Node.js](https://docs.apify.com/sdk/js) and [Python](https://docs.apify.com/sdk/python). You can start a run, read the dataset, and handle webhooks from your own app in a few lines. All you need is your Apify API token.

### 📤 How do I export the data?

Every Apify dataset can be downloaded in one click from the console as CSV, JSON, JSONL, Excel, HTML, XML, or RSS. You can also pull results programmatically via the [Apify API](https://docs.apify.com/api/v2) or stream them into BigQuery, S3, and other destinations through built-in integrations.

### 📅 Can I schedule the actor to run automatically?

Yes. Use the Apify scheduler to run the actor on any cadence, from hourly to monthly. Results are saved to your dataset and can be delivered to webhooks, email, Slack, cloud storage, or automation tools such as Zapier and Make.

---

## 🔌 Automating FRED Scraper

Control the scraper programmatically for scheduled runs and pipeline integrations:

- 🟢 **Node.js.** Install the `apify-client` NPM package.
- 🐍 **Python.** Use the `apify-client` PyPI package.
- 📚 See the [Apify API documentation](https://docs.apify.com/api/v2) for full details.

The [Apify Schedules feature](https://docs.apify.com/platform/schedules) lets you trigger this Actor on any cron interval. Weekly pulls keep your economic data pipeline in sync.

## 🔌 Integrate with any app

FRED Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe economic data into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes. Push fresh economic data into your models, or alert your team in Slack.

---

## 🔗 Recommended Actors

- [**📊 USAspending Scraper**](https://apify.com/parseforge/usaspending-scraper) - Federal spending data
- [**📊 Indexmundi Scraper**](https://apify.com/parseforge/indexmundi-scraper) - Global economic indicators
- [**🏦 FDIC Bank Scraper**](https://apify.com/parseforge/fdic-bank-scraper) - Bank financial data
- [**🏦 FINRA BrokerCheck Scraper**](https://apify.com/parseforge/finra-brokercheck-scraper) - Broker regulatory data
- [**📋 GSA eLibrary Scraper**](https://apify.com/parseforge/gsa-elibrary-scraper) - Government contract data

> 💡 **Pro Tip:** browse the complete [ParseForge collection](https://apify.com/parseforge) for more financial and government data scrapers.

---

**🆘 Need Help?** [**Open our contact form**](https://tally.so/r/BzdKgA) to request a new scraper, propose a custom data project, or report an issue.

---

> **⚠️ Disclaimer:** this Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by the Federal Reserve Bank of St. Louis or the Federal Reserve System. All trademarks mentioned are the property of their respective owners. Only publicly available FRED data is collected.