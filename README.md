# 🚀 SoloBiz Ops Agent – AI Assistant for Small Business Owners

## Project Overview
This repository contains the **SoloBiz Ops Agent**, a multi-agent AI system designed to assist small business owners with data analysis, marketing planning, and operational task management. This project was developed as part of the Google AI Agents Intensive Course (Capstone Project).

The system uses **Google's Agent Development Kit (ADK)** and **Gemini models** to orchestrate specialized agents that work together to solve business problems.

## 📂 Repository Structure

```
SoloBiz_Ops_Agent_Repo/
├── data/                   # Business data (CSV) used by the agents
│   ├── campaigns.csv       # Marketing campaign performance
│   ├── leads.csv           # Lead funnel data
│   └── sales.csv           # Sales transactions
├── notebooks/              # Jupyter notebooks
│   └── solobiz-ops-agent.ipynb  # MAIN NOTEBOOK: Implementation of the agent system
├── docs/                   # Documentation and course materials
│   ├── google_adk_course/  # Reference materials from the Google ADK course
│   └── project_docs/       # Project-specific documentation
├── requirements.txt        # Python dependencies
└── README.md               # This file
```

## ✨ Key Features

- **Multi-Agent Architecture**:
  - **BizOps Orchestrator**: The main interface for the user.
  - **Analytics Agent**: Analyzes CSV data to extract KPIs and insights.
  - **Planner Agent**: Converts insights into prioritized action plans.
  - **Notes Agent**: Maintains long-term memory of business goals and preferences.
- **Custom Tools**: Python-based tools for data analysis (`pandas`) and task management.
- **Memory & Context**: Persistent session memory to provide personalized recommendations.
- **Observability**: Built-in logging and tracing to monitor agent decisions.

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- A Google Cloud Project with Vertex AI API enabled (or Google AI Studio API key).

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd SoloBiz_Ops_Agent_Repo
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Set up API Keys:**
    - You need a `GOOGLE_API_KEY` for Gemini models.
    - Set it as an environment variable or use a `.env` file.

### Running the Agent
The core implementation is in `notebooks/solobiz-ops-agent.ipynb`. You can run this notebook in:
- **Jupyter Lab / Notebook**: `jupyter notebook notebooks/solobiz-ops-agent.ipynb`
- **Google Colab**: Upload the notebook and data files.
- **Kaggle**: Import the notebook.

## 📚 Documentation
- **Course Materials**: See `docs/google_adk_course/` for PDFs related to the Google ADK course.
- **Project Docs**: See `docs/project_docs/` for detailed project descriptions and design documents.

## 🏗️ Architecture
The system is built using the **Google Agent Development Kit (ADK)**.
- **Framework**: Google ADK
- **Models**: Gemini 1.5 Pro / Flash
- **Data Processing**: Pandas

## 🤝 Contributing
Feel free to open issues or submit pull requests if you have suggestions for improvements.

## 📄 License
[MIT License](LICENSE)
