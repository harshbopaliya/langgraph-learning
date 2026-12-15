# LangGraph Part 2: Running a Graph on a Local LLM with Ollama

A single-node LangGraph application that sends a question to a language model running locally through
Ollama and prints the answer. No API key and no internet connection are needed for the model call.

## Overview

This project connects LangGraph to a real model. The graph has one node, `generate`, which passes the
conversation messages to `llama3.2:3b` through `ChatOllama` and stores the reply in the state. It is the
smallest useful example of a graph that calls an LLM, and it shows how the model runs on your own machine.

## Features

- Runs `llama3.2:3b` locally through Ollama using `langchain-ollama`'s `ChatOllama`.
- A typed `State` with the input `messages` and the output `response`.
- A single `generate` node, set as the entry point and connected to `END`.
- Prints the model's reply.

## How it works

```mermaid
flowchart LR
  Start([START]) --> Gen[generate node]
  Gen -->|ChatOllama llama3.2:3b| Ollama[(Ollama server on localhost:11434)]
  Gen -->|response| Finish([END])
```

The `generate` node reads `messages` from the state, calls `llm.invoke(messages)`, and returns the model's text
as `response`.

## Tech stack

- Python
- [LangGraph](https://langchain-ai.github.io/langgraph/) (`langgraph`): `StateGraph`, `END`
- [langchain-ollama](https://python.langchain.com/docs/integrations/chat/ollama/) (`langchain-ollama`): `ChatOllama`
- [Ollama](https://ollama.com/) running the `llama3.2:3b` model

## Project structure

```
part2-langgraph-ollama/
├── app.py               # ChatOllama, the State, the generate node and the graph
├── requirements.txt     # langchain-ollama, langgraph
├── Documentation.md     # Setup guide for Ollama and walkthrough of app.py
└── README.md
```

## Getting started

### 1. Install Ollama and pull the model

Install Ollama from [ollama.com/download](https://ollama.com/download), then check it is running and pull the model:

```bash
ollama --version
ollama pull llama3.2:3b
ollama list                  # llama3.2:3b should appear
```

Ollama runs as a local server on `http://localhost:11434`. It must be running before you run the app.
On Mac it starts from the menu bar app. On Windows it runs as a background service.
The default `llama3.2` tag is the 8B model. This project uses the 3B tag.

### 2. Install the Python dependencies

```bash
cd part2-langgraph-ollama
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run it

```bash
python app.py
```

The app asks the model "Why is AI the future" and prints the reply. The reply varies from run to run.
The response time depends on your hardware. The guide notes that a 3B model on a laptop with 16 GB RAM
usually answers within a few seconds.

## Troubleshooting

| Problem | Solution |
|---|---|
| `Connection refused` | Ollama is not running. Start the Ollama app, or check the system tray on Windows. |
| `model not found` | Run `ollama pull llama3.2:3b`. |
| Slow response | The 3B model suits most laptops. Larger models need more RAM. |
| `ModuleNotFoundError` | Activate the virtual environment and run `pip install -r requirements.txt`. |

## Testing

There are no automated tests. Run `python app.py` and check that the reply is a sensible answer to the question.

## Limitations

- The app needs a running Ollama server with the model pulled. It does not fall back to another model.
- The graph has one node and no loop or memory. Each run starts from the single question in `initial_state`.
- The output comes from a small local model, so it can be wrong or vary between runs.

## Documentation

The setup guide and the code walkthrough are in [Documentation.md](Documentation.md).
