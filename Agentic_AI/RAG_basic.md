# RAG: Retrieval-Augmented Generation
# RAG: রিট্রিভাল-অগমেন্টেড জেনারেশন

> **EN:** A technique where a language model retrieves relevant information from an external source *before* answering, instead of relying only on its training data.
>
> **বাংলা:** এমন একটি পদ্ধতি যেখানে ল্যাঙ্গুয়েজ মডেল উত্তর দেওয়ার *আগে* বাইরের উৎস থেকে প্রাসঙ্গিক তথ্য খুঁজে নেয়, শুধু প্রশিক্ষণের তথ্যের ওপর নির্ভর করে না।

---

## Table of Contents / সূচিপত্র

- [How It Works / কীভাবে কাজ করে](#how-it-works--কীভাবে-কাজ-করে)
- [Architecture / আর্কিটেকচার](#architecture--আর্কিটেকচার)
- [Why Use RAG / কেন RAG ব্যবহার করবেন](#why-use-rag--কেন-rag-ব্যবহার-করবেন)
- [Common Pitfalls / সাধারণ সমস্যা](#common-pitfalls--সাধারণ-সমস্যা)
- [RAG vs Fine-tuning / RAG বনাম Fine-tuning](#rag-vs-fine-tuning--rag-বনাম-fine-tuning)
- [Tools / টুলস](#tools--টুলস)
- [Minimal Example / সংক্ষিপ্ত উদাহরণ](#minimal-example--সংক্ষিপ্ত-উদাহরণ)
- [Glossary / শব্দকোষ](#glossary--শব্দকোষ)

---

## How It Works / কীভাবে কাজ করে

```
Index: Documents (PDFs, wikis, support tickets, code, etc.) are split into chunks and converted into embeddings, numeric vectors that capture meaning. These are stored in a vector database.
Retrieve: When a question comes in, it's embedded the same way, and the most similar chunks are fetched.
Augment: Those chunks are added to the prompt alongside the question.
Generate: The model answers using the retrieved text as grounding, often with citations.
```

| Step | English | বাংলা |
|------|---------|-------|
| 1. **Index** | Split documents (PDFs, wikis, tickets, code) into chunks and convert each into an embedding (a numeric vector that captures meaning). Store them in a vector database. | ডকুমেন্ট (PDF, উইকি, টিকেট, কোড) ছোট ছোট chunk-এ ভাগ করে প্রতিটিকে embedding-এ (অর্থ ধারণকারী সংখ্যার ভেক্টর) রূপান্তর করা হয় এবং ভেক্টর ডাটাবেসে রাখা হয়। |
| 2. **Retrieve** | Embed the user's question the same way and fetch the most similar chunks. | প্রশ্নকেও একইভাবে embedding করে সবচেয়ে মিল আছে এমন chunk-গুলো বের করা হয়। |
| 3. **Augment** | Add the retrieved chunks to the prompt along with the question. | খুঁজে পাওয়া chunk-গুলো প্রশ্নের সঙ্গে প্রম্পটে যুক্ত করা হয়। |
| 4. **Generate** | The model answers grounded in the retrieved text, often with citations. | মডেল ওই তথ্যের ভিত্তিতে উত্তর দেয়, প্রায়ই সূত্রসহ। |

---

## Architecture / আর্কিটেকচার

```mermaid
flowchart LR
    A[Documents<br/>ডকুমেন্ট] --> B[Chunking<br/>ভাগ করা]
    B --> C[Embedding Model<br/>এমবেডিং]
    C --> D[(Vector DB<br/>ভেক্টর ডাটাবেস)]
    Q[User Question<br/>প্রশ্ন] --> E[Embed Query<br/>প্রশ্ন এমবেড]
    E --> D
    D --> F[Top-K Chunks<br/>প্রাসঙ্গিক অংশ]
    F --> G[Prompt + Context<br/>প্রম্পট ও প্রসঙ্গ]
    Q --> G
    G --> H[LLM]
    H --> I[Answer<br/>উত্তর]
```

---

## Why Use RAG / কেন RAG ব্যবহার করবেন

| English | বাংলা |
|---------|-------|
| Access private or up-to-date data without retraining | নতুন প্রশিক্ষণ ছাড়াই ব্যক্তিগত বা সাম্প্রতিক তথ্য ব্যবহার করা যায় |
| Fewer hallucinations, since answers are grounded in sources | উত্তর উৎসভিত্তিক হওয়ায় ভুল তথ্য (hallucination) কমে |
| Answers are traceable to specific documents | উত্তর কোন ডকুমেন্ট থেকে এসেছে তা যাচাই করা যায় |
| Cheaper and easier to update than fine-tuning | fine-tuning-এর চেয়ে সস্তা এবং হালনাগাদ রাখা সহজ |

---

## Common Pitfalls / সাধারণ সমস্যা

- **Bad chunking / খারাপ chunking:** Too large loses precision, too small loses context.
  chunk বড় হলে নির্ভুলতা কমে, ছোট হলে প্রসঙ্গ হারায়।
- **Retrieval misses / সঠিক অংশ না পাওয়া:** If the right passage isn't found, the model guesses or answers poorly.
  সঠিক অংশ না পেলে মডেল আন্দাজ করে বা ভুল উত্তর দেয়।
- **Vector-only search / শুধু ভেক্টর সার্চ:** Can miss exact terms. Use **hybrid search** (vector + keyword) and a **reranker**.
  সুনির্দিষ্ট শব্দ মিস হতে পারে। তাই **hybrid search** (ভেক্টর + কীওয়ার্ড) ও **reranker** ব্যবহার করুন।
- **Too much context / অতিরিক্ত প্রসঙ্গ:** Stuffing many chunks dilutes answer quality.
  অনেক chunk ঢোকালে উত্তরের মান কমে যায়।

---

## RAG vs Fine-tuning / RAG বনাম Fine-tuning

| | RAG | Fine-tuning |
|---|-----|-------------|
| **Best for / উপযোগী** | Fresh or private knowledge / নতুন বা ব্যক্তিগত তথ্য | Style, tone, format, behavior / ভাষাশৈলী, ফরম্যাট, আচরণ |
| **Updating data / ডেটা হালনাগাদ** | Easy: re-index / সহজ: পুনরায় ইনডেক্স | Hard: retrain / কঠিন: আবার প্রশিক্ষণ |
| **Citations / সূত্র** | Yes / হ্যাঁ | No / না |
| **Cost / খরচ** | Lower / কম | Higher / বেশি |

---

## Tools / টুলস

- **Vector stores / ভেক্টর স্টোর:** pgvector, Pinecone, Weaviate, Qdrant, Chroma
- **Frameworks / ফ্রেমওয়ার্ক:** LangChain, LlamaIndex

---

## Minimal Example / সংক্ষিপ্ত উদাহরণ

A pseudo-code sketch (not tied to any library).
লাইব্রেরি-নিরপেক্ষ একটি সিউডো-কোড স্কেচ।

```python
# 1. Index / ইনডেক্স
chunks = split(documents, size=500, overlap=50)
vectors = [embed(c) for c in chunks]
db.add(chunks, vectors)

# 2. Retrieve / খুঁজে আনা
q_vec = embed(question)
top_chunks = db.search(q_vec, k=5)

# 3. Augment / যুক্ত করা
prompt = f"""Answer using only the context below.
Context:
{top_chunks}

Question: {question}"""

# 4. Generate / উত্তর তৈরি
answer = llm(prompt)
```

---

## Glossary / শব্দকোষ

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| Embedding | Numeric vector representing meaning | অর্থ ধারণকারী সংখ্যার ভেক্টর |
| Chunk | A small piece of a document | ডকুমেন্টের ছোট অংশ |
| Vector DB | Database for similarity search over embeddings | embedding-এর মিল খোঁজার ডাটাবেস |
| Top-K | The K most similar results | সবচেয়ে মিল আছে এমন K সংখ্যক ফলাফল |
| Reranker | Model that re-orders results by relevance | প্রাসঙ্গিকতা অনুযায়ী ফলাফল নতুন করে সাজানো মডেল |
| Hallucination | Confident but incorrect model output | মডেলের আত্মবিশ্বাসী কিন্তু ভুল উত্তর |
| Hybrid search | Vector search combined with keyword search | ভেক্টর ও কীওয়ার্ড সার্চের সমন্বয় |
