# 🚀 N8N Workflow - Bitcoin Price Chart Tracker (Visual Analysis & Alerts)

This project integrates **N8N**, **CoinMarketCap**, **OpenAI (Vision API)**, **Redis**, and **Evolution API (WhatsApp)** to fetch, analyze, and track Bitcoin price movements and chart support/resistance lines. The workflow follows a structured approach, starting with **scheduled triggers**, followed by **live web scraping and chart download**, **image processing using GPT-4o-Mini**, and finally **state storage in Redis and automated alerts on WhatsApp**.

![alt text](Project/full_project.png)

---

## 📌 1️⃣ Workflow Overview

### **Step 1: Data Ingestion (Triggers)**
- **Schedule Triggers**:
  - **Regular Check**: Executes every 5 minutes to fetch the latest market stats.
  - **High-Frequency Check**: Executes every 90 seconds (1.5 minutes) for active tracking.
  - **Daily Reports**: Triggers at specific intervals (08:00, 12:00, 20:00) to send regular updates.
- **Switch Router (Command Trigger)**: Listens for incoming commands checking keywords like "Bitcoin", "LR" (Resistance Line), or "LS" (Support Line).

### **Step 2: Price Fetching & Vision AI Chart Analysis**
- **Web Scraping**:
  - Scrapes CoinMarketCap directly using **HTTP Request** nodes.
  - Parses raw HTML via the **HTML Extraction** node to isolate the current BTC market price.
