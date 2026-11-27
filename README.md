# 🔬 ResearchMind - Multi-Agent AI System

An advanced AI Research System built with LangChain, LangGraph, and Google Gemini API. It uses 4 specialized AI agents to autonomously research any topic, scrape data, and generate a detailed, structured report.

## 🔗 Live Demo
👉 **[Click here to try the Live App](https://researchmind01.streamlit.app/)**

## 🤖 The Agents (How it works)
1. **Search Agent:** Uses the Tavily API to find recent, reliable information and URLs from the web.
2. **Reader Agent:** Scrapes the top URLs using BeautifulSoup to extract deep, relevant text content.
3. **Writer Chain:** Analyzes the gathered research and drafts a comprehensive, structured report with an introduction, key findings, and conclusion.
4. **Critic Chain:** Reviews the final report, scores it out of 10, and provides constructive feedback on strengths and areas for improvement.

## 🛠️ Tech Stack
- **Language:** Python
- **Frontend:** Streamlit
- **AI Orchestration:** LangChain, LangGraph (Prebuilt ReAct Agents)
- **LLM Engine:** Google Gemini API
- **Tools & APIs:** Tavily Search API, BeautifulSoup (Web Scraping)

## 🚀 How to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/Chaudhary-Momna/Multi-Agent-Research-System.git
   cd Multi-Agent-Research-System
Install the required packages:
pip install -r requirements.txt


Create a .env file in the root directory and add your API keys:


    GOOGLE_API_KEY="your_gemini_api_key_here"
    TAVILY_API_KEY="your_tavily_api_key_here"
Run the application:

    streamlit run app.py
    
👨‍💻 Author
    Chaudhary Momna
    GitHub: @Chaudhary-Momna
