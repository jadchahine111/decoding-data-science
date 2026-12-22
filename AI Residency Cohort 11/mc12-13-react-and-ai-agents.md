# 🚀 MC12 + MC13: ReAct and AI Agents

> **Chain of thought lets a model reason, but it can reason confidently to a wrong answer. What changes when the model can also act?**

---

## 1. Recap: The 4 Levels of Prompting

There are two types of LLMs: **reasoning models** and **generation models**.

We previously said that there are 4 levels of prompting:

| Level | What we do | Reasoning? | Action? |
|---|---|---|---|
| **Zero-shot** | We don't give examples. | No | No |
| **Few-shot** | We give 2-3 examples in our system prompt. | No | No |
| **Chain of thought (CoT)** | We ask it to reason step by step. | Yes | No |
| **ReAct** | It reasons, uses tools, fetches facts, and then answers. | Yes | Yes |

**ReAct** stands for **Reason and Act**. By its name, it reasons first, then acts.

---

## 2. From Chain of Thought to ReAct

### The Problem

Chain of thought is reasoning with **no action**. It cannot look up anything, run code, or check a fact.

> ⚠️ **So it can reason, and it can reason confidently to a wrong answer.**

### The Solution: ReAct

ReAct works as a loop of three steps:

1. **Thought**: reason about what to do next.
2. **Action**: call a tool, take a step.
3. **Observation**: read the result of that action.

It **repeats** until the answer is ready.

### Worked Example

**User:** *"How many annual leaves does employee 1024 have left?"*

| Step | What happens |
|---|---|
| **Thought** | I don't have it, I need to look it up in the HR system. |
| **Action** | Calls the function `hr_lookup(employee_id=1024, field="leave")` |
| **Observation** | Returns *12 days remaining*. |
| **Thought** | I now have the figure, I can answer. |
| **Answer** | Employee 1024 has 12 annual leave days remaining. |

---

## 3. From ReAct to AI Agents

An **agent** is a system that uses an LLM to **decide its own control flow**. It reasons, chooses actions, uses tools, and pursues a goal **without step-by-step human guidance**.

> 🧮 **The formula:** **Prompt + Reasoning + Acting = Agent**

| Part | Comes from |
|---|---|
| **Prompt** | Zero-shot |
| **Reasoning** | Chain of thought |
| **Acting** | ReAct |

> 🔑 **ReAct builds on chain of thought:** it uses the same step-by-step reasoning, and adds actions to it.

---

## 4. LangChain: Chains

We can build agents using **LangChain**. The name comes from the idea of **chains connected together**.

### One Chain: `LLMChain`

`LLMChain` takes three parameters:

- **`llm`**: the LLM, which can be just the `OpenAI` function from LangChain.
- **`prompt`**: the `PromptTemplate` function, which takes `input_variables` and `template`.
- **`output_key`**: the name given to this chain's output.

```python
llm = OpenAI()

prompt_1 = PromptTemplate(
    input_variables=["input_1"],
    template="... {input_1} ...",
)

chain_1 = LLMChain(llm=llm, prompt=prompt_1, output_key="output_1")
```

### Connecting Chain 1 and Chain 2: `SequentialChain`

To connect chains we use `SequentialChain`. It takes the array of chains, plus **all** the input variables and **all** the output variables.

```python
prompt_2 = PromptTemplate(
    input_variables=["output_1"],
    template="... {output_1} ...",
)

chain_2 = LLMChain(llm=llm, prompt=prompt_2, output_key="output_2")

chain = SequentialChain(
    chains=[chain_1, chain_2],
    input_variables=["input_1"],
    output_variables=["output_1", "output_2"],
)
```

*Chain 2 reads chain 1's `output_key` as its input variable, which is what links them (added for flow).*

---

## 5. LangChain: Tools and Agents

### Step 1: Load the Tools

We define and connect tools with `load_tools`, which takes an array of tool names:

| Tool | Used for |
|---|---|
| `"serpapi"` | Searching. A **SerpAPI key** is needed. |
| `"wikipedia"` | Information. |
| `"llm-math"` | Mathematical equations. |

You can add more to the array.

