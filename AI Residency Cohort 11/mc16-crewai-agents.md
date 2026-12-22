# 🚀 MC16: CrewAI Agents

> **One big prompt that does everything is a big trade-off. What if we split the work across a crew of agents, each with its own role?**

---

## 1. Why a Crew?

### The Problem

**One big prompt** that has to do everything is a big trade-off.

### The Solution

**Multiple agents**, each one responsible for its own part of the work.

---

## 2. What Is CrewAI?

**CrewAI** is an open-source Python framework for building **teams of AI agents**, called **crews**. Each agent is given a **role**, a **goal** and a **backstory**, is assigned **tasks**, and the agents work together to complete them.

> ⚠️ **Not built on LangChain:** early versions of CrewAI used LangChain underneath, but today CrewAI is a **standalone framework**, independent of LangChain.

---

## 3. The Building Blocks

Building a crew is always the same four steps:

1. **Create the agents.**
2. **Create the tasks**, one task per agent.
3. **Assemble the crew.**
4. **Run the crew.**

### Agent

We use the `Agent` function to define an agent.

| Parameter | What it is |
|---|---|
| `role` | The agent's role in the crew |
| `goal` | What the agent is trying to achieve |
| `backstory` | The background that shapes how the agent behaves |
| `tools` | The tools the agent can use |
| `llm` | The LLM the agent runs on |

### Task

For each agent we assign a task: **1 task per agent**. The function is `Task`.

| Parameter | What it is |
|---|---|
| `description` | What has to be done |
| `expected_output` | What the result should look like |
| `agent` | The agent the task is assigned to |

### Crew

After defining the agents and their tasks, we assemble the crew with the `Crew` function.

| Parameter | What it is |
|---|---|
| `agents` | The list of agents |
| `tasks` | The list of tasks |
| `process` | How the tasks run. It can be sequential, using `Process.sequential` |
| `verbose` | Whether to print what the crew is doing |

### Kickoff

We start the crew with `crew.kickoff`, which takes `inputs`. This is where we pass the **topic**.

---

## 4. What Makes a Crew Do a Better Job

Three things are important:

1. **Tools**
2. **Memory**
3. **Knowledge**

For tools, we install the CrewAI tools package:

```bash
pip install crewai crewai-tools
```

---

## 5. Worked Example: A Research and Writing Crew

A crew of two agents. The **researcher** searches for information about a topic, then the **writer** turns that research into a short article. The topic is passed in at kickoff.

### Step 1: Create the Agents

```python
from crewai import Agent, Task, Crew, Process
from crewai_tools import SerperDevTool

search_tool = SerperDevTool()   # web search, needs a SERPER_API_KEY

researcher = Agent(
    role="Researcher",
    goal="Find accurate and recent information about {topic}",
    backstory="You are a careful researcher who checks facts before reporting them.",
    tools=[search_tool],
    llm=llm,
)

writer = Agent(
    role="Writer",
    goal="Write a clear, short article about {topic}",
    backstory="You are a writer who explains technical topics in simple language.",
    tools=[],
    llm=llm,
)
```

### Step 2: Create the Tasks

One task per agent.

```python
research_task = Task(
    description="Research {topic} and collect the most important facts.",
    expected_output="A bullet list of the 5 most important facts about {topic}.",
    agent=researcher,
)

writing_task = Task(
    description="Using the research, write a short article about {topic}.",
    expected_output="An article of 3 paragraphs about {topic}.",
    agent=writer,
)
```

### Step 3: Assemble the Crew

```python
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, writing_task],
    process=Process.sequential,   # research first, then writing
    verbose=True,
)
```

### Step 4: Run the Crew

```python
result = crew.kickoff(inputs={"topic": "AI agents"})
print(result)
```

The value of `topic` replaces every `{topic}` in the agents and tasks. Because the process is sequential, the tasks run in the order they are listed: the researcher's output is passed on to the writer.

---

## 🔑 Key Takeaways

- **Why:** one big prompt is a big trade-off, so the work is split across multiple agents.
- **CrewAI:** a standalone framework for building crews of role-based agents.
- **Agent:** `Agent(role, goal, backstory, tools, llm)`.
- **Task:** `Task(description, expected_output, agent)`, one task per agent.
- **Crew:** `Crew(agents, tasks, process, verbose)`, with `Process.sequential` to run tasks in order.
- **Run:** `crew.kickoff(inputs={"topic": ...})`.
- **To do a better job:** tools, memory and knowledge.
