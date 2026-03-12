# 🚀 Alpha Engine - Investment Idea Generation & Tracking System

This Google Colab notebook comprises a multi-module investment 'Alpha Engine' designed to identify high-potential stocks, analyze them qualitatively, track their performance, and generate actionable insights. It leverages financial APIs (yfinance, NewsAPI), Google Sheets for data management, and Google's Gemini AI for advanced qualitative analysis.

## How to Use

1.  **Open the Colab Notebook:** Ensure you are signed into your Google account.
2.  **Connect to Google Drive:** Colab will prompt you to connect to Google Drive. This is necessary for Google Sheet integration.
3.  **Configure API Keys:** Some modules require API keys. Please add them to Colab's Secrets Manager (the 🔑 icon on the left sidebar) with the specified names:
    *   `GEMINI_API_KEY`
    *   `SERPAPI_KEY`
    *   `NEWS_API_KEY` (though it can also be entered directly in Module 3)
4.  **Enter Your Google Sheet ID:** For each module, you will need to provide your Google Sheet ID where the data will be stored and retrieved. The ID is the long string in your Google Sheet's URL between `/d/` and `/edit`.
5.  **Run Modules Sequentially:** The modules are designed to be run in order (Module 1 -> Module 2 -> Module 2.5 -> Module 3 -> Module 4 -> Module 5 -> Module 6 -> Module 7). Click the 'Play' button next to each module's title to execute it.

## Modules Overview

---

### 🚀 Module 1: The Macro Filter (v2)

*   **Purpose:** Filters a broad universe of US-listed stocks based on market cap, liquidity, and industry focus to identify potential candidates. It supports two modes: "10x Compounder" (small/mid-cap growth) and "Sleeping Giant" (established large-caps).
*   **Configuration:**
    *   `RUN_MODE`: Select between "10x Compounder" or "Sleeping Giant".
    *   `SHEET_ID`: Your Google Sheet ID.
    *   `OUTPUT_TAB_NAME`: Name of the tab where filtered stocks will be saved (default: `Filtered_Universe`).
    *   `MARKET_CAP_MIN_B`, `MARKET_CAP_MAX_B`, `MIN_AVG_DOLLAR_VOLUME_M` (for "10x Compounder" mode).
*   **Inputs:** None (fetches all US tickers).
*   **Outputs:** A tab named `Filtered_Universe` in your Google Sheet with `Ticker`, `Market Cap`, `Avg Dollar Volume`, `Sector`, and `Industry` of qualifying stocks.

---

### 🚀 Module 2: The Triple Scorer (SIQ + CAN SLIM + GARP)

*   **Purpose:** Calculates comprehensive scores for each filtered stock based on Quality (SIQ), Momentum (CAN SLIM), and Value (GARP) principles. It fetches detailed financial data from `yfinance`.
*   **Configuration:**
    *   `SHEET_ID`: Your Google Sheet ID.
    *   `INPUT_TAB_NAME`: Tab name from which to read tickers (default: `Filtered_Universe`).
    *   `OUTPUT_TAB_NAME`: Name of the tab for score results (default: `Triple_Scores`).
*   **Inputs:** Tickers from the `Filtered_Universe` tab.
*   **Outputs:** A tab named `Triple_Scores` containing detailed SIQ, CAN SLIM, GARP, and Combined scores, along with key financial metrics for each stock.

---

### 🚀 Module 2.5: The Moat & Management Check (Direct SEC, Throttled & Compliant)

*   **Purpose:** Analyzes the latest 10-K (annual report) filings from the SEC for the top-ranked stocks to assess their competitive moat and management quality using Gemini AI. It includes compliant SEC data fetching.
*   **Configuration:**
    *   `SHEET_ID`: Your Google Sheet ID.
    *   `USER_AGENT`: **CRITICAL!** Must be a real name and email for SEC compliance (e.g., `"John Doe john.doe@example.com"`).
    *   `INPUT_TAB_NAME`: Tab name from which to read top-ranked stocks (default: `Triple_Scores`).
    *   `OUTPUT_TAB_NAME`: Name of the tab for AI analysis results (default: `Moat_And_Management`).
    *   `TOP_N_STOCKS_TO_ANALYZE`: Number of top stocks to analyze.
*   **Dependencies:** `GEMINI_API_KEY` in Colab Secrets.
*   **Inputs:** Top N stocks from the `Triple_Scores` tab.
*   **Outputs:** A tab named `Moat_And_Management` with an AI-generated summary of the company's business model, moat, and biggest risk from its 10-K.

---

### 🚀 Module 3: The Catalyst Tracker

*   **Purpose:** Scans recent news for top stocks to identify potential near-term catalysts (e.g., FDA decisions, earnings guidance, product launches) using the NewsAPI.
*   **Configuration:**
    *   `SHEET_ID`: Your Google Sheet ID.
    *   `INPUT_TAB_NAME`: Tab name from which to read top-ranked stocks (default: `Dual_Scores`). *Note: The code currently looks for `Dual_Scores` but should ideally use `Triple_Scores` output from M2.5. Please ensure your `Triple_Scores` tab exists and has Ticker and Company Name.*
    *   `OUTPUT_TAB_NAME`: Name of the tab for catalyst watchlist (default: `Catalyst_Watchlist`).
    *   `NEWS_API_KEY`: Your NewsAPI.org key (can be provided directly or from Colab Secrets if renamed to `NEWS_API_KEY`).
    *   `TOP_N_STOCKS_TO_SCAN`: Number of top stocks to scan for catalysts.
    *   `CATALYST_KEYWORDS`: Comma-separated keywords to search for in news headlines.
