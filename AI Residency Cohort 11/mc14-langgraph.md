# 🚀 MC14: LangGraph

> **One agent in one loop holds everything in one brain. When does a team of agents do better, and how do we control who works when?**

---

## 1. Before: Everything Runs in One Loop

In LangChain, everything runs in **one loop**:

```
question → one LLM loop (think → call tool → think → ...) → answer
```

**One brain holds everything:** the question, the tools, the decisions.

---

## 2. When Does a Team Beat One Agent?

| # | Reason | What it means |
|---|---|---|
| 1 | **Specialists** | Each agent owns one job, one tool, one skill. |
| 2 | **Controlled flow** | We decide the exact order of execution and don't leave it to the model. |
| 3 | **Long tasks** | State and memory survive many steps. |
| 4 | **Human approvals** | Human in the loop: pause for approval when it matters. |

---

## 3. How We Got Here

| Year | What happened |
|---|---|
| **2022** | LangChain (October), ChatGPT (November), GPT Index (November) |
| **2023** | RAG |
| **2024** | LangGraph (January), reasoning models, MCP (November) |
| **2025** | Agents |
| **2026** | Coordinated agent teams |

> 🔑 **The arc:** chat → tools → retrieval → agents → teams of agents.

---

## 4. LangChain / LangGraph vs. LlamaIndex

Both were used in MC12 + MC13. When should we use each?

| | **LlamaIndex** | **LangChain / LangGraph** |
|---|---|---|
| **What it is** | A **data** framework | An **agent** framework |
| **Its job** | Retrieval: search, RAG, Q&A over documents | Action: run a team, call tools |
| **What you get** | Connectors, indexes, query engines over the data | Agents with exact control of the flow |

> 🤝 **They work together:** a LlamaIndex retriever can be **one tool** inside your LangGraph team.

---

## 5. How LangGraph Works

A graph begins at **START**, runs through **nodes** connected by **edges**, and finishes at **END**.

```
START → node 1 → node 2 → ... → END
```

### State

The main thing that decides when we move from node 1 to node 2 is the **state**: **one shared object that every node reads and writes**.

### Router (Supervisor)

The **router**, also named the **supervisor**, **reads the state and picks the next agent**. The router has its own **system prompt**.

### Agents Become Nodes

Each agent becomes a **node inside the graph**. Every step is a node, and the state carries everything between them.

### Worked Example: An Alert Arrives

1. An **alert** arrives.
2. The **router** picks who works first: **agent 1**.
3. Then **agent 2**, and so on.
4. At the end, **I approve**.

---

## 6. What the Graph Gives Us

| # | Feature | What it means |
|---|---|---|
| 1 | **One shared state** | No agent has to ask for context. |
| 2 | **Memory** | The state is saved at every step, so a run can **pause, resume, or rewind**. Runs you can resume. |
| 3 | **Retry** | If one node fails, retry **only that one step**. The rest of the work is untouched. |

> 🛡️ **Safeguard:** the human stays in charge. **The agent proposes and the human disposes.**

---

## 7. Building the Graph in Code

We build everything manually. The example below is the alert team from section 5: a supervisor, three agents, and a human approval.

### The Flow

```
START → supervisor → agent_1 → supervisor → agent_2 → supervisor → agent_3
      → human_approval → supervisor → END (or it repeats)
```

### Step 1: Define the State

The one shared object. Every node reads from it and writes to it.

```python
from typing import TypedDict

from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import interrupt, Command


class State(TypedDict):
    alert: str            # what arrived
    agent_1_output: str   # written by agent 1
    agent_2_output: str   # written by agent 2
    agent_3_output: str   # written by agent 3 (the proposal)
    approved: bool        # written by the human approval
    next: str             # written by the supervisor: who works next
```

### Step 2: The Supervisor (Router)

It has a system prompt, reads the state, and picks the next agent.

