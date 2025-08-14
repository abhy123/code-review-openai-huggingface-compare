# Code Review: GPT-4o vs Qwen3-Coder-480B-A35B-Instruct — A RAG-based Comparison

This project compares OpenAI GPT-4o and Qwen3-Coder-480B-A35B-Instruct:novita on their ability to perform code reviews.
The evaluation is done using a Retrieval-Augmented Generation (RAG) setup to provide both models with relevant context from Stack Exchange discussions before generating their reviews.

## Overview

The goal of this project was to:

- Feed real developer questions and answers from Stack Exchange to both models.

- Ask them to perform a code review for a given piece of Python code.

- Compare their outputs across multiple evaluation aspects (problem framing, edge-case coverage, performance, security, etc.).

The experiment helps answer:

- "Which LLM produces a more useful and well-rounded code review in a realistic, context-rich environment?"

## Tech stack

- Python 3

- RAG pipeline using:

Stack Exchange API (to fetch relevant Q&A context)

Simple retrieval and prompt construction

Models tested:

- gpt-4o (via OpenAI API)

- Qwen/Qwen3-Coder-480B-A35B-Instruct:novita (via Hugging Face Inference API)

Jupyter Notebook for orchestration, experimentation, and analysis.

## Experiment Methodology
1. Data Retrieval

- Query Stack Exchange API for related discussions based on the problem domain.

- Extract and preprocess relevant text for context.

2. Prompt Construction

- Build a prompt combining:

    Retrieved context from Stack Exchange

    The original code snippet

    Clear review instructions

3. Model Execution

- Run the prompt through GPT-4o (OpenAI API).

- Run the same prompt through Qwen3-Coder-480B-A35B-Instruct (Hugging Face API).
