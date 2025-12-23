# Groq Research Agent

This project is an AI-powered research assistant that leverages the Groq API and Tavily Search to research topics and generate reports in docx format. 

## Features

- **Automated Research**: Takes a topic input and performs deep research using Tavily.
- **Math Capabilities**: Includes a calculator for any numerical computation needed during research.
- **Fast Inference**: Powered by Groq for high-speed LLM responses.
- **Report Generation**: Automatically compiles findings into a `.docx` file.

## Prerequisites

- Python 3.8+
- [Groq API Key](https://console.groq.com/)
- [Tavily API Key](https://tavily.com/)

## Installation

1.  **Clone the repository:**
    ```bash
    git clone <your-repo-url>
    cd <your-repo-folder>
    ```

2.  **Create and activate a virtual environment:**

    *Windows:*
    ```bash
    python -m venv venv
    .\venv\Scripts\activate
    ```

    *Mac/Linux:*
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up environment variables:**
    - Copy `.env.example` to `.env`:
        ```bash
        cp .env.example .env
        # On Windows Command Prompt: copy .env.example .env
        ```
    - Open `.env` and add your API keys:
        ```
        GROQ_API_KEY=your_actual_api_key
        TAVILY_API_KEY=your_actual_api_key
        ```

## Usage

Run the main script to start the research agent:

```bash
python main.py
```

Follow the on-screen prompt to enter your research topic. The agent will process the request and save the final report as a `.docx` file in the project directory.

## Project Structure

- `main.py`: Entry point for the application.
- `config.py`: Configuration settings and environment variable loading.
- `workflows/research_flow.py`: Defines the LangGraph workflow.
- `requirements.txt`: Project dependencies.
