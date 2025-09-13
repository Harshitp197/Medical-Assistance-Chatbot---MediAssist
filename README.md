# Medical FAQ Chatbot - A RAG-based Approach

This project is a command-line chatbot designed to answer medical questions using a Retrieval-Augmented Generation (RAG) pipeline. The chatbot leverages a local knowledge base created from a medical Q&A dataset, ensuring that its answers are grounded in reliable information.

The system is built to be robust, handling both in-scope and out-of-scope questions intelligently.

---

## Features

-   **RAG Pipeline**: Utilizes a local vector database (ChromaDB) and a sentence transformer model for efficient, relevant context retrieval.
-   **LLM Integration**: Uses the Google Gemini API (via `gemini-1.5-flash`) for natural language generation.
-   **Hybrid Logic**: If a question is within the knowledge base, it provides a context-grounded answer.
-   **Intelligent Fallback**: If a question is outside the knowledge base, the chatbot:
    1.  Answers general medical questions with a clear disclaimer.
    2.  Politely declines to answer non-medical questions.
-   **Relevance Thresholding**: Prevents the retrieval of irrelevant documents for unrelated queries, making the system more accurate.

---

## Project Structure

```
medical-faq-chatbot/
│
├── .gitignore
├── README.md
├── requirements.txt
├── build_database.py
├── mediBot_cli.py
└── .env
```

---

## Setup and Installation

Follow these steps to set up and run the project locally.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd medical-faq-chatbot
```

### 2. Create a Python Virtual Environment

It is highly recommended to use a virtual environment.

```bash
python -m venv venv
source venv/bin/activate  # On Windows, use: venv\Scripts\activate
```

### 3. Install Dependencies

Install all the required Python libraries from the `requirements.txt` file.

```bash
pip install -r requirements.txt
```

### 4. Set Up API Key

You will need a free API key from **Google AI Studio** for the Gemini model.

1.  Create a file named `.env` in the root of the project directory.
2.  Add your API key to the file as follows:
    ```
    GEMINI_API_KEY="your_google_api_key_here"
    ```

### 5. Download the Dataset

1.  Download the "Comprehensive Medical Q&A Dataset" from Kaggle.
2.  Find the `train.csv` file and place it in the root of the project directory.

---

## How to Run

The project has a two-step execution process.

### Step 1: Build the Knowledge Base

First, you need to process the dataset and create the local vector database. This script only needs to be run once.

```bash
python build_database.py
```

This will create a `db` folder in your directory containing the knowledge base.

### Step 2: Run the Chatbot

Once the database is built, you can start the chatbot.

```bash
python mediBot_cli.py
```

The chatbot will load the resources and prompt you to ask a question. To exit, type `exit`.

---

## Design Choices

Several key decisions were made during the development of this chatbot to ensure robustness and efficiency.

1.  **Vector Database: ChromaDB**
    -   I chose **ChromaDB** because it's a lightweight, open-source vector database that is extremely easy to set up and manage locally. It is "batteries-included," handling both vector and metadata storage, which simplifies the RAG pipeline significantly compared to lower-level libraries like FAISS.

2.  **Embedding Model: `all-MiniLM-L6-v2`**
    -   This `sentence-transformers` model was selected because it offers an excellent balance of performance, speed, and size. It runs entirely locally, adhering to the "free tools" constraint, and is a standard, highly effective model for semantic search tasks.

3.  **LLM: Google Gemini API (`gemini-1.5-flash`)**
    -   Initially, OpenAI's API was considered, but its free tier proved unreliable. I pivoted to the **Google Gemini API**, which offers a generous and stable free tier. This switch demonstrates adaptability and a practical approach to problem-solving. The `gemini-1.5-flash` model is fast, capable, and ideal for this chat application.

4.  **Hybrid RAG with Fallback Logic**
    -   A simple RAG system fails when a query is outside its knowledge base. To address this, I implemented a hybrid system. A **relevance threshold** on the retrieval step first filters out irrelevant results. If no relevant context is found, a sophisticated fallback prompt instructs the LLM to classify the user's intent and act accordingly—either answering a general medical query with a disclaimer or declining a non-medical one. This makes the chatbot significantly more intelligent and user-friendly.