```python
SUPERVISOR_PROMPT = """You are the supervisor of a team of agents.
Read the current state and decide who works next.
Reply with one word only: agent_1, agent_2, agent_3, or FINISH."""


def supervisor(state: State) -> dict:
    # llm is any LangChain chat model
    response = llm.invoke([
        ("system", SUPERVISOR_PROMPT),
        ("human", str(state)),
    ])
    return {"next": response.content.strip()}
```

### Step 3: The Agents

Each agent is a node. It reads what it needs from the state and writes its result back.

```python
def agent_1(state: State) -> dict:
    result = llm.invoke(f"... {state['alert']} ...")
    return {"agent_1_output": result.content}


def agent_2(state: State) -> dict:
    result = llm.invoke(f"... {state['agent_1_output']} ...")
    return {"agent_2_output": result.content}


def agent_3(state: State) -> dict:
    result = llm.invoke(f"... {state['agent_2_output']} ...")
    return {"agent_3_output": result.content}
```

### Step 4: The Human Approval

We create a human approval with the `interrupt` function. When the graph reaches it, **the run is frozen** until a human answers.

```python
def human_approval(state: State) -> dict:
    # The run freezes here and shows the proposal to the human.
    decision = interrupt({
        "proposal": state["agent_3_output"],
        "question": "Approve? (approve / reject)",
    })
    # This line only runs after the human answers.
    return {"approved": decision == "approve"}
```

### Step 5: Wire It Together

`builder.add_node` adds the nodes, `builder.add_edge` adds the fixed connections, and `builder.add_conditional_edges` lets the supervisor choose where to go.

```python
builder = StateGraph(State)

# Nodes
builder.add_node("supervisor", supervisor)
builder.add_node("agent_1", agent_1)
builder.add_node("agent_2", agent_2)
builder.add_node("agent_3", agent_3)
builder.add_node("human_approval", human_approval)

# The graph starts at the supervisor
builder.add_edge(START, "supervisor")

# The supervisor reads state["next"] and picks where to go
builder.add_conditional_edges(
    "supervisor",
    lambda state: state["next"],
    {
        "agent_1": "agent_1",
        "agent_2": "agent_2",
        "agent_3": "agent_3",
        "FINISH": END,
    },
)

# Agents 1 and 2 report back to the supervisor
builder.add_edge("agent_1", "supervisor")
builder.add_edge("agent_2", "supervisor")

# Agent 3 hands its proposal to the human, who hands back to the supervisor
builder.add_edge("agent_3", "human_approval")
builder.add_edge("human_approval", "supervisor")

# Memory: save the state at every step
graph = builder.compile(checkpointer=InMemorySaver())
```

### Step 6: Run, Freeze, Resume

The same **thread ID** identifies the run, so it can be resumed later.

```python
config = {"configurable": {"thread_id": "alert-1"}}

# Runs supervisor → agent_1 → ... → agent_3, then freezes at human_approval
graph.invoke({"alert": "..."}, config)

# The human answers, and the run continues from where it froze
graph.invoke(Command(resume="approve"), config)
```

After the approval, the supervisor reads the state again. It either goes to **END**, or it sends the work back to an agent and the loop **repeats**.

---

## 🔑 Key Takeaways

- **One loop vs. a team:** LangChain runs one LLM loop where one brain holds everything. A team wins with specialists, controlled flow, long tasks and human approvals.
- **LlamaIndex vs. LangGraph:** LlamaIndex is the data framework for retrieval. LangChain / LangGraph is the agent framework for action. A LlamaIndex retriever can be one tool inside a LangGraph team.
- **Graph pieces:** START, nodes, edges, END. Agents are nodes.
- **State:** one shared object every node reads and writes, so no agent asks for context.
- **Router / supervisor:** reads the state and picks the next agent.
- **Memory and retry:** state is saved at every step, so runs can pause, resume or rewind, and a failed node is retried alone.
- **Human in the loop:** `interrupt` freezes the run until a human approves. The agent proposes and the human disposes.
- **Building it:** `add_node`, `add_edge`, `add_conditional_edges`, then `compile(checkpointer=InMemorySaver())`.
