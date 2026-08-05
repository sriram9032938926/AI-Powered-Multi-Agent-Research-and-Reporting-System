# 🧠AI-Powered-Multi-Agent-Research-and-Reporting-System

> **An AI-powered multi-agent research assistant that searches the web, reads trusted sources, writes structured reports, and reviews its own work—all in one seamless workflow.**

Instead of relying on a single prompt, this project breaks research into specialized AI agents. Each agent has one responsibility, making the overall research process more reliable, organized, and easier to extend.

Simply enter a research topic, and the system will automatically:

- 🔍 Search the web for relevant information
- 📖 Read and summarize the most useful source
- 📝 Generate a structured research report
- ✅ Critique the report and provide quality feedback

The entire pipeline is built using **LangChain**, **Groq (gpt-oss-20b)**, **Tavily Search API**, and **BeautifulSoup**.

---

## ✨ Features

- 🌐 Searches the web using Tavily Search API
- 📚 Reads and extracts meaningful content from webpages
- 🤖 Multi-agent architecture with specialized AI agents
- 📝 Generates well-structured research reports
- ⭐ Reviews and scores its own output
- 🚫 Avoids hallucinations by using only retrieved information
- 🔄 Modular architecture that is easy to extend

---

## 🏗️ How It Works

The project follows a simple research pipeline where every agent performs one specific task before handing its output to the next agent.

### Workflow

1. **Search Agent**
   - Searches the web using Tavily.
   - Returns the most relevant search results with titles, URLs, and snippets.

2. **Reader Agent**
   - Opens the most relevant webpage.
   - Cleans unnecessary HTML elements.
   - Extracts readable text.

3. **Writer Agent**
   - Uses both search results and extracted content.
   - Produces a structured research report containing:
     - Introduction
     - Key Findings
     - Conclusion
     - Sources

4. **Critic Agent**
   - Reviews the generated report.
   - Assigns a quality score.
   - Highlights strengths.
   - Suggests improvements.

---

## 🔄 Pipeline Flow

Instead of displaying a Mermaid diagram directly inside the README, you can view the workflow here:

📌 **Pipeline Diagram**

[https://www.mermaidchart.com/raw/7d7fef73-2a43-4f3b-b89c-0b56d7fcd001](https://1drv.ms/i/c/4a12536286d55a76/IQD7Nt2MTz6ZSaob8ZqUOFXiAUVmJNBIzGu0G_bd-kXy6mY?e=fTpY0p)

*(Replace the link above with your own MermaidChart or GitHub-hosted diagram if needed.)*

---

## 📂 Project Structure

```text
AI-Research-Pipeline/
│
├── agents.py          # Defines all AI agents and chains
├── pipeline.py        # Runs the complete research workflow
├── tools.py           # Tavily search and webpage scraping tools
├── .env               # API Keys (ignored by Git)
├── requirements.txt
└── README.md
```

---

## 🧩 Project Components

### 📌 tools.py

Contains the helper functions used throughout the pipeline.

**web_search(query)**

- Searches the web using Tavily.
- Returns the top search results with titles, URLs, and summaries.

**scrape_url(url)**

- Reads webpage content.
- Removes unnecessary HTML elements.
- Extracts clean text for the AI to process.
- Gracefully handles failed requests.

---

### 🤖 agents.py

This file contains the AI agents responsible for different stages of the research process.

#### Search Agent

Searches the web and gathers relevant information about the user's topic.

#### Reader Agent

Reads and summarizes the selected webpage instead of returning raw HTML.

#### Writer Chain

Combines the search results and webpage content to generate a structured research report.

#### Critic Chain

Evaluates the generated report, provides a quality score, and suggests improvements.

---

### 🚀 pipeline.py

This file orchestrates the complete research workflow.

The execution order is:

```
Search
   ↓
Read
   ↓
Write
   ↓
Review
```

Each stage receives the output from the previous stage, creating a smooth end-to-end research pipeline.

---

## 🚀 Future Improvements

Some possible enhancements for the project include:

- Support multiple webpages instead of a single source.
- Add retry logic for failed webpage requests.
- Automatically rewrite reports using critic feedback.
- Export reports as PDF.
- Store previous research sessions.

---

## 🛠️ Tech Stack

- Python
- LangChain
- Groq API
- Tavily Search API
- BeautifulSoup
- Requests
- Rich
- python-dotenv

---
