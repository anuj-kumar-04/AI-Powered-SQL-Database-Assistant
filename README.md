🦜 AI-Powered SQL Database Assistant

A Streamlit app that lets you chat with your SQL database in plain English. Ask questions, and a LangChain-powered agent translates them into SQL queries, runs them, and gives you back a natural-language answer — powered by Groq's blazing-fast LLM inference.

![Demo](Chat%20with%20SQL%20DB%20Demo.jpg)

## Features

- 💬 Natural language chat interface for querying SQL databases
- 🗄️ Works with a local SQLite database out of the box, or connect to your own MySQL database
- 🧠 Uses LangChain's SQL agent to reason step-by-step and generate queries
- ⚡ Powered by Groq (`llama-3.1-8b-instant`) for fast responses
- 🔍 Live agent reasoning shown in the UI via Streamlit's callback handler
- 📝 Chat history preserved within your session

## How it works

1. Choose your database in the sidebar — the bundled SQLite demo database (`student.db`) or your own MySQL instance.
2. Enter your Groq API key.
3. Ask a question in plain English (e.g. *"Which students scored above 80?"*).
4. The LangChain SQL agent inspects the database schema, writes and executes the appropriate SQL query, and returns the answer in natural language.

## Tech Stack

- [Streamlit](https://streamlit.io/) — web UI
- [LangChain](https://www.langchain.com/) — SQL agent & toolkit
- [Groq](https://groq.com/) — LLM inference (`langchain-groq`)
- [SQLAlchemy](https://www.sqlalchemy.org/) / SQLite / MySQL — database layer

## Getting Started

### Prerequisites

- Python 3.9+
- A free [Groq API key](https://console.groq.com/keys)

### Installation

```bash
git clone https://github.com/anuj-kumar-04/AI-Powered-SQL-Database-Assistant.git
cd AI-Powered-SQL-Database-Assistant
pip install -r requirements.txt
```

### Set up the demo database (optional)

The repo already includes a ready-to-use `student.db`. If you want to regenerate it from scratch:

```bash
python sqlite.py
```

This creates a `STUDENT` table with sample records (name, class, section, marks).

### Run the app

```bash
streamlit run app.py
```

Then open the local URL Streamlit prints (usually `http://localhost:8501`).

## Usage

1. In the sidebar, select **"Use SQLLite 3 Database - Student.db"** to try the demo instantly, or select **"Connect to your MySQL Database"** and provide your host, username, password, and database name.
2. Paste your Groq API key into the sidebar.
3. Start chatting! Example prompts for the demo database:
   - "Show me all students in Data Science"
   - "Who has the highest marks?"
   - "How many students are in section A?"

## Project Structure

```
.
├── app.py              # Main Streamlit application
├── sqlite.py           # Script to create/populate the demo SQLite database
├── student.db          # Pre-built demo SQLite database
├── requirements.txt    # Python dependencies
└── README.md
```

## Notes & Security

- The SQLite connection is opened in **read-only mode**, so the demo database can't be modified through the app.
- When connecting to your own MySQL database, it's recommended to use a **read-only database user** to prevent the agent from accidentally executing destructive queries.
- Your Groq API key and MySQL credentials are entered per-session and are not stored anywhere by the app.

## License

This project is open source and available for personal and educational use.

## Acknowledgements

Built with [LangChain](https://www.langchain.com/), [Streamlit](https://streamlit.io/), and [Groq](https://groq.com/).
