# LangGraph Part 1: Build Your First Graph

A first LangGraph application that moves a patient through three specialists (general physician,
cardiologist and surgeon). Each specialist is a node that reads shared state and writes its own notes.
It covers the three building blocks of LangGraph: state, nodes and edges.

## Overview

LangGraph models an application as a graph. Nodes are units of work, edges decide which node runs next,
and state is the shared data that every node can read and write. This project uses a hand-built,
sequential flow so the mechanics are easy to see. The notes are fixed strings, and no language model is
called, so the project runs with no setup beyond Python.

## Features

- A `TypedDict` state (`PatientState`) with four fields: patient name and three sets of notes.
- Three node functions, each reading the state and returning only the field it updates.
- A `StateGraph` that wires `START`, the three nodes, and `END` in order.
- A single `graph.invoke()` call that runs the whole graph and returns the final state.

## How it works

```mermaid
flowchart LR
  Start([START]) --> GP[general_physician]
  GP -->|physician_notes| CARD[cardiologist]
  CARD -->|cardiologist_notes| SURG[surgeon]
  SURG -->|surgeon_notes| Finish([END])
```

Each node returns a partial dictionary, and LangGraph merges it into the shared state. The surgeon reads
the notes that the physician and cardiologist wrote earlier, without any node passing them along directly.

## Tech stack

- Python 3.9 or later
- [LangGraph](https://langchain-ai.github.io/langgraph/) (`langgraph>=1.0.0`): `StateGraph`, `START`, `END`

## Project structure

```
part1-first-graph/
├── app.py               # State, nodes, graph wiring and the run
├── requirements.txt     # langgraph>=1.0.0
├── Documentation.md     # Step-by-step explanation of the code
└── README.md
```

## Getting started

### 1. Install dependencies

```bash
cd part1-first-graph
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Run it

```bash
python app.py
```

Expected output:

```
General Physician examining: Rajesh
Cardiologist Reading Physician notes:  Patient reports chest pain and shortness of breath. Heart rate elevated.
Surgeon Reading Physician notes:  Patient reports chest pain and shortness of breath. Heart rate elevated.
Surgeon Reading Cardiologist findings:  Angiography completed. Significant arterial blockage detected. Surgery strongly recommended.
{
  'patient_name': 'Rajesh',
  'physician_notes': 'Patient reports chest pain and shortness of breath. Heart rate elevated.',
  'cardiologist_notes': 'Angiography completed. Significant arterial blockage detected. Surgery strongly recommended.',
  'surgeon_notes': 'Bypass surgery (CABG) scheduled'
}
```

To try a different patient, change `patient_name` in `initial_state` at the bottom of `app.py` and run it again.

## Code walkthrough

The full explanation is in [Documentation.md](Documentation.md). The main pieces of `app.py` are:

- **State**: `class PatientState(TypedDict)`, the shape of the shared notepad.
- **Nodes**: `general_physician_node`, `cardiologist_node` and `surgeon_node`, each returning a dictionary with its own notes field.
- **Graph**: `StateGraph(PatientState)`, `add_node(...)`, `add_edge(...)` and `compile()`.
- **Run**: `graph.invoke(initial_state)` returns the final state.

## What to observe

- Each node returns only the keys it updates.
- The surgeon can read the physician's notes, which were written two nodes earlier. State is shared automatically.
- Execution follows the edges, not the order the functions appear in the file.
- `invoke()` returns the terminal state.

## Testing

There are no automated tests. Run `python app.py` and check that the output matches the expected output above.

## Limitations

- No language model is called. The notes are fixed strings written into the node functions.
- The flow is linear. It has no conditional edges or loops yet. The Documentation notes that these come in later parts of the series.
- Nothing is persisted. Each run starts from the same initial state.

## Documentation

The walkthrough is in [Documentation.md](Documentation.md).
