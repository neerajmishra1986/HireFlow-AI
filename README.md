# HireFlow - AI-Powered Candidate Search Engine

HireFlow is a sophisticated, AI-driven recruitment platform designed to streamline the candidate search process. It leverages advanced Large Language Models (LLMs) and vector databases to provide semantic search, hybrid re-ranking, and intelligent candidate evaluation.

## 🚀 Key Features

- **Hybrid Search Engine**: Combines BM25 keyword matching with Pinecone vector search for high-precision results.
- **AI-Powered Re-ranking**: Uses Google Gemini to intelligently re-rank candidates based on deep semantic fit.
- **Structured Parsing**: Automatically extracts skills, experience, and education from PDF resumes and job descriptions.
- **Memory System**: Tracks conversation history and search patterns for a personalized experience.
- **Quality Evaluation**: Built-in RAGAS metrics to measure and optimize search performance.
- **Interactive UI**: Clean, modern Streamlit interface for seamless recruiter workflow.

## 🛠️ Tech Stack

- **Language**: Python 3.10+
- **AI/LLM**: Google Gemini (via LangChain)
- **Vector Database**: Pinecone
- **Frontend**: Streamlit
- **Data Processing**: PyPDF, Pydantic, Pandas
- **Search Logic**: Rank-BM25, LangChain RunnableBranch

## 📂 Project Structure

```text
HireFlow/
├── core/               # Core business logic
│   ├── ingestion.py    # Document loading and processing
│   ├── vector_store.py # Pinecone integration
│   ├── hybrid_indexer.py # BM25 + Vector logic
│   ├── search_router.py # Intelligent query routing
│   ├── parsing.py      # AI extraction logic
│   └── ...
├── streamlit/          # Web application UI
├── data/               # Resume and JD storage (PDFs)
├── utils/              # Configuration and helper functions
├── main.py             # System demonstration script
└── .env.example        # Environment template
```

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd HireFlow
```

### 2. Install Dependencies
We recommend using `uv` or `pip`:
```bash
pip install -e .
```

### 3. Configure Environment Variables
Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```
Add your `GOOGLE_API_KEY` and `PINECONE_API_KEY` to the file.

### 4. Run the Application
Start the interactive Streamlit dashboard:
```bash
streamlit run streamlit/app.py
```
Or run the system demonstration:
```bash
python main.py
```

## 📊 Demo

*Note: Add your screenshots or GIFs here to showcase the system in action.*

- **Dashboard**: High-level overview of system status and data.
- **Search**: Intuitive interface for finding candidates with natural language.
- **Evaluation**: AI-driven fit analysis with strengths and gaps.

---
**HireFlow** - Transforming recruitment with Intelligence.
