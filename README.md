# Udaplay Agent Project

This repository contains the Udaplay capstone for the **Building Agents** course. The project guides you through building a retrieval-augmented agent for the video-game industry, starting with offline data ingestion and culminating in a state-machine driven assistant that blends internal knowledge with live web research.

**Evaluation:** See `starter/doc/rubric.md` for detailed project requirements and grading criteria.

The deliverables include three progressively more advanced notebooks and a reusable Python library (`lib/`) that holds the agent components, memory utilities, and supporting abstractions.

---

## Project Structure

```text
project/
├── README.md                  # You are here
├── requirements.txt           # Python dependencies for the Udaplay project
├── lib/                       # Reusable building blocks shared by the notebooks
│   ├── agents.py              # Base Agent classes and helpers
│   ├── documents.py           # Typed helpers for dataset records
│   ├── evaluation.py          # Retrieval evaluation logic
│   ├── llm.py                 # LLM wrapper with tool-call support
│   ├── loaders.py             # Dataset loading utilities
│   ├── memory.py              # Short- and long-term memory primitives
│   ├── messages.py            # Message schema and serialization helpers
│   ├── parsers.py             # Utility parsers for structured outputs
│   ├── rag.py                 # RAG-specific helpers
│   ├── state_machine.py       # Generic state-machine framework (Step, Run, etc.)
│   ├── tooling.py             # `@tool` decorator and Tool/ToolCall definitions
│   └── vector_db.py           # Vector store helpers (Chroma, embeddings)
└── starter/
	 ├── README.md              # Starter instructions from the classroom
	 ├── Udaplay_01_solution_project.ipynb
	 ├── Udaplay_02_solution_project.ipynb
	 └── Udaplay_02_solution_project_extra_1.ipynb
```

### Notebook Overview

| Notebook | Focus | Key Deliverables | Rubric Criteria |
| --- | --- | --- | --- |
| `Udaplay_01_solution_project.ipynb` | **Part 01 – Offline RAG** | Data ingestion, ChromaDB setup, semantic search validation | Criteria 1: Dataset processing & vector database |
| `Udaplay_02_solution_project.ipynb` | **Part 02 – Baseline Agent** | Tool definitions, stateful agent, structured outputs, demonstrations | Criteria 2-5: Tools, agent state, workflow, performance |
| `Udaplay_02_solution_project_extra_1.ipynb` | **Optional Advanced – State Machine** | Deterministic workflow, explicit state transitions, enhanced telemetry | Advanced: State machine orchestration |

Each notebook builds progressively and includes comprehensive documentation for easy evaluation.

Each notebook is fully documented so you can follow the progression from data preparation to advanced orchestration.

---

## Prerequisites

- Python 3.10 or 3.11 (tested with 3.10)
- `pip` for dependency management
- Access to the following API keys (stored in a `.env` file at the project root by default):
  - `OPENAI_API_KEY`
  - `CHROMA_OPENAI_API_KEY` (optional if you reuse `OPENAI_API_KEY` for embeddings)
  - `TAVILY_API_KEY`

> **Tip:** The notebooks fall back gracefully if Tavily is unavailable, but the web-search step will not function without it.

---

## Installation

1. **Clone the repository**

	```powershell
	git clone https://github.com/olonok69/Building-Agents-project.git
	cd Building-Agents-project/project
	```

2. **Create and activate a virtual environment** (optional but recommended)

	```powershell
	python -m venv .venv
	.\.venv\Scripts\activate
	```

3. **Install dependencies**

	```powershell
	 pip install --upgrade pip
	 pip install -r requirements.txt
	```

4. **Configure environment variables**

	Create a `.env` file in `project/` with the required API keys:

	```text
	OPENAI_API_KEY=sk-...
	CHROMA_OPENAI_API_KEY=sk-...
	TAVILY_API_KEY=tvly-...
	```

5. **Verify dataset availability**

	The starter kit includes `starter/games/` JSON files. If you extend the dataset, place new files in the same folder before running Part 01.

