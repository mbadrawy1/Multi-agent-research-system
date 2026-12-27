# Multi-Agent Research System

Give it a topic and four stages turn it into a structured, sourced report: a search agent gathers recent results, a reader agent scrapes the most relevant page for depth, a writer drafts the report, and a critic reviews that draft and returns specific feedback.

## Pipeline

```
topic
  └─ search_agent   LangChain create_agent + Tavily search tool
       └─ reader_agent   create_agent + scraper tool (trafilatura, readability, BeautifulSoup fallback)
            └─ writer_chain   ChatPromptTemplate → Groq gpt-oss-120b → StrOutputParser
                 └─ critic_chain   reviews the draft, returns feedback
```

The writer is prompted to a fixed structure: Introduction, Key Findings (at least three, each explained), Conclusion, and Sources, every URL found in the research.

## Stack

- LangChain agents (`create_agent`), prompt chains and output parsers
- Groq `openai/gpt-oss-120b` at temperature 0
- Tavily search, trafilatura / readability-lxml / BeautifulSoup scraping
- Streamlit UI (`app.py`), plus a scripted CLI run (`main.py`)
- Python, dependencies in `requirements.txt`

## Run

```bash
pip install -r requirements.txt
```

Create a `.env` with `GROQ_API_KEY` and `TAVILY_API_KEY`, then:

```bash
streamlit run app.py          # UI: type a topic, watch the four stages run
python main.py                # CLI: edit the topic at the top of the file
```

## Limits

- One pass through the pipeline: the critic's feedback is shown but not yet fed back into a rewrite.
- One scraped source per run, which keeps it cheap but shallow on contested topics.
