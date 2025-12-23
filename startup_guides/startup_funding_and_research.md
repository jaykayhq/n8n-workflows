# Startup Guide: Finding Funding & Researching Competitors

As a startup company building a new product (like a Habit Tracker app), one of your biggest challenges is finding funding and understanding the market. This repository contains powerful workflows that can act as your "Money Search" tools.

This guide explains how to use two specific workflows to:
1.  **Find free money (Grants)** for your startup.
2.  **Find investors and analyze competitors** (who is funding them and how much).

---

## 1. The "Make Money Search" (Grant Fetching)

**Workflow:** `0659_Splitout_Schedule_Create_Scheduled.json`
**Name:** Fetch Latest AI Grants, Ignore Those Already Seen

This workflow is essentially a "Money Search" engine. It automatically monitors `grants.gov` for new grant opportunities (specifically for AI, but adaptable) and alerts you.

### How it works:
1.  **Search:** It hits the `grants.gov` API daily to search for new grants.
2.  **Filter:** It uses a "Remove Duplicates" node to ensure you only see *new* opportunities.
3.  **Analyze:** It uses OpenAI (GPT) to read the grant synopsis and eligibility criteria.
4.  **Qualify:** It checks if *your* company (based on details you provide in the system prompt) is eligible.
5.  **Alert:** It saves promising grants to an Airtable database and emails you a daily digest.

### How to use it for your Startup:
1.  **Import:** Import the workflow into your n8n instance.
2.  **Configure:**
    *   **OpenAI Credential:** Add your API key.
    *   **Airtable:** Copy the provided template base and connect it.
    *   **Company Details:** Update the "Eligibility Factors" node with your startup's details (location, size, focus).
3.  **Run:** Let it run daily. You will receive a list of grants you can apply for—potential "free money" to build your habit tracker.

### Adapting for "Habit Tracker" Features:
You can use the *logic* of this workflow to build features *inside* your habit tracker app.
*   **Example:** If your app tracks "Financial Habits", you could build a similar workflow that searches for "High Interest Savings Accounts" or "Coupons" and alerts your users.
*   **Mechanism:** Scheduled Trigger -> HTTP Request (Search) -> AI Analysis -> Notification.

---

## 2. The "Company Researcher" (Finding Investors)

**Workflow:** `0547_Wait_Splitout_Create_Webhook.json`
**Name:** Company Researcher

This workflow helps you find where the money is going. It searches for companies and extracts detailed financial data, including **"Money Raised"**, **"Funding Status"**, and **"Investors"**.

### How it works:
1.  **Search:** It uses Exa.ai or SERP API to find company profiles on Crunchbase, Wellfound, and LinkedIn.
2.  **Scrape:** It scrapes these profiles to extract data.
3.  **Extract:** It uses AI to parse the unstructured text into clean JSON data (e.g., "Raised $5M from Sequoia").
4.  **Report:** It saves a detailed report to Notion.

### How to use it for your Startup:
1.  **Competitor Research:** Run this workflow on other "Habit Tracker" apps.
    *   See who invested in them.
    *   See how much "Money Raised" they have.
    *   *Action:* Contact those same investors. They are already interested in the space!
2.  **Investor Search:** Use it to research VC firms to prepare for your pitch.

---

## Summary for Building Your App

You asked how to use "one of these make money search" as part of building your app.

1.  **Use Workflow 0659** to find **Grants** to fund your development costs.
2.  **Use Workflow 0547** to find **Investors** who fund apps like yours.
3.  **Copy the Pattern:** Use the "Search -> AI Analyze -> Database" pattern to build advanced features in your Habit Tracker (e.g., "Find me a cheaper gym membership" or "Track my subscriptions").