---

## Quick Start

For the impatient:

```powershell
cd project
pip install -r requirements.txt
# Add your API keys to .env file
jupyter notebook
# Run notebooks in order: Udaplay_01 → Udaplay_02 → Udaplay_02_extra_1 (optional)
```

See [Installation](#installation) for detailed setup instructions.

---

## Running the Notebooks

1. Launch Jupyter (or VS Code notebooks) from `project/` so relative imports resolve:

	```powershell
	jupyter notebook
	```

2. Execute the notebooks in order:
	- Run **Part 01** to populate the persistent Chroma database.
	- Run **Part 02** to assemble and exercise the baseline agent.
	- Optionally run the **Extra** notebook to explore the state-machine implementation.

3. Each notebook contains smoke tests that confirm the tools and agent pathways are working. Re-run the final scenario cells before submission to capture fresh outputs.

---

## Library Modules (`lib/`)

The `lib/` package lets you reuse logic across notebooks or external scripts.

- `agents.py`: Higher-level agent classes and helper methods for message preparation and tool execution.
- `documents.py`: Typed structures describing game metadata and document serialization.
- `evaluation.py`: Retrieval scoring utilities, including `RetrievalEvaluator` used in Criteria 2.
- `llm.py`: Thin wrapper around the OpenAI client, exposing tool-call aware `invoke` helpers and token accounting.
- `loaders.py`: Utilities for loading the game dataset or external documents.
- `memory.py`: Short-term memory implementation that stores `Run` objects and enables multi-turn context.
- `messages.py`: Dataclasses for `SystemMessage`, `UserMessage`, `AIMessage`, and `ToolMessage`.
- `parsers.py`: Helpers for parsing structured outputs returned by the LLM.
- `rag.py`: Convenience functions for retrieval-augmented generation pipelines.
- `state_machine.py`: Generic state machine framework with `StateMachine`, `Step`, `EntryPoint`, `Termination`, and `Run` abstractions.
- `tooling.py`: The `@tool` decorator, `Tool`, and `ToolCall` definitions that keep tools consistent between the notebooks.
- `vector_db.py`: Wrapper functions for creating and querying Chroma collections.

You can import these modules directly in custom scripts to rebuild the agent outside the notebooks.

---

## Testing & Verification

### Manual Verification Checklist

**Part 01 - RAG Pipeline:**
- [ ] `collection.count()` returns > 0 documents
- [ ] `collection.query()` returns relevant semantic matches
- [ ] Data persistence confirmed (restart kernel, data remains)

**Part 02 - Agent Implementation:**
- [ ] All three tools functional: `retrieve_game`, `evaluate_retrieval`, `game_web_search`
- [ ] Agent maintains conversation state across queries
- [ ] State machine workflow implemented (or LLM-based routing)
- [ ] Structured outputs include: reasoning, tool usage, answer, key facts, sources
- [ ] Three demonstration queries produce valid, cited responses



Run the final demonstration cells before submission to capture current outputs for evaluation.

---

## Extending the Project

- Add new JSON files to `starter/games/` and re-run Part 01 to ingest additional content.
- Experiment with long-term memory by extending `memory.py` and the extra notebook placeholders.
- Swap the LLM model by updating the `model_name` argument when instantiating `StructuredAgent`.
- Integrate extra tools (sentiment analysis, trending topics) via the `@tool` decorator and add nodes to the state machine.

---

## Built With

- [Python](https://www.python.org/) – primary programming language
- [ChromaDB](https://www.trychroma.com/) – vector database for RAG
- [OpenAI API](https://platform.openai.com/) – language model and embedding provider
- [Tavily](https://www.tavily.com/) – web-search API for up-to-date results
- [Jupyter](https://jupyter.org/) / [VS Code Notebooks](https://code.visualstudio.com/docs/datascience/jupyter-notebooks) – interactive development environment

---

## License

See [LICENSE.md](../LICENSE.md) for licensing information.

---

