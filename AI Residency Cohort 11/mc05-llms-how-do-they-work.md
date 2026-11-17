# 🤖 LLMs: How Do They Work?

> **How does a model trained on web text end up writing like a human, and why can't we fully trust it?**

---

## 1. Open vs. Closed LLMs (Quick Recap)

| | **Open LLMs** | **Closed LLMs** |
|---|---|---|
| Access | Downloaded and run yourself | Used through the provider's service |
| Internet | Can work **offline** once downloaded | Need an **internet connection** |
| Why it matters | Useful for secure AI applications and avoiding data-transmission costs | Easier to start with |

---

## 2. What Is an LLM?

An **LLM (Large Language Model)** is a **neural network trained on vast text data to generate human-like language by predicting the next word**.

> 🔑 **In one line:** LLMs are giant **statistical prediction machines**.

### The One Fundamental Task: Predict the Next Word

1. Start with one word → the model predicts the **second** word.
2. Take the first and second words together → predict the **third** word.
3. Repeat, each time using everything generated so far.

**Worked example:** *"The sun is shining and the sky is ___"*

- Candidate next words: **blue**, **bright**, **falling**, …
- More than 100 candidate words come back, each with a **probability score**, and the best one is chosen.
- We know it's the best because the model was trained on (essentially) the whole web, so it has learned what word *normally* comes next.

---

## 3. A Short History

| Year | Milestone |
|---|---|
| **2018** | Origins of modern LLMs, starting with Google's **BERT** |
| **Nov 2022** | **ChatGPT** released to the public |

> 📜 **The turning point:** OpenAI took the risk of releasing ChatGPT publicly, while Google followed a more cautious strategy.

---

## 4. Training Data: What LLMs Learn From

- Training data has been open-sourced on **Hugging Face**: about **580 TB of curated web text**, and that's the *old* version.
- Newer versions are about **10× bigger**, because more data keeps getting added to the web.

### Example: GPT-3's Data Mix

| Source | Share |
|---|---|
| **Common Crawl** | 60% |
| Curated web text (WebText2) | 22% |
| Books (two sets, 8% each) | 16% |
| Wikipedia | 3% |

*Shares add up to ~101% because the GPT-3 paper rounds them.*

- GPT-3 was trained on **300 billion tokens** from these diverse text sources.
- Llama 3 was also discussed as an example of training-data composition.

### Common Crawl

As the name suggests, **Common Crawl** is a *crawler*: it scans the internet and provides free, massive archives of public web pages. It's open source, and it's basically **scraping**.

> ⚠️ **Data privacy & legality:**
> - There's an ongoing debate about using people's work without permission. For example, artist images were removed from Stable Diffusion's training data.
> - Web scraping may be technically possible, but it's **often illegal without permission**, and companies are increasingly adding measures to block it.

---

## 5. How Training Data Is Prepared

1. **Collection**: gather massive text datasets from books, websites, and more.
2. **Cleaning**: filter the raw data to remove errors, **duplicates**, and unwanted content, and structure it properly.
3. **Tokenize**: break the text into smaller pieces called **tokens** that the model can process (see section 7).

---

## 6. Hands-On: The FineWeb Dataset

**FineWeb** on Hugging Face is one of the older datasets that is still publicly available.

- **54.8 TB** of data, stored in **AWS S3** buckets, already cleaned and ready to use for research and learning.
- Stored in **Parquet** format, because the data is massive.
- Downloading the whole thing needs serious resources, so we only **view** a sample.

### Viewing It with Python + DataTrove

- Run in **Google Colab** using the **DataTrove** package.
- You need a **Hugging Face token (HF token)** to access the dataset.
- DataTrove's `ParquetReader` takes the **path** to the data and a **`limit`**. We limited it to **1,000 rows** for efficiency.
- Each row has a **`dump`** field telling you which Common Crawl dump it came from.

### Columns in Each Row

| Column | Meaning |
|---|---|
| `text` | The page text |
| `id` | Unique ID |
| `dump` | Which Common Crawl dump the row comes from |
| `url` | Source URL |
| `date` | Crawl date |
| `file_path` | S3 storage location of the source Common Crawl file |
| `language` | Predicted language |
| `language_score` | Confidence score between **0.0 and 1.0** of how likely the text is written in the predicted language |
| `token_count` | Number of tokens in the text (e.g. 717) |

---

## 7. Tokens & Tokenization

**Machines don't understand text.** Every piece of text has to become numbers.

A **tokenizer** splits text into pieces called **tokens**, then maps each piece to a unique number called a **token ID**.

### Worked Example: *"Many words map to one token, but some don't: indivisible."*

- With the GPT-4o / GPT-5 tokenizer (`o200k_base`), this phrase is **14 tokens**. Punctuation like `,` `:` `.` gets its own token.
- Many words map to one token, but **"indivisible"** is split in two, so it's **2 tokens**: `␣indiv` + `isible`. "indiv" exists as a piece on its own, so it's taken as one token.
- Each token is mapped to a number, e.g. `Many` → `12488`.

