# Reactive AI Research Agent

An autonomous research agent built with **LangGraph**, **LangChain**, and **Groq**. This agent accepts a research topic, performs deep web research using **Tavily**, scrapes relevant content, and generates comprehensive reports in multiple formats (PDF, PPTX, DOCX, Markdown).

## Features

- **Autonomous Research**: Uses an iterative ReAct loop to find and process information.
- **Deep Web Search**: Integrates Tavily API for high-quality search results.
- **Intelligent Scraping**: Scrapes and analyzes website content for depth.
- **Multi-Format Reporting**: Generates reports in:
  - PDF
  - PowerPoint (PPTX)
  - Word (DOCX)
  - Markdown
- **Human-in-the-Loop (HITL)**: Allows user intervention to select the desired report format if not specified.

## Prerequisites

- Python 3.9+
- [Groq API Key](https://console.groq.com/)
- [Tavily API Key](https://tavily.com/)

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd Reactive_AI_Reseach_Agent
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
    *Note: If `requirements.txt` is missing, install the core packages manually:*
    ```bash
    pip install langgraph langchain-groq langchain-core tavily-python
    ```

3.  **Set up environment variables:**
    Copy the `.env.example` file to `.env`:
    ```bash
    cp .env.example .env
    ```
    Open `.env` and add your API keys:
    ```env
    GROQ_API_KEY=your_groq_api_key
    TAVILY_API_KEY=your_tavily_api_key
    ```

## Usage

1.  **Run the agent:**
    ```bash
    python main.py
    ```

2.  **Enter your research request:**
    The CLI will prompt you for a topic.
    > Example: "Research the latest advancements in Quantum Computing and send me a pdf"

3.  **Format Selection:**
    If the agent cannot determine the format from your prompt, it will pause and ask you to select one (pdf, ppt, doc, md).

4.  **View Reports:**
    Generated reports are saved in the `reports/` directory.

## Project Structure

- `main.py`: Entry point of the application.
- `graphs/`: Contains the LangGraph agent definition.
- `nodes/`: Individual nodes for research, reporting, etc.
- `tools/`: Custom tools for searching and scraping.
- `states/`: State definitions for the LangGraph.
- `prompts/`: System prompts for the LLM.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements.
