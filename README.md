# AI-Intelligence-Bot
An automated AI news collection and newsletter generation system using n8n and Google Gemini.
# AI Intelligence Bot 🤖

An automated AI-powered news collection and newsletter generation system built using **n8n, Google Gemini, RSS Feeds, and Google Docs**.

The system automatically collects AI-related news from multiple sources, analyzes the articles using Google Gemini, and generates a structured daily AI newsletter in Google Docs.

## 🎯 Project Objective

The goal of this project is to automate daily AI news research and make important AI developments easier to discover, understand, and follow.

Instead of manually visiting multiple websites, the system collects and summarizes relevant news in one organized document.

## ⚙️ Technologies Used

- **n8n** – Workflow automation
- **Google Gemini** – AI-powered news analysis and summarization
- **RSS Feeds** – Automated news collection
- **Google Docs API** – Newsletter storage and updates
- **Google Gemini API** – AI model integration

## 🏗️ Workflow Architecture

```text
Schedule Trigger (9:00 AM IST)
           |
           v
      RSS Feed 1
      RSS Feed 2
      RSS Feed 3
           |
           v
          Merge
           |
           v
        Aggregate
           |
           v
    Google Gemini (LLM)
           |
           v
    Generate AI Newsletter
           |
           v
      Google Docs
```

## ✨ Key Features

- Automated daily execution at 9:00 AM IST.
- Collects news from three AI-related RSS sources.
- Combines articles into a single dataset.
- Uses Google Gemini to analyze and summarize news.
- Generates a structured, beginner-friendly AI newsletter.
- Includes original article source links.
- Updates an existing Google Doc automatically.

## 📰 News Sources

1. [The Verge – Artificial Intelligence](https://www.theverge.com/rss/ai-artificial-intelligence/index.xml)
2. [OpenAI News](https://openai.com/news/rss.xml)
3. [Google Labs](https://blog.google/technology/google-labs/rss/)

## 📄 Daily Newsletter Structure

The generated report is designed to include:

1. Top 5 AI News
2. Trending AI Technologies
3. New AI Tools & Model Releases
4. AI Industry Updates
5. Today's AI Lesson
6. What to Watch Next

## 🔄 How It Works

1. The Schedule Trigger starts the workflow every day at 9:00 AM IST.
2. Three RSS nodes collect available AI news articles.
3. The Merge node combines articles from all sources.
4. The Aggregate node prepares the collected articles.
5. Google Gemini analyzes the articles and generates a newsletter.
6. The Google Docs node appends the report to the existing document.

## 🚀 Project Status

**Version:** 1.0

**Current Stage:** Initial workflow implementation and testing.

| Component | Status |
|---|---|
| RSS News Collection | Implemented |
| Merge & Aggregate | Implemented |
| Gemini Integration | Implemented |
| Newsletter Generation | Implemented |
| Google Docs Integration | Implemented |
| End-to-End Testing | Pending |
| Automated Daily Execution | Pending verification |

## 🔮 Future Improvements

- Improve AI news relevance and filtering.
- Add more reliable news sources.
- Improve Google Docs formatting.
- Avoid duplicate news articles.
- Add better error handling and execution monitoring.
- Explore a searchable AI news dashboard.

## 🔐 Security

API keys, OAuth credentials, access tokens, and private document identifiers must never be committed to this public repository.

## 👨‍💻 About This Project

This project is being built to explore workflow automation, AI integration, prompt engineering, and practical applications of Large Language Models (LLMs).

The objective is to learn by building a real-world automation system.

---

**Built with curiosity and a passion for AI.** 🚀
