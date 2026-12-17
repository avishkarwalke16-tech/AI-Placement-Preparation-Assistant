# 🎯 AI Placement Preparation Assistant

A Streamlit app that generates role-specific technical interview questions with model answers, built using LangChain and OpenRouter.

## Features

- 8 job roles, 4 experience levels, 3 difficulty levels
- 3 to 15 questions per run
- For each question: model answer, simple explanation, practical example, keywords and a follow-up question
- Structured, validated output using Pydantic

## How it works

`PromptTemplate` → `ChatOpenRouter` → `PydanticOutputParser` → Streamlit UI

## Tech Stack

Python, LangChain, OpenRouter, Pydantic, Streamlit

## Project Structure

```
ai-placement-assistant/
├── app.py             # Streamlit interface
├── generator.py       # LLM setup and chain
├── prompts.py         # Prompt template and output parser
├── schemas.py         # Pydantic models
├── requirements.txt
├── .env.example
└── .gitignore
```

## Setup

1. Clone the repository and open the folder.
2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS / Linux
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and add your [OpenRouter](https://openrouter.ai) API key.
5. Run:

   ```bash
   streamlit run app.py
   ```

## Limitations

- Answers are AI-generated and may contain mistakes, so verify important points.
- Results are not saved between sessions.

## Author

Avishkar Bramhanath Walke