*   **Dependencies:** `NEWS_API_KEY`.
*   **Inputs:** Top N stocks from the specified input tab (e.g., `Triple_Scores` or `Moat_And_Management`).
*   **Outputs:** A tab named `Catalyst_Watchlist` with details of identified news catalysts for relevant stocks.

---

### 🚀 Module 4: The Scuttlebutt Engine

*   **Purpose:** Performs web searches using SerpApi for top stocks to gather online sentiment and discussions (e.g., Reddit, forums, product reviews) and summarizes them using Gemini AI.
*   **Configuration:**
    *   `SHEET_ID`: Your Google Sheet ID.
    *   `INPUT_TAB_NAME`: Tab name from which to read top-ranked stocks (default: `Moat_And_Management`).
    *   `OUTPUT_TAB_NAME`: Name of the tab for scuttlebutt analysis results (default: `Scuttlebutt_Analysis`).
    *   `TOP_N_STOCKS_TO_SCAN`: Number of top stocks to perform scuttlebutt analysis on.
*   **Dependencies:** `GEMINI_API_KEY` and `SERPAPI_KEY` in Colab Secrets.
*   **Inputs:** Top N stocks from the `Moat_And_Management` tab.
*   **Outputs:** A tab named `Scuttlebutt_Analysis` with an AI-generated summary of online sentiment (positive/negative themes, overall vibe).

---

### 🚀 Module 5: The Final Briefing

*   **Purpose:** Synthesizes all collected data (scores, 10-K analysis, catalysts, scuttlebutt) for the top N stocks into a comprehensive, AI-generated investment brief, structured with a bull case, bear case, and actionable plan.
*   **Configuration:**
    *   `SHEET_ID`: Your Google Sheet ID.
    *   `TOP_N_STOCKS_TO_BRIEF`: Number of top stocks to create final briefs for.
*   **Dependencies:** `GEMINI_API_KEY` in Colab Secrets.
*   **Inputs:** Data merged from `Dual_Scores` (or `Triple_Scores`), `Moat_And_Management`, `Catalyst_Watchlist`, and `Scuttlebutt_Analysis` tabs.
*   **Outputs:** A tab named `Final_Briefing` with a detailed AI-generated investment brief for each of the top stocks.

---

### 🚀 Module 6: The Daily Idea Tracker

*   **Purpose:** Tracks the performance of the finalized ideas from Module 5. It fetches current prices, calculates technical indicators (e.g., price vs. 50-day MA), measures outperformance against a benchmark (SPY), and forecasts a target 10x date based on growth metrics.
*   **Configuration:**
    *   `SHEET_ID`: Your Google Sheet ID.
    *   `INPUT_TAB_NAME`: Tab name from which to read finalized ideas (default: `Final_Briefing`).
    *   `SCORES_TAB_NAME`: Tab name containing the original scoring data (default: `Dual_Scores`). *Note: The code refers to `Dual_Scores` but the earlier modules create `Triple_Scores`. Please adjust if necessary.*
    *   `OUTPUT_TAB_NAME`: Name of the tab for daily tracking results (default: `Daily_Tracker`).
    *   `BENCHMARK_TICKER`: The ticker symbol for the benchmark (default: `SPY`).
*   **Inputs:** Tickers from `Final_Briefing` and relevant scoring data from `Dual_Scores` (or `Triple_Scores`).
*   **Outputs:** A tab named `Daily_Tracker` with current prices, performance metrics, and a forecasted 10x date for each tracked stock.

---

### 🚀 Module 7: The Investor's Briefing

*   **Purpose:** Generates a professional, structured investor briefing document for the absolute top N stocks, synthesizing all quantitative and qualitative data into a coherent, one-page report. This module offers a more refined and comprehensive output than Module 5.
*   **Configuration:**
    *   `SHEET_ID`: Your Google Sheet ID.
    *   `TOP_N_STOCKS_TO_BRIEF`: Number of top stocks to create investor briefings for.
*   **Dependencies:** `GEMINI_API_KEY` in Colab Secrets.
*   **Inputs:** Data from `Triple_Scores`, `Moat_And_Management`, `Catalyst_Watchlist`, `Scuttlebutt_Analysis`, and `Daily_Tracker` tabs.
*   **Outputs:** A tab named `Investor_Briefing` with highly structured, AI-generated reports including a "Lens Table", "One-Page Thesis", "Probability Sketch", and "Takeaway & Action Framework" for each top stock.

## Troubleshooting

*   **API Key Errors:** Ensure `GEMINI_API_KEY`, `SERPAPI_KEY`, and `NEWS_API_KEY` are correctly stored in Colab Secrets.
*   **Google Sheet Errors:** Double-check your `SHEET_ID` and ensure the notebook's service account has edit access to your Google Sheet.
*   **`WorksheetNotFound`:** Verify that the `INPUT_TAB_NAME` for each module correctly corresponds to an existing tab in your Google Sheet, or that previous modules have run successfully to create them.
*   **Rate Limits:** The notebook includes pauses (`time.sleep`) to respect API rate limits, but excessive usage or concurrent runs may still trigger them.
*   **YFinance Data Issues:** YFinance can occasionally be unreliable or have missing data for certain tickers. The code attempts to handle these gracefully.

This Alpha Engine provides a powerful framework for systematic investment research. Enjoy your journey to finding alpha!
