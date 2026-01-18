# Agentic AI Practice

Practice repository for learning agentic AI patterns and workflows using LLMs.

## Overview

This repository contains Jupyter notebooks exploring various agentic AI design patterns, including reflection, tool use, and multi-step workflows for tasks like SQL generation and data analysis.

## Contents

- **M2_UGL_2.ipynb** - SQL generation with reflection pattern
- **M3_UGL_1.ipynb** - Module 3 exercises
- **M3_UGL_2.ipynb** - Module 3 exercises (continued)
- **M4_UGL_1.ipynb** - Module 4 exercises
- **M5_UGL_1_R.ipynb** - Module 5 exercises (revised)
- **M5_UGL_2.ipynb** - Module 5 exercises (continued)

## Setup

1. Create a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Configure API keys:
Create a `.env` file with your API keys for the LLM providers you plan to use (OpenAI, Anthropic, Mistral, etc.)

## Usage

Launch Jupyter:
```bash
jupyter notebook
```

Open any notebook and follow the exercises.

## Key Technologies

- **aisuite** - Unified interface for multiple LLM providers
- **FastAPI** - Web framework for API development
- **Pandas** - Data analysis and manipulation
- **SQLite** - Database for SQL practice exercises
