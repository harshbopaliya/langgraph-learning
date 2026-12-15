# LangGraph

LangGraph from the basics: state, nodes and edges, then running the graph on a local model with Ollama.

These are projects I worked through while learning, one folder per project. Each folder has its own
code, `requirements.txt` and documentation.

| project | what it covers |
|---|---|
| [Part 1: Build your First Graph](part1-first-graph/) | Nodes, edges and state in a first LangGraph app. |
| [Part 2: LangGraph with Ollama](part2-langgraph-ollama/) | Running a LangGraph app on a local LLM through Ollama, with no API key. |

## Running a project

```bash
cd <project-folder>
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                # if the project has one; add your own API keys
```

API keys are never committed: each project that needs them has a `.env.example` listing the
variable names, and `.env` is in `.gitignore`.
