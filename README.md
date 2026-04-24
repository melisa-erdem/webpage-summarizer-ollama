# Webpage Summarizer with Ollama

This project summarizes a webpage using a local open-source LLM through Ollama.

## Features

- Runs locally
- No paid API required
- Uses Ollama and Llama 3.2
- Extracts webpage text and summarizes it

## Setup

Install Python packages:

```bash
pip install -r requirements.txt
```

Install Ollama from https://ollama.com, then run:

```bash
ollama pull llama3.2
```

Run the notebook:

```text
webpage-summarizer-ollama.ipynb
```

## Example

```python
summary = summarize("https://example.com")
print(summary)
```

## Requirements

- Python 3.x
- requests
- beautifulsoup4
- Ollama

## Author

Melisa Erdem