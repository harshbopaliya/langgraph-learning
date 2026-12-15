# Running Local LLMs with Ollama and LangGraph

This guide walks you through setting up Ollama on your machine, pulling an LLM model locally, and running a simple AI application that uses LangGraph to interact with the model — all without sending data to any external API.

---

## 1. Install Ollama

Ollama is a tool that lets you download and run large language models locally on your laptop.

### Mac

1. Go to [https://ollama.com/download](https://ollama.com/download)
2. Click **Download for macOS**
3. Open the downloaded `.dmg` file and drag Ollama to your Applications folder
4. Launch Ollama from Applications — you will see the Ollama icon appear in your menu bar
5. Verify the installation by opening a terminal and running:

```bash
ollama --version
```

### Windows

1. Go to [https://ollama.com/download](https://ollama.com/download)
2. Click **Download for Windows**
3. Run the downloaded `.exe` installer and follow the on-screen steps
4. Once installed, Ollama starts automatically as a background service
5. Open Command Prompt or PowerShell and verify:

```bash
ollama --version
```

> **Note:** Ollama runs as a local server on `http://localhost:11434`. It must be running before you execute the Python application.

---

## 2. Pull a Model

Once Ollama is installed and running, you can download a model to your laptop. Models are stored locally and run entirely on your machine.

### Pull Llama 3.2 (3B parameters)

```bash
ollama pull llama3.2:3b
```

This downloads the 3-billion parameter version of Meta's Llama 3.2 model. It is a compact and fast model suitable for most laptops.

### Pull Llama 3.2 (8B parameters — larger, more capable)

```bash
ollama pull llama3.2
```

> The default `llama3.2` tag pulls the 8B model. Make sure you have at least 8 GB of free RAM (16 GB recommended for smooth performance).

### List downloaded models

```bash
ollama list
```

### Test the model interactively in the terminal

```bash
ollama run llama3.2:3b
```

Type a prompt and press Enter. Type `/bye` to exit.

---

## 3. The Application

This application uses **LangGraph** to build a simple single-node AI workflow that sends a question to a locally running Llama model via Ollama and prints the response.

### Project structure

```
Ollama/
├── app.py            # Main application
└── requirements.txt  # Python dependencies
```

### `requirements.txt`

```
langchain-ollama
langgraph
```

| Package | Purpose |
|---|---|
| `langchain-ollama` | Provides the `ChatOllama` class — a LangChain-compatible interface to talk to Ollama models running locally |
| `langgraph` | A framework for building stateful, graph-based LLM workflows using nodes and edges |

### `app.py` — walkthrough

```python
from langchain_ollama import ChatOllama
from langgraph.graph import StateGraph, END
from typing import TypedDict
```

**Imports:**
- `ChatOllama` — connects to the Ollama server running locally and wraps it in a chat interface
- `StateGraph`, `END` — LangGraph primitives for defining a graph of processing steps
- `TypedDict` — used to define the shape of the state object that flows through the graph

---

```python
llm = ChatOllama(model="llama3.2:3b")
```

Creates a connection to the `llama3.2:3b` model running via Ollama on `localhost:11434`. No API key or internet connection is required.

---

```python
class State(TypedDict):
    messages: list
    response: str
```

Defines the **state schema** — a typed dictionary that holds:
- `messages`: the input conversation history (list of tuples like `("user", "your question")`)
- `response`: the model's reply, populated after the `generate` node runs

---

```python
def generate(state: State) -> State:
    messages = state["messages"]
    response = llm.invoke(messages)
    return {"response": response.content}
```

This is the single **graph node**. It:
1. Reads the `messages` from the current state
2. Sends them to the local LLM using `llm.invoke()`
3. Returns the model's text response, which gets merged back into the state

---

```python
graph = StateGraph(State)
graph.add_node("generate", generate)
graph.set_entry_point("generate")
graph.add_edge("generate", END)

app = graph.compile()
```

Builds the LangGraph workflow:
- Creates a `StateGraph` with the defined `State` schema
- Registers the `generate` function as a node named `"generate"`
- Sets `"generate"` as the entry point (first node to run)
- Adds an edge from `"generate"` to `END` (after it runs, the graph finishes)
- Compiles the graph into a runnable `app`

---

```python
initial_state = {"messages": [("user", "Why is AI the future")]}
result = app.invoke(initial_state)
print(result["response"])
```

- Defines the starting state with a user question
- Invokes the compiled graph — this triggers the `generate` node
- Prints the LLM's response from the final state

---

## 4. Running the Application

### Step 1 — Set up a Python virtual environment

```bash
# Create the virtual environment
python -m venv .venv

# Activate it — Mac/Linux
source .venv/bin/activate

# Activate it — Windows (Command Prompt)
.venv\Scripts\activate.bat

# Activate it — Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

### Step 2 — Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3 — Make sure Ollama is running

On Mac, Ollama runs automatically after launch. On Windows it runs as a background service after install. You can verify it is up by visiting `http://localhost:11434` in your browser — you should see `Ollama is running`.

Also confirm the model is available:

```bash
ollama list
```

You should see `llama3.2:3b` in the list. If not, pull it:

```bash
ollama pull llama3.2:3b
```

### Step 4 — Run the application

```bash
python app.py
```

### Expected output

The model will respond to the question `"Why is AI the future"`. Output will look something like:

```
AI is increasingly being recognized as a key driver of the future due to several
compelling reasons. First, AI has the potential to automate repetitive and
time-consuming tasks, freeing humans to focus on more creative and strategic work...
```

The response time depends on your hardware. On a modern laptop with 16 GB RAM the 3B model typically responds within a few seconds.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `Connection refused` error | Make sure Ollama is running. Launch the Ollama app (Mac) or check the system tray (Windows). |
| `model not found` error | Run `ollama pull llama3.2:3b` to download the model first. |
| Slow response | The 3B model is recommended for laptops. Avoid the larger models if you have less than 16 GB RAM. |
| `ModuleNotFoundError` | Make sure your virtual environment is activated and you ran `pip install -r requirements.txt`. |

---

## Key Concepts

- **Ollama** — runs LLMs locally on your laptop, no cloud API needed
- **LangChain Ollama** — the bridge between your Python code and Ollama
- **LangGraph** — lets you build structured, stateful AI workflows as graphs of nodes
- **StateGraph** — a graph where each node reads from and writes to a shared state object
- **Local inference** — your data never leaves your machine; ideal for private or offline use cases