```python
tools = load_tools(["serpapi", "wikipedia", "llm-math"], llm=llm)
```

### Step 2: Create the Agent

We use `initialize_agent`, which takes `tools`, `llm`, `agent` and `verbose`. Then we run it with `agent.run`, with the prompt inside.

```python
agent = initialize_agent(
    tools,
    llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    verbose=True,
)

agent.run("...")
```

> ⚠️ **Deprecated:** `initialize_agent` is now deprecated. The new function is `create_agent`.

### The New Way: `create_agent`

`create_agent` builds the same kind of ReAct agent in one call. It takes:

- **`model`**: the LLM, written as `"provider:model"` or passed as a chat model object.
- **`tools`**: the list of tools the agent can call.
- **`system_prompt`**: the instructions for the agent.

```python
from langchain.agents import create_agent

agent = create_agent(
    model="openai:gpt-4o-mini",
    tools=tools,
    system_prompt="...",
)
```

Two things change compared to `initialize_agent`:

| | `initialize_agent` (old) | `create_agent` (new) |
|---|---|---|
| **Agent type** | Chosen with `agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION` | Not needed, the reason and act loop is built in |
| **Running it** | `agent.run("...")` with a plain string | `agent.invoke(...)` with a list of messages |

```python
result = agent.invoke(
    {"messages": [{"role": "user", "content": "..."}]}
)

print(result["messages"][-1].content)   # the final answer
```

The result holds the whole conversation: the question, every tool call, every observation, and the final answer as the last message.

### How Modern LangChain Agents Run

Modern LangChain agents run on **LangGraph**: a **reason node** plus a **tool node**, **looping until done**. This is the ReAct loop from section 2.

### RAG as a Tool

We can also perform **RAG** in LangChain and assign it as a tool to an agent, using the `@tool` decorator.

```python
@tool
def rag_tool(query: str) -> str:
    """..."""
    ...
```

### Memory

For memory, we use the **same thread ID**.

---

## 6. Agents in LlamaIndex

We can also connect **LlamaIndex** as a tool to an agent, and create the agent inside LlamaIndex as well.

### Step 1: Convert the Query Engine Into a Tool

`QueryEngineTool.from_defaults` takes the engine, a name and a description.

```python
query_tool = QueryEngineTool.from_defaults(
    query_engine=query_engine,
    name="...",
    description="...",
)
```

### Step 2: Create the Agent

We use the `ReActAgent` function, which takes the tools, the LLM and a system prompt.

```python
agent = ReActAgent(
    tools=[query_tool],
    llm=llm,
    system_prompt="...",
)
```

So we can create agents inside LlamaIndex as well.

---

## 7. Two Dependent Tasks

What if we ask an agent to use **2 tools** for **2 tasks** where one depends on the other?

1. It performs **task A** first.
2. It uses the **output of task A** to perform the second task.
3. It **combines** the results and gives the output.

---

## 8. When to Use `create_agent` vs. LangGraph

| Situation | Use |
|---|---|
| One agent, few tools, and the model decides when to stop | `create_agent` |
| Memory, streaming, or approval on one tool | `create_agent` + **middleware** |
| Fixed steps that must run in order, multi-agents, retries, branching, multi-step approval | **LangGraph** |

*LangGraph is explained in a future masterclass.*

---

## 🔑 Key Takeaways

- **ReAct = Reason + Act.** Chain of thought reasons with no action, so it can be confidently wrong. ReAct can use tools and fetch facts before answering.
- **The ReAct loop:** Thought → Action → Observation, repeated until the answer is ready.
- **Agent:** a system where the LLM decides its own control flow. **Prompt + Reasoning + Acting = Agent.**
- **LangChain chains:** `LLMChain` for one step, `SequentialChain` to connect several.
- **LangChain agents:** `load_tools` to define the tools, `initialize_agent` (deprecated, replaced by `create_agent`) to build the agent.
- **LlamaIndex agents:** turn a query engine into a tool with `QueryEngineTool.from_defaults`, then build the agent with `ReActAgent`.
- **Choosing:** `create_agent` for a simple agent, add middleware for memory, streaming or approval, and LangGraph for fixed order, multi-agent, retries and branching.
