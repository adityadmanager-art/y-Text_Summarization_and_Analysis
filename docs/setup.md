# Setup Instructions

This guide walks you through setting up and running the **Text Summarization and Analysis** application on your local machine.

---

## Prerequisites

Make sure the following are installed before you begin:

- **Python** 3.8 or higher
- **pip** (Python package manager)
- An **OpenAI API key** — [Get one here](https://platform.openai.com/account/api-keys)

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yasaswi04/Text_Summarization_and_Analysis.git
cd Text_Summarization_and_Analysis
```

### 2. Create a Virtual Environment *(recommended)*

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> If `requirements.txt` is not present, install the core dependencies manually:
>
> ```bash
> pip install flask langchain openai chromadb
> ```

### 4. Configure Your API Key

Create a file named `cons.py` in the project root with the following content:

```python
APIKEY = "your-openai-api-key-here"
```

> ⚠️ **Do not commit this file to version control.** Add `cons.py` to your `.gitignore`.

---

## Running the Application

### Flask Web App

```bash
python chatgpt.py
```

Once running, open your browser and navigate to:

```
http://localhost:5000
```

---

## Usage

1. Enter a query or piece of text in the input box.
2. Click **"Generate Response"** to receive a GPT-powered answer.
3. Review the response and submit feedback using the feedback form.

---

## Project Structure

```
Text_Summarization_and_Analysis/
├── chatgpt.py          # Main Flask application
├── index.html          # Frontend HTML template
├── styles.css          # Stylesheet
├── cons.py             # API key configuration (not committed)
├── feedback.db         # SQLite database (auto-created on first run)
├── docs/               # Documentation folder
│   ├── README.md
│   ├── profile.md
│   ├── setup.md
│   ├── contribution.md
│   ├── contact.md
│   └── overview_story.md
└── *.txt               # Text files used as knowledge base
```

---

## Troubleshooting

| Issue | Solution |
|---|---|
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` |
| `AuthenticationError` from OpenAI | Double-check your API key in `cons.py` |
| Port 5000 already in use | Change the port: `app.run(port=5001)` |
| No results returned | Ensure `.txt` files exist in the project root |
