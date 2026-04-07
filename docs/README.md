# Text Summarization and Analysis

## Overview

**Text Summarization and Analysis** is a web application that leverages OpenAI's GPT models to process natural language input, generate intelligent responses, and collect structured user feedback. It is designed for developers, researchers, and anyone looking to explore the capabilities of large language models in a practical, interactive setting.

---

## Purpose

The primary goal of this project is to provide:

- A simple, clean interface for interacting with GPT-based language models.
- An automated text summarization and query-response pipeline.
- A feedback loop to improve model interaction over time.

---

## Features

- **Text Generation** – Enter a query and receive a GPT-powered response instantly.
- **Document Indexing** – Automatically indexes local `.txt` files as a knowledge base using LangChain.
- **Feedback Collection** – Users can submit scored feedback on responses, stored in a local SQLite database.
- **RESTful API** – Flask-powered backend with clean endpoints for generation and feedback.
- **Responsive UI** – A minimal HTML/CSS frontend served directly by Flask.

---

## Quick Start

For detailed setup instructions, see [setup.md](./setup.md).

```bash
git clone https://github.com/yasaswi04/Text_Summarization_and_Analysis.git
cd Text_Summarization_and_Analysis
pip install -r requirements.txt
python chatgpt.py
```

Visit `http://localhost:5000` in your browser.

---

## Navigation

| Document | Description |
|---|---|
| [profile.md](./profile.md) | Developer / project owner profile |
| [setup.md](./setup.md) | Setup and installation instructions |
| [contribution.md](./contribution.md) | Contribution guidelines |
| [contact.md](./contact.md) | Contact information and links |
| [overview_story.md](./overview_story.md) | Conversational project story and motivation |

---

## License

This project is open source. See the root repository for licensing details.
