# 🚀 MC11: Tokenization and Processing Data for Fine-Tuning

> **A fine-tuned model is only as good as the examples it was trained on. What does the model actually read, and how do we turn raw sources into a training set it can learn from?**

---

## 1. Fine-Tuning Starts With Data

During fine-tuning, the most important requirement is **data**. Not any type of data: **clean and trusted** data.

> ⚠️ **Nothing downstream fixes bad data:** more GPUs, bigger models, etc. will **not** correct a bad example.

---

## 2. Tokens: The Unit of AI

Models don't read words, they read **tokens**. More precisely, the model reads **numbers**: it receives **IDs** produced by the **tokenizer**.

A different model may split the same sentence differently.

> 🔑 **Tokens = the unit of AI.** Context, cost and quality are all measured in tokens.

| What | How tokens decide it |
|---|---|
| **1. Context** | Every model has a **context window** measured in tokens. |
| **2. Cost** | APIs bill **per token**, on both input and output. |
| **3. Quality** | Text such as code, URLs, rare words and non-English text **fragments into more pieces**. The model reasons on the fragments it sees, not on your intent. |

> 📏 **Rule of thumb:** count tokens **before** you budget context, money, or expectations.

---

## 3. How a Tokenizer Works

A tokenizer has **one fixed vocabulary**, learned from data **before training**.

There are different ways of building a vocabulary of useful text pieces:

1. **BPE** (Byte-Pair Encoding)
2. **WordPiece**
3. **Unigram**

> 🔑 **Rule:** use the tokenizer packaged with the **base model you will train**. One tokenizer per model: it ships with the weights.

---

## 4. Chat Templates

Each model has its own **chat template**, which lays out the three roles:

- **system**
- **user**
- **assistant**

> ⚠️ **If the format is broken, the model is broken.**

---

## 5. What Fine-Tuning Data Looks Like

Fine-tuning data is in **JSONL** format: **one JSON object per line**.

### Quality Beats Quantity

Data **quality** is always better than data **quantity**. This is explained in the **LIMA** paper, *"Less Is More for Alignment"* (2023).

### What "Quality" Means

- **Deduplicated**: no repeated examples.
- **Decontaminated**: test and evaluation questions are kept **out of the training set**.
- **No personal info or secrets.**
- **One format** across all examples.
- **Coverage** of the cases the model should handle.
- **Correct answers.**

---

## 6. The Data Pipeline: Raw Sources to Training Set

```
raw sources → clean → deduplicate → filter → format → tokenize & split → training set
```

| Step | What happens |
|---|---|
| **1. Validate** | Check every record. Broken lines fail, etc. |
| **2. Clean boilerplate** | Remove text that carries no signal, for example *"Sent from iPhone"*. |
| **3. Deduplicate** | Remove duplicates. |
| **4. Filter** | Drop off-topic content, safety issues, personal info, etc. |
| **5. Format** | Apply the model's **chat template** to **every** example. |
| **6. Tokenize and split** | Turn the formatted text into token IDs, mask the prompt (next section) and split the data. |

Steps 1 to 4 are the **data cleaning**. After them we have the training set, which is then formatted and tokenized.

> ⚠️ **New data means fine-tuning needs to be done again.**

---

## 7. The `-100` Trick: Learn the Answer, Not the Question

This happens in the last step, tokenize and split.

### The Problem

A training example is one sequence: the **prompt** (the question) followed by the **completion** (the answer). If the model were scored on every token of that sequence, it would be rewarded for reproducing the question as well as for writing the answer.

### The Solution: Mask the Prompt

Each token gets a **label**, which is the token the model is supposed to predict at that position. The **loss** is the error between the model's predictions and those labels.

- **Prompt tokens** get the label **`-100`**.
- **Completion tokens** keep their real token IDs as labels.

`-100` is a special value that is **ignored by the loss**. Any position labelled `-100` contributes nothing to the error, so it does not push the weights in any direction.

| Part of the example | Label | Counted in the loss? |
|---|---|---|
| Prompt tokens | `-100` | No |
| Completion tokens | their real token IDs | Yes |

The model still **reads** the prompt as context. It simply is not graded on it. The only thing it is graded on is the completion, given that prompt.

This masking is done by a **mask-prompt** function.

> 🔑 **Result:** the model learns to **answer**, not to **echo the question**.

---

## 8. Before You Press Train

Check that the data is decontaminated, and use **tiny smoke tests**.

- [ ] Schema validates.
- [ ] Chat template matches the **base model**.
- [ ] No exact or near duplicates.
- [ ] No personal information, API keys or secrets.
- [ ] Decontaminated: no test or evaluation questions in the training set.
- [ ] Length distribution fits the **context window**.

---

## 9. What Training Actually Does

A neural network learns by **minimizing loss**. Its nodes adjust their **weights** to get a lower loss, so training changes weights to reduce an **error signal**.

### Full Fine-Tune vs. LoRA

**LoRA** stands for **Low-Rank Adaptation**. It is a fine-tuning technique.

| | **Full fine-tune** | **LoRA** |
|---|---|---|
| **Original weights** | All weights are adjusted | Frozen |
| **What is trained** | The whole model | Small **A × B adapter matrices** |
| **Cost** | Lots of GPUs and lots of time | Only the small adapter is trained |

> 🧮 **The formula:** **adapter + clean data = fine-tuned model.** It is important that the data is clean.

---

## 🔑 Key Takeaways

- **Data first:** clean, trusted data is the main requirement of fine-tuning. Bigger hardware or models will not fix a bad example.
- **Tokens are the unit of AI:** context, cost and quality are all measured in them, so count tokens first.
- **One tokenizer per model:** use the one that ships with the base model's weights, and match its chat template exactly.
- **Quality over quantity** (LIMA, 2023): deduplicated, decontaminated, no personal info or secrets, one format, good coverage, correct answers.
- **Pipeline:** validate → clean boilerplate → deduplicate → filter → format → tokenize and split.
- **`-100` masking:** prompt tokens are ignored by the loss, so the model learns to answer instead of echoing the question.
- **LoRA** freezes the original weights and trains small adapter matrices, instead of adjusting every weight like a full fine-tune.
