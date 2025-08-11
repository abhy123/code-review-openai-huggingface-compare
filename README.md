# Code Review Notebook

This repository contains a Jupyter Notebook, `Code Review.ipynb`, which demonstrates how to perform AI-assisted code review. It integrates with APIs (e.g., OpenAI, StackExchange) to analyze code, search for related discussions, and generate contextual feedback.

## Features

- AI-assisted code review workflow in Jupyter.
- Automatic extraction of semantic keywords from code.
- RAG : StackOverflow search with intelligent fallback keywords.
- Context enrichment for LLM prompts.

## Prerequisites

- Python 3.9 or newer.
- Jupyter Lab or Jupyter Notebook.
- API keys for any services you plan to use 
- OPENAI_API_KEY=your_openai_api_key

## Workflow
The notebook follows this process:

- Code Analysis – Extracts keywords and intent from the input code.

- StackOverflow – StackOverflow is the RAG

- Fallback Search – Uses semantic fallback keywords if no results found.

- Prompt Composition – Formats the search results and code into a review prompt.

- LLM Review – Sends the prompt to an LLM (e.g., OpenAI) and returns feedback.
