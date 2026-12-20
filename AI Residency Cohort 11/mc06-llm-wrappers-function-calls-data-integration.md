# 🔌 MC06: Building LLM Wrappers, Function Calls, and Data Integration

> **An LLM can't remember your last message and can't tell you today's weather. How do we give it memory and access to live data?**

**Session resources**

- [Session page](https://decodingdatascience.com/openai-august2026/)
- [Weather LLM wrapper notebook](https://github.com/Decoding-Data-Science/airesidency/blob/main/Weather_LLM_wrapper_c11.ipynb)
- [Playground to SDK notebook](https://github.com/Decoding-Data-Science/airesidency/blob/main/Copy_of_Final_MC06_Playground_to_SDK_2026_08_22_2.ipynb)

---

## 1. Chat History: Giving the Chatbot Memory

### The Problem

**LLMs are stateless.** The model does not remember previous messages on its own, so in a chat with multiple messages it has no context unless we give it the conversation so far.

### The Fix: A `history` Variable

- Previous messages from **both the user and the AI** are stored in a variable called `history`.
- Every new message (user or AI) is **appended** to `history`.
- On each turn, the AI processes the **current message together with the stored history**, which is how it gives coherent, in-context responses.

This was demonstrated in code using **Gradio** and **OpenAI**.

> 🔑 **Why it matters:** without the history, every message looks like the start of a brand new conversation to the model.

---

## 2. Why an LLM Can't Tell You the Weather

If we ask an AI *"What is the weather in Lebanon?"*, it won't give us an answer, for two reasons:

1. It **doesn't have access to live data**.
2. Each model has a **knowledge cutoff**.

### Knowledge Cutoff

A **knowledge cutoff** is the date of the latest information included in an AI's training data.

**Example:** for GPT 5.5 the knowledge cutoff is December 2025, so for everything after December 2025 it has to look it up.

---

## 3. The Solution: Wrap the LLM with Tools

**Wrap the LLM with tools and functions it can use.** An LLM needs a **wrapper** to connect it to live databases or APIs.

**Example:** a `get_weather` tool. The LLM can use it to get the live weather through the **OpenWeather API**.

### JSON

**JSON** is the format used for data communication across different platforms and systems. Here it shows up in two places:

- The data source **returns its result as JSON**.
- In the **OpenAI Playground**, we can **add a function in JSON format**.

---

## 4. How Function Calling Works

**Worked example:** *"Is it hot in Dubai?"*

1. The question **triggers the LLM**, which works out the user's intent.
2. The LLM makes a **function call**, passing parameters like the **location**.
3. The function reaches the **data source** (the OpenWeather API).
4. The data source **returns JSON**.
5. The JSON goes **back to the LLM**, which returns a human-readable answer: *"Yes, it's 40 degrees."*

> 🔑 **The model is used twice:** once for the **function call** (understanding the intent) and once for **generating the answer**. These two steps can use the same LLM or two different LLMs.

---

## 5. How Does the LLM Know When to Use a Tool?

The **system prompt** helps the LLM determine when to use tool calls.

- The LLM recognizes that the user wants to know the weather, so it uses the tool.
- The system prompt specifies to use the tool whenever **weather-related data is requested**, data is needed, and the model **does not know the answer**.

### Questions About the Period Before the Knowledge Cutoff

If we ask the model about the weather during a period **before** its knowledge cutoff:

1. First, let it check whether the data is available in its **training data**.
2. If not, **then** use the tool call.

---

## 6. Weather Chatbot Demo: How It's Put Together

The demo was a weather chatbot built with **Python** and **OpenAI**. It is the idea from sections 3 to 5 turned into a working system: an LLM in the middle, wrapped so it can reach live weather data.

### The Building Blocks

| Block | What it is | Its job |
|---|---|---|
| **The LLM** | The OpenAI model | Understands the question and writes the final answer |
| **The tool** | A function that talks to the **OpenWeather API** | Fetches the live weather for a location |
| **The tool description** | A definition of the function in **JSON** | Tells the LLM that the tool exists and that it needs a location |
| **The system prompt** | Instructions for the bot | Tells the LLM when to use the tool |
| **The wrapper** | The code around the LLM | Passes messages and data between the user, the LLM and the tool |
| **The interface** | **Gradio** | The chat window the user types into |

> 🔑 **The key design idea:** the LLM never talks to OpenWeather itself. It only *asks* for the tool to be used. The wrapper is what actually runs the tool and hands the result back.

### How It Was Built, Step by Step

The bot was built in stages, each one adding one piece:

1. **Mock outputs first.** A **mock output** is a made-up weather result standing in for the real one. It lets us see the whole flow working (question → function call → answer) before any real data source is connected.
2. **Handle the JSON.** The weather data comes back as JSON, so the next piece is reading that structure.
3. **Connect the real OpenWeather API.** The mock is swapped for the live data source, using an **API key**.
4. **Extract only what's needed.** The JSON response contains a lot of information. We pull out just the parts the bot needs, such as the **temperature** and the **weather description**, and pass those to the LLM.

### The Roles in the Conversation

Every message in the end-to-end flow belongs to one of four roles:

| Role | Who is speaking | In the weather bot |
|---|---|---|
| **system** | The developer's instructions | "You are a weather bot, use the tool for weather questions" |
| **user** | The person asking | *"Is it hot in Dubai?"* |
| **assistant** | The LLM | First the request to call the weather tool, later the final answer |
| **function** | The tool's result | The weather data that came back for Dubai |

Read top to bottom, the four roles are the same flow as in section 4: the **system** sets the rules, the **user** asks, the **assistant** asks for the tool, the **function** brings back the data, and the **assistant** answers.

---

## Key Takeaways

- **LLMs are stateless**: keep a `history` of user and AI messages and send it along with each new message.
- An LLM alone can't give real-time information because it has **no live data access** and a **knowledge cutoff**.
- The fix is to **wrap the LLM with tools** (like `get_weather` on the OpenWeather API).
- **Function calling flow:** LLM → function call → data source → JSON → LLM → answer. The model is used **twice**.
- The **system prompt** tells the LLM when to reach for a tool.
- **JSON** is the common format for both the function definition and the data coming back.
