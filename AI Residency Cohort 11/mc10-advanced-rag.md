# 🚀 MC10: Advanced RAG

> **Basic RAG works until the PDF has a table in it. How do we make RAG handle messy documents, and how do we know when RAG is even the right tool?**

---

## 1. Parsing: When Basic RAG Breaks

*We already know RAG and how it works. This session starts from where it fails.*

### The Problem

Sometimes PDFs have **tables and charts** in them. When they are transformed into plain text and then chunked, the RAG system can return **incorrect data**.

### The Solution: Parsing

LlamaIndex has **LlamaParse**. It takes messy data and converts it into proper **Markdown**.

> ⚠️ **About API keys:** LlamaParse needs an API key, because internally the conversion costs money to run. They do have a **free plan**.

### Using LlamaParse

**Step 1: Convert the document to Markdown** using the `LlamaParse` function, then load the PDF.

```python
documents = LlamaParse(result_type="markdown").load_data("file.pdf")
```

`LlamaParse` also has other parameters, like **parsing instructions**. It works like a **system prompt for parsing**.

**Example instruction:** *"Translate to Arabic."*

```python
documents = LlamaParse(
    result_type="markdown",
    parsing_instruction="Translate to Arabic.",
).load_data("file.pdf")
```

**Step 2: Save the Markdown file** that was created.

**Step 3: Continue with the same RAG as before**, now on top of the clean Markdown.

---

## 2. LLM Optimization

As engineers, we need to see how we can **minimize the loss**, **use tokens effectively**, and so on. This is **LLM optimization**.

### Why It's Challenging

- It is difficult to separate the **relevant data** from the **irrelevant information**.
- Different scenarios require **distinct optimization approaches**.
- Measuring performance can be **non-intuitive and highly abstract**.
- Optimization **isn't always a linear process**.

### The Three Key Strategies

1. **Prompt engineering**
2. **RAG**
3. **Fine-tuning**

---

## 3. Two Ways to Optimize

| | What it's about |
|---|---|
| **Context optimization** | What the model **needs to know** |
| **LLM optimization** | How the model **needs to act** (its behavior) |

### The Optimization Chart

If we draw it as a chart, with **LLM optimization** on the X axis and **context optimization** on the Y axis:

| | **Low LLM optimization** | **High LLM optimization** |
|---|---|---|
| **High context optimization** | RAG | All of them |
| **Low context optimization** | Prompt engineering | Fine-tuning |

- **Prompt engineering** is at the bottom.
- **RAG** is above it.
- **Fine-tuning** is to the right of prompt engineering.
- **All** is above fine-tuning.

---

## 4. Choosing the Right Strategy

> 🔑 **The golden rule:** when making an engineering decision, always **start with prompt engineering**.

1. Start with **prompt engineering**.
2. **Evaluate** and identify the gap.
3. Pick the next strategy based on what the gap is:

| The gap | Type of optimization | Use | Example |
|---|---|---|---|
| The model needs **specific information** to perform a task | Context optimization | **RAG** | Researching through a document |
| There is a **specific style or format** the model needs to learn intuitively | LLM optimization | **Fine-tuning** | Learning a new language |

**In short:** if we need context, we use RAG. If we want the LLM to act in a specific way, we fine-tune.

---

## 5. Prompt Engineering Strategies

Strategies for optimization:

- Write **clear instructions**.
- Split complex tasks into **simpler subtasks**.
- Give the LLM **time to think** step by step.
- **Test changes systematically**.
- Provide **reference text** and **quality sample outputs**. This is **few-shot**.

### Prompting Techniques

| Technique | What it means |
|---|---|
| **Zero-shot** | We don't give any examples |
| **Few-shot** | We give a few examples in the prompt before the model answers |
| **Chain of thought** | The model is guided step by step through reasoning to arrive at a solution |

> 🧠 **On chain of thought:** reasoning models already have this built in. It is useful for all models and for complex tasks.

*Other techniques, including **ReAct**, are explained in a future session.*

---

## 6. The Trade-offs

### RAG

- For context, RAG can use **lots of tokens**.

### Fine-tuning

- Fine-tuning is **not good for adding new knowledge** to the base model.
- Fine-tuning can only be done on **open LLMs**, not closed LLMs.
- Open LLMs are usually about **6 months behind**. By the time we finish fine-tuning, a new LLM drops and we can be left behind. That is why fine-tuning isn't liked much by the community.
- Fine-tuning requires **lots of data**, properly cleaned, and proper training.

*Fine-tuning is explained in a future masterclass.*

---

## Key Takeaways

- Tables and charts in PDFs break basic RAG. **LlamaParse** fixes this by converting the document into clean **Markdown** first.
- **LLM optimization** is hard: relevant vs. irrelevant data, different scenarios, abstract measurement, and a non-linear process.
- The three strategies are **prompt engineering**, **RAG** and **fine-tuning**.
- **Context optimization** = what the model needs to know (RAG). **LLM optimization** = how the model needs to act (fine-tuning).
- **Golden rule:** start with prompt engineering, evaluate, find the gap, then choose.
- Prompting techniques: **zero-shot**, **few-shot** and **chain of thought**.
- Each strategy has its own use case. It depends on the need.
