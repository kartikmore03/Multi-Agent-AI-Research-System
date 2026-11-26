# Multi-Agent Research System

An agentic AI system that researches any topic on its own. Give it a topic and a team of specialised agents searches the live web, reads the best source in depth, writes a structured report, and then critiques that report like a senior reviewer. Everything runs through a Streamlit interface.

## How it works

![Architecture diagram](docs/architecture.png)

The pipeline has four stages that share one state dictionary:

| #   | Stage            | Built with                                         | What it does                                                                                                                  |
| --- | ---------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Search Agent** | `create_agent` + `web_search` tool (Tavily API)    | Finds recent, relevant sources for the topic and saves them to `state["search_results"]`.                                     |
| 2   | **Reader Agent** | `create_agent` + `scrape_url` tool (BeautifulSoup) | Picks the most relevant URL from the search results and scrapes it for deeper content, saved to `state["scraped_content"]`.   |
| 3   | **Writer chain** | LangChain LCEL (`prompt \| LLM \| parser`)         | Combines the search results and scraped content into a structured report: introduction, key findings, conclusion and sources. |
| 4   | **Critic chain** | LangChain LCEL (`prompt \| LLM \| parser`)         | Reviews the finished report and returns a score out of 10, strengths, areas to improve and a one-line verdict.                |

The agents decide for themselves when to call their tools, while the writer and critic are fixed prompt chains.

## Features

- Four-stage multi-agent pipeline built on LangChain
- Live web search and page scraping
- Streamlit UI with a progress tracker for each stage
- Report, critic review, raw search results and scraped content in separate tabs
- Download the report as Markdown

## Tech stack

- **Python**
- **LangChain** (`create_agent`, LCEL chains)
- **Streamlit** for the UI
- **Tavily API** for web search
- **BeautifulSoup** for scraping
- **An LLM provider** of your choice,

## Project structure

```
.
├── app.py              # Streamlit user interface
├── pipeline.py         # Runs the 4-stage research pipeline (also usable from the terminal)
├── agents.py           # Model setup, agents and chains
├── tools.py            # web_search and scrape_url tools
├── requirements.txt
├── docs/
│   └── architecture.jpg
└── README.md
```

## Getting started

### 1. Clone and install

```bash
git clone
cd REPO
uv venv
uv pip install -r requirements.txt
```

(With plain pip: `python -m venv .venv`, activate it, then `pip install -r requirements.txt`.)

### 2. Add your keys

Create a `.env` file in the project root with the key for the search tool and for the LLM provider you use in `agents.py`:

```
TAVILY_API_KEY=your-tavily-key
OPENAI_API_KEY=your-llm-key        # or GOOGLE_API_KEY, GROQ_API_KEY, MISTRAL_API_KEY, depending on your provider
```

### 3. Run the app

```bash
uv run streamlit run app.py
```

### Or run it in the terminal

```bash
uv run python pipeline.py
```

## Design decisions

- **Agents for open-ended steps, chains for fixed ones.** Searching and scraping need the model to decide which tool to call and with what input, so they use `create_agent`. Writing and reviewing are predictable prompt-in, text-out steps, so they use simple LCEL chains.
- **Shared state between stages.** Each stage saves its output to a state dictionary, and later stages read from it. The writer uses both the search results and the scraped content.
- **Secrets stay out of the repo.** API keys are loaded from a `.env` file, which is git-ignored.

## Limitations and next steps

- Free API tiers have strict rate limits, so a run can fail with a 429 error. Waiting a minute or using a paid key resolves it.
- The reader agent scrapes a single page, so some reports may lean on one source.
- The critic is an LLM judging an LLM, so scores are a rough guide rather than a measured quality score.
- Possible improvements: retries with backoff, limits on tool output size, scraping several sources in parallel, caching results, streaming the report as it is written, tracing with LangSmith, and automated evaluation of report quality.