- **Vision Chart Analysis**:
  - Downloads the latest price chart image.
  - Leverages **OpenAI GPT-4o-Mini** (via LangChain's OpenAi node) with customized prompts to query the image visually.
  - Automatically disregards EMA 09 and EMA 72 lines to read the pure Bitcoin price level.

### **Step 3: State Storage & Memory**
- **Redis Integration**:
  - Uses Redis to save and track key indicators such as Support Lines (`MemoryLS`) and Resistance Lines (`MemoryLR`).
  - Clears or updates LR limit benchmarks (`btc_lr_max`) using active conditional switches.
  - Maintains touch-counters (how many times support/resistance limits were tested in a single day).

### **Step 4: Chat Notifications & Alerts**
- **WhatsApp Dispatch (Evolution API)**:
  - Formats rich text messages detailing the current price, normalized range intervals, resistance lines, and support touch frequencies.
  - Packages and sends processed chart media file binary contents alongside the formatted messages.

---

## 🔑 2️⃣ Authentication Requirements

To operate, the workflow requires credentials for multiple services:

1️ - **OpenAI API Key** → Configured for LangChain LLM Vision processing (`gpt-4o-mini`).  
2️ - **Redis Database Server** → Connection settings to store active LS/LR lists and counters.  
3️ - **Evolution API Connection** → API keys and Instance parameters configured for WhatsApp media and text delivery.  

Each service requires API keys or credential configurations configured directly within N8N.

---

## Database Structure in Redis

The cache schema is designed using key-value and list structures in Redis to track limits and session states:

| Key Name         | Type                   | Description                                               |
|------------------|------------------------|------------------------------------------------------------|
| `btc_lr_max`     | LIST / string          | Stores values representing the current Resistance Line (LR).|
| `MemoryLS`       | LIST                   | Stores active Support Line (LS) values.                     |
| `MemoryLR`       | LIST                   | Stores active Resistance Line (LR) values.                  |
| `Memory Counter` | Counter / integer      | Number of times the support line was touched within the day.|

**Notes:** Status tracking and hourly operations dynamically update these values. Checks are performed using JavaScript Code nodes to handle default values if memory states are detected as null.

**Why use Redis Cache Store?**
- **Low latency** → Allows instant state reads/writes without slowing down the active cron cycles.
- **Simple key-value access** → Prevents overhead of managing complex relationship tables for simple numeric thresholds.

---

## 🔄 4️⃣ N8N Workflow Step-by-Step

### 📂 Step 1: Triggering Price Cycles
- **Schedule Triggers**: Monitors the market regularly (5m / 90s interval) or runs daily reports (8h, 12h, 20h).
- **Data Handler Dispatch**: Sets client metadata, remote JIDs, server APIs, and interval values (`1D`, `1W`, `1h`, etc.) requested by the user.

**Nodes Involved**:
- `Trigger (5 minutes)`
- `Trigger (1,5 minutes)`
- `Trigger (8,12,20)`
- `Data Handler 1` / `Data Handler 2`

---

### 📂 Step 2: Fetching Market Prices and Visual Charts
- **Market Price Extraction**:
  - Hits CoinMarketCap endpoints.
  - Filters specific CSS selectors like `#section-coin-overview` to extract the BTC value.
- **Image Processing**:
  - Resolves standard charts and downloads them as binary buffers.
  - Passes base64 payload to OpenAI's GPT models alongside the visual prompt.

**Nodes Involved**:
- `Get Price` / `Get Price1` (HTTP request to CoinMarketCap)
- `Filter` / `Filter1` (HTML parser)
- `Download Chart` / `Download Chart1` (HTTP request for visual chart)
- `Analyze Image` / `Analyze Image1` (OpenAI model visual query)

---

### 📂 Step 3: Caching Limits and Parsing States
- **Range & Format Optimization**:
  - Normalizes requested chart intervals (e.g., lowercase "1m" to uppercase "1M" or default to "1D").
  - Strips visual dollar signs, commas, and dots from price strings.
- **Redis Memory Verification**:
  - Checks if cached limits are null, substituting defaults.
  - Stores new thresholds dynamically in Redis or deletes obsolete boundaries.

**Nodes Involved**:
- `Range` / `Range1` (JavaScript normalizer script)
- `Extract1` / `Set Price BTC` (Regex price parser)
- `Check Memory Null` / `Confirm Memory2` (Cache validation code)
- `Storage New LR` / `Clear LR` (Redis client execution)

---

### 📂 Step 4: Dispatching Alerts & WhatsApp Updates
- **Document Extractors**: Converts downloaded files back into properly typed biological buffers to format binary payloads.
- **Evolution Messenger**: Delivers the text and media directly to user chat groups or individuals.

**Nodes Involved**:
- `Extract from File` / `Extract from File1` (Binary mapping)
- `Send Image` / `Send Image1` (WhatsApp attachment execution)
- `Send Message` (WhatsApp direct API call)

---

## 🚧 5️⃣ Challenges Faced

1 - **Multi-Service Authentication**  
  - Configuring integration parameters and apikeys for WhatsApp, Redis, and OpenAI required secure, centralized management.  

2️ - **Extracting Financial Data Instead of Storing Full Emails**  
   - Parsing real-time assets from web-pages required resilient CSS selectors that would not easily break during source CSS modifications.  

3️ - **Optimizing Semantic Search**  
   - Fine-tuning vision triggers to inspect raw chart layouts while ignoring specific technical lines such as EMA 09 and EMA 72 coordinates.  

4️ - **Error Handling & Logging**  
   - Directing custom alerts about scraping failures or API rate limits using global error traps.  

5 - **Limited Knowledge of JavaScript**  
  - Implementing custom JavaScript functions in N8N was a challenge due to a lack of experience with the language.  
  - Debugging scripts and handling data transformations required additional learning.  
  - Using JavaScript in Function Nodes for tasks like data extraction, error handling, and API requests added complexity for someone unfamiliar with the language.  

## ✅ 6️⃣ Conclusion

This N8N workflow **automates real-time Bitcoin pricing tracking**, integrates stateful resistance/support caching, and delivers automated visual and text-based updates using **OpenAI, Redis, and WhatsApp (Evolution API)**.

**Future Improvements**  
- Improve chart analysis using **context-aware technical analysis prompts**.  
- Optimize **alert timing** based on trend acceleration and RSI values.  
- Implement **automated trade execution hooks** based on broken support/resistance thresholds.  
