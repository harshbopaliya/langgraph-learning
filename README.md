# LangGraph

LangGraph from the basics: state, nodes and edges, then running the graph on a local model with Ollama.

These are projects I worked through while learning, one folder per project. Each folder has its own
code, `requirements.txt` and documentation. They are learning exercises, not production systems.

## Projects

| project | what it covers |
|---|---|
| [Part 1: Build your First Graph](part1-first-graph/) | Nodes, edges and state in a first LangGraph app. |
| [Part 2: LangGraph with Ollama](part2-langgraph-ollama/) | Running a LangGraph app on a local LLM through Ollama, with no API key. |

Each project folder has its own README with the structure, setup steps and notes for that project.

## Common setup

```bash
cd <project-folder>
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                # if the project has one; add your own API keys
```

API keys are never committed. Projects that need keys ship a `.env.example` listing the variable names,
and `.env` is in `.gitignore`. Neither project here has a `.env.example`: Part 1 makes no model calls,
and Part 2 talks to a model running locally in Ollama, so no key is needed.