> 💡 Tokenization is still not perfect, but it's better than before: newer models (e.g. GPT-5) tokenize words better than older ones like GPT-3/3.5.

### Spaces Matter

| Text | Tokens | Token IDs |
|---|---|---|
| `Many␣` (space *after*) | 2 tokens: `Many` + `␣` | `12488`, `220` |
| `␣Many␣` (space *before*) | 2 tokens: `␣Many` + `␣` | `11048`, `220` |

- A space **before** a word is absorbed into the word's token, so `␣Many` is one token.
- A space **after** a word does *not* belong to it, so `Many␣` is two tokens.
- Conclusion: **`␣Many` ≠ `Many`**. They have different token IDs.

> 🧪 **Try it:** experiment with the tokenizer tool shared in the session.

---

## 8. Embeddings

After tokenization comes **embedding**.

An **embedding** is a **high-dimensional vector of numbers representing a token's semantic meaning**. Similar words get similar vectors.

- **king** and **queen** → close together (similar meaning)
- **king** and **banana** → far apart (different meaning)

This is what helps the model with prediction.

**Worked example:** *"Hello world"* (GPT-2 tokenizer)

- 2 tokens: `Hello` → `15496`, `␣world` → `995`
- Each token ID has an embedding: an array of numbers whose length equals the model's **number of dimensions**.
- The embeddings come from the LLM's own **embedding layer**: a lookup table with one row (vector) per token ID, learned during training. The tokenizer itself has no embedding model.

---

## 9. From RNNs to Self-Attention

### Before LLMs: RNNs

**RNNs (Recurrent Neural Networks)**: give it 4 words, and it could predict the 5th word properly.

### The Problem

With longer paragraphs, RNNs got **confused** and lost context.

**Worked example:** *"The robot dropped the ball because **it** was too heavy."*

- Here, **"it"** refers to **the ball**.
- An RNN predicting without the full sentence's context might take "it" to be **the robot**.

### The Fix: Self-Attention

The **self-attention mechanism** gives **weights** to every word and checks how each word **depends on every other word** in the sequence, so "it" can be linked back to "the ball".

> 📄 Explained in depth in the research paper **"Attention Is All You Need"**.

---

## 10. How LLMs Are Trained: Pre-training → Fine-tuning

| Stage | What happens | Data |
|---|---|---|
| **Pre-training** | Model learns general language patterns | Vast, **unlabeled** text corpus |
| **Fine-tuning** | Model is taught a specific skill | Smaller, **labeled** dataset |

### Pre-training → Base Model

We start with pre-training (everything covered above). The result is a **base model**: it knows a lot, but it's **terrible at following instructions**.

### Fine-tuning → Helpful Assistant

To turn the base model into a helpful assistant, it goes through several fine-tuning stages:

1. **Supervised fine-tuning (SFT)**: humans write example prompts and responses; the model is trained on them to answer questions and follow formatting rules.
2. **Preference tuning**: humans **rank** different answers. For example, when ChatGPT shows you two responses to choose from. This is **reinforcement learning**.
3. **Reasoning & domain tuning**: further training for specific strengths.
   - **Reasoning**: the model is trained on problems with checkable answers (e.g. math, code). Correct answers are rewarded (reinforcement learning), so it learns to think step by step before answering. This is how reasoning models are made.
   - **Domain**: the model is fine-tuned on specialized labeled data (e.g. medical, legal, or a company's own documents) so it performs better in that field.

---

## 11. Limitations: Why We Can't Fully Trust LLMs

### Hallucinations

A **hallucination** is when the model generates **plausible-sounding but factually incorrect or made-up content**.

- LLMs have **no built-in fact checker**, so they make things up when uncertain.
- They give an answer even when uncertain, to **avoid penalties**.

### Bias & Toxicity

Bias, toxicity, etc. come from the **data the model was trained on**.

> ⚠️ **Bottom line:** even as newer versions keep improving, LLMs can't be trusted completely. **Human oversight and fact-checking** are still needed.

---

## Key Takeaways

- An LLM is a **statistical prediction machine**: it predicts the next word, one word at a time, choosing from probability-scored candidates.
- It learns from **massive web data** (GPT-3: 300B tokens, 60% Common Crawl), prepared through **collection → cleaning → tokenization**.
- **Tokenizer** = text → tokens → token IDs. Spaces matter (`␣Many` ≠ `Many`).
- **Embeddings** turn tokens into vectors where similar meanings sit close together.
- **Self-attention** fixed the RNN problem of losing context in long text.
- **Pre-training** gives a base model; **fine-tuning** (SFT, preference tuning, reasoning & domain tuning) makes it a helpful assistant.
- **Hallucinations and bias** mean human oversight is always needed.
