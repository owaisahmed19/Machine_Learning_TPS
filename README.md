# AI Labs — Owais Ahmed

This repository contains solved lab work for an AI course covering two major areas: Generative AI and Predictive AI. Each TP (Travaux Pratiques / lab session) is solved in a Jupyter notebook with explanations and a README summarizing what was done.

## Structure

```
OwaisAhmedTps/
├── Generative AI/
│   ├── TP1/   — First steps with LangChain and Mistral
│   ├── TP2/   — Structured outputs with Pydantic
│   ├── TP3/   — RAG and vector stores
│   ├── TP4/   — LangChain agents
│   └── TP5/   — Multimodality (audio, vision, image generation)
└── Predictive AI/
    ├── TP1/   — Data manipulation with pandas (Iris dataset)
    ├── TP2/   — K-Means clustering (Mall Customers dataset)
    ├── TP3/   — Supervised classification (Breast Cancer dataset)
    ├── TP4/   — Advanced XGBoost with early stopping
    ├── TP5/   — Regression and cross-validation (California Housing)
    └── TP6/   — Time series forecasting (Bike Sharing dataset)
```

## Generative AI

| TP | Topic | Key Libraries |
|----|-------|--------------|
| TP1 | LangChain basics, invoking Mistral, prompt chains | langchain, langchain-mistralai |
| TP2 | Structured outputs with Pydantic schemas | pydantic, langchain-mistralai |
| TP3 | RAG pipeline, embeddings, FAISS vector store | sentence-transformers, faiss-cpu, langchain |
| TP4 | Agents with Wikipedia, Tavily, arXiv, custom tools | langchain, langchain-community |
| TP5 | TTS, STT, vision, image generation via OpenAI | openai, pydub, pillow |

## Predictive AI

| TP | Topic | Key Libraries |
|----|-------|--------------|
| TP1 | Pandas DataFrame manipulation and matplotlib visualizations | pandas, matplotlib, scikit-learn |
| TP2 | K-Means clustering, elbow method, customer segmentation | scikit-learn, matplotlib |
| TP3 | Decision Tree, Random Forest, XGBoost classification | scikit-learn, xgboost |
| TP4 | XGBoost with validation set, early stopping, learning curves | xgboost, matplotlib |
| TP5 | Regression, cross-validation, max_depth tuning | scikit-learn, matplotlib |
| TP6 | Time series: exploration, decomposition, ARIMA, supervised models | pandas, statsmodels, scikit-learn |

## Setup

Most predictive AI labs need only standard packages:
```bash
pip install pandas numpy matplotlib scikit-learn xgboost statsmodels
```

For generative AI labs:
```bash
pip install langchain langchain-mistralai langchain-community langchain-huggingface faiss-cpu sentence-transformers pydantic python-dotenv openai
```

Set your API keys:
```bash
export MISTRAL_API_KEY="your-key"
export OPENAI_API_KEY="your-key"   # for TP3, TP5
```
