# 📚 MC08: RAG using LlamaIndex

> **An LLM has never read your company's documents. How do we get it to answer questions about them anyway?**

---

## 1. The Limitations of LLMs

On their own, LLMs have four limitations:

- **Knowledge cutoff**
- **No citations**
- **Incorrect data**
- **Limited context window**

### The Problem

If we ask an LLM about *the HR policy of my company*, it won't know, because it has never seen my company's HR policy.

**The solution: RAG.**

---

## 2. What Is RAG?

**RAG** stands for **Retrieval-Augmented Generation**. Instead of relying only on what the model was trained on, we retrieve the **relevant data** from our own documents and give it to the LLM along with the question.

With RAG, the LLM receives three things:

1. The **system prompt**
2. The **query** (the question asked)
3. The **relevant data**

The LLM then returns a response to the user.

### Two Types of Data

The data we want the LLM to use comes in two types:

| | **Structured data** | **Unstructured data** |
|---|---|---|
| What it is | Data organized in a fixed format, like rows and columns | Data with no fixed format, mostly free text |
| Example | A database | Documents |
| How you find something in it | An exact lookup: you ask for a specific field and get a specific value | There is no field to look up. The answer sits somewhere inside the text, so you have to search by **meaning** |

### How This Fits RAG

- **Unstructured data is where RAG fits best.** A document like an HR policy has no columns to query, so we split it into chunks, embed them, and search by meaning. This is the whole pipeline in section 4, and it is what the rest of this session builds.
- **Structured data** already has an exact way to be queried, so it is usually fetched directly rather than chunked and embedded. This is closer to the function calling from MC06, where the LLM asks a tool for a specific piece of data.

> 🔑 **In short:** in both cases the goal is the same, getting the **relevant data** in front of the LLM. The type of data decides *how* we retrieve it.

---

## 3. Vector Embeddings

An **embedding** converts text into a series of numbers called a **vector**. An **embedding model** is what does the conversion.

- In vector embeddings, **similar meanings are grouped together**.
- This lets the system search for **related concepts and meanings**, not just matching keywords. That makes the search **semantic**.

### Dimensions

Each embedding model produces a fixed number of numbers per embedding, called its **dimensions**.

**Example:** OpenAI's `text-embedding-3-small` has **1536 dimensions**.

> 🧠 **How to picture it:** dimensions are like 2D and 3D, just with many more of them.

---

## 4. How RAG Works

RAG has two sides: preparing the data ahead of time, and answering a question when it arrives.

### Side 1: Indexing the Data

The documents are loaded into a **vector embedding index**, stored in a **vector store**. This happens in four steps:

1. **Load** the documents.
2. **Chunk** them. A big document needs to be split into smaller pieces.
3. **Embed** each chunk using an embedding model.
4. **Store** them. Each chunk is stored as one embedding inside the vector store.

> 📄 **PDFs that are images:** when a PDF is really an image of a page, **OCR (Optical Character Recognition)** is used to convert it into text first.

### Side 2: Answering a Query

**Worked example:** the user asks *"What is our leave policy?"*

1. The question is turned into an **embedded query** using the embedding model.
2. We **find what is similar** to it in the vector store.
3. We **retrieve** the similar snippets, which are the **chunks**.
4. The chunks are given to the LLM. This is the **relevant data** from section 2.
5. The LLM returns the response to the user.

---

## 5. Chunking

There are different **chunking strategies**. The one used here is **fixed chunking**, which is defined by two numbers: a **chunk size** and a **chunk overlap**.

### Why Overlap?

Because the chunk size is fixed, a chunk can be **cut off** in the middle of something. Setting an **overlap** makes sure there is a connection between the first chunk and the second chunk, so nothing is lost at the cut.

> 🔑 **Rule of thumb:** a standard chunk overlap is usually **15 to 20%**.

---

## 6. Seeing It in the OpenAI Playground

In the OpenAI Playground, we add our documents and click **attach**. It creates a **vector store**.

**What happened?** The documents were converted into vector embeddings and stored in a vector store.

### Changing a Vector Store

If any change is needed in a vector store, a whole **new indexing** happens and a **new vector store** is created.

---

## 7. Building RAG with LlamaIndex

To build a RAG system we can use frameworks such as **LlamaIndex**.

> ⚠️ **About API keys:** LlamaIndex itself doesn't require an API key, but we still need to provide the **LLM's API key**.

In LlamaIndex, you do three things:

**Step 1: Convert the documents into a vector store.** The documents are loaded from a folder, then turned into an index. This one line does the chunking, embedding and storing from section 4.

```python
from llama_index.core import SimpleDirectoryReader, VectorStoreIndex

documents = SimpleDirectoryReader("data").load_data()
index = VectorStoreIndex.from_documents(documents)
```

**Step 2: Wrap the vector store in a query engine.** The query engine is what handles a question: it embeds it, retrieves the similar chunks and passes them to the LLM.

```python
query_engine = index.as_query_engine()
```

**Step 3: Ask it a question.**

```python
response = query_engine.query("What is our leave policy?")
print(response)
```

### Settings

We can also add settings, some of them:

- **LLM**
- **Embedding model**
- **Chunk size**
- **Chunk overlap**

---

## 8. Evaluation

How do we test whether the answer our RAG system gives is correct? We do something called **evaluation**.

- A tool we can use for this is **LangSmith**.
- It is usually a combination of **LLM as a judge**, **deterministic checks**, and **human review**.

*Evaluation is explained properly in a later session.*

---

## Key Takeaways

- LLMs alone are limited by a **knowledge cutoff**, **no citations**, **incorrect data**, and a **limited context window**. They also don't know your private documents.
- **RAG** fixes this by giving the LLM the **system prompt + query + relevant data**.
- **Embeddings** turn text into vectors where similar meanings sit together, which makes search **semantic** rather than keyword-based.
- **Indexing:** load → chunk → embed → store in a vector store.
- **Querying:** embed the question → find similar chunks → retrieve them → give them to the LLM.
- **Chunk overlap** (usually 15 to 20%) keeps fixed-size chunks from losing meaning at the cut.
- **LlamaIndex** does this in a few lines: documents → index → query engine → question.
- **Evaluation** checks whether the RAG answers are actually correct.
