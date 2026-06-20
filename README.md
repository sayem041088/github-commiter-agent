# GitHub Committer Agent (Multi-Agent & Workflow Automation)

A powerful automation project built on **LangGraph**, **LangChain**, and **Gemini** to streamline GitHub repository management. It includes both a structured sequential release notes workflow and a multi-agent system of specialized subagents coordinated by a central planner.

---

## 🌟 Key Features

### 1. Multi-Agent Coordinator (`src/agents/graph.py`)
A collaborative team of AI agents designed to handle specialized repository tasks:
*   **Coordinator Agent**: Orchestrates and delegates incoming user requests to the most appropriate subagent.
*   **Documentation Agent**: Manages and updates READMEs, API guides, and other project docs.
*   **Release Notes Agent**: Gathers recent commits, PRs, and changes to generate release summaries.
*   **Issue Agent**: Searches, retrieves, manages, and comments on GitHub issues.
*   **Code Review Agent**: Audits pull requests, analyzes diffs, and provides code quality feedback.

### 2. Release Notes Workflow (`src/workflow/main.py`)
A structured **LangGraph StateGraph** that automates the generation of professional release notes:
1.  **Retrieve Latest Release**: Fetches metadata of the latest tag/release.
2.  **Collect Closed PRs/Commits**: Pulls all recent activities since the last release.
3.  **Generate Professional Notes**: Uses **Gemini** (`gemini-2.5-flash`) to generate structured release notes in Markdown format.

---

## 📋 Setup & Prerequisites

### 1. Python Environment
This project uses [uv](https://github.com/astral-sh/uv) for fast package and dependency management. Ensure you have Python **3.12+** installed.

### 2. GitHub App Setup
To interact with GitHub, you must create a GitHub App and grant it the necessary permissions:
1. Go to your **GitHub Developer Settings** > **GitHub Apps** > **New GitHub App**.
2. Set permissions for the app:
   *   **Repository Permissions**:
       *   *Issues*: Read & Write
       *   *Pull Requests*: Read & Write
       *   *Contents*: Read & Write
       *   *Metadata*: Read-Only
3. Generate a **Private Key** (.pem file) and download it.
4. Save the `.pem` file inside the `resources/` directory (e.g., `resources/my-github-key.pem`).
5. Install the GitHub App on your target repository.

### 3. Environment Variables
Create a `.env` file in the root directory (based on `sample.env`) containing your keys and configurations:

```env
GITHUB_APP_ID=your_github_app_id
GITHUB_APP_PRIVATE_KEY=resources/my-github-key.pem
GITHUB_REPOSITORY=owner/repo-name
GEMINI_API_KEY=your_gemini_api_key
```

*Note: The project uses **Gemini 2.5 Flash** by default for fast, cost-efficient, and accurate generation.*

---

## 🚀 Running the Project

### Install Dependencies
Run the following command to set up the virtual environment and sync dependencies:
```bash
uv sync
```

### Run the Release Notes Workflow
To execute the sequential release notes generation graph:
```bash
uv run python -m src.workflow.main
```

### Run the Multi-Agent Coordinator
To execute the coordinator agent (which will run a sample task to generate documentation and raise a PR):
```bash
uv run python src/agents/graph.py
```

---

## 🛠️ Tech Stack & Dependencies

*   **Runtime/LLM**: `langchain-google-genai` (Gemini models)
*   **Orchestration**: `langgraph`
*   **Agent Toolkit**: `langchain`, `langchain-community`
*   **GitHub Integration**: `pygithub`
*   **Dependency Management**: `uv`
