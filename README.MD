# Qdrant Hybrid RAG Assistant

A Streamlit app for asking questions about company policy documents stored in a local Qdrant database. It combines dense and BM25 search to retrieve relevant text, then uses Gemini to generate an answer from that text.

## Features

- Searches the `company_policy` Qdrant collection using hybrid retrieval.
- Uses `all-MiniLM-L6-v2` for dense embeddings and `Qdrant/bm25` for sparse embeddings.
- Sends the three most relevant text chunks to Gemini.
- Displays the answer and lets you expand the retrieved chunks.

## Project structure

```text
.
├── app.py
├── requirements.txt
├── .env                 # Local Gemini API key; keep private
├── .gitignore
└── qdrant_db/           # Existing local Qdrant database
```

The `qdrant_db` folder must contain the existing `company_policy` collection. The app loads that database from `./qdrant_db`; it does not create or populate the collection.

## Requirements

- Python
- A Gemini API key
- The project files, including the `qdrant_db` folder

## Run locally

Open a terminal in the project folder and run:

```bat
python -m venv .envn
.envn\Scripts\activate
python -m pip install -r requirements.txt
```

Create a `.env` file beside `app.py` with your Gemini API key:

```text
GEMINI_API_KEY=your_gemini_api_key
```

Then start the app:

```bat
python -m streamlit run app.py
```

Open the local URL printed in the terminal, usually `http://localhost:8501`.

## Deploy on Streamlit Community Cloud

1. Push the project to GitHub. Include `app.py`, `requirements.txt`, and the `qdrant_db` folder.
2. Keep `.env` out of GitHub. It contains your private API key.
3. In Streamlit Community Cloud, create an app using this repository, the `main` branch, and `app.py` as the main file.
4. In the app’s **Advanced settings → Secrets**, add:

   ```toml
   GEMINI_API_KEY = "your_gemini_api_key"
   ```

5. Deploy the app.

## Ask a question

Enter a question about the company policy in the text box and click **Ask**. For example:

> What is the budget code for AI researchers, and how many wellness days do they get?

The answer depends on the information present in the Qdrant collection.

## Keep your API key private

Do not commit or share `.env`, screenshots containing the key, or the key itself. The `.gitignore` file should include:

```gitignore
.env
.envn/
```

If a key has been exposed, revoke it and use a replacement.

## Troubleshooting

- **Missing Gemini API key:** Check that `GEMINI_API_KEY` is set in your local `.env` file or Streamlit Cloud Secrets.
- **Qdrant collection or database error:** Check that `qdrant_db` is present beside `app.py` and contains the `company_policy` collection.
- **Missing package:** Activate the virtual environment and run `python -m pip install -r requirements.txt`.