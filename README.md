# Indian Legal LLM Stack

End-to-end domain-specialized LLM stack for Indian legal question-answering: a custom evaluation benchmark, a RAG system over Supreme Court judgments, and a fine-tuned Qwen-2.5-7B specialized on Indian legal reasoning. Includes from-scratch implementations of the foundational Transformer and RAG papers as part of the system.

🚧 **Status:** Under active development. Started June 2026, target completion November 2026.

---

## Why this project

Indian legal text is a domain where general-purpose LLMs underperform: jurisdiction-specific terminology, citation conventions, the mix of English with Hindi/Sanskrit legal terms, and reasoning patterns shaped by Indian case law all differ substantially from the Western legal corpora most models are trained on. This project asks: what does it take to build a system that actually performs well on Indian legal QA, and how do different approaches (retrieval, fine-tuning, hybrid) compare on a rigorous benchmark?

---

## Goals

1. Build a rigorous, hand-curated evaluation benchmark for Indian legal reasoning (200+ questions across factual recall, citation, multi-document synthesis, and ambiguous queries)
2. Compare three approaches on this benchmark: production-grade RAG, LoRA fine-tuned LLM, and a hybrid (RAG + fine-tuned)
3. Publish the fine-tuned model, the evaluation dataset, and a long-form technical writeup
4. Build deep understanding by implementing two foundational papers from scratch as part of the stack: *Attention Is All You Need* (Vaswani et al., 2017) and *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (Lewis et al., 2020)

---

## To Be Repository structure

```
.
├── paper-1-transformer/  # From-scratch transformer, trained on legal text
├── paper-2-rag/          # From-scratch RAG implementation
├── data/                 # Corpus preparation, cleaning, chunking
├── eval/                 # Evaluation benchmark and harness
├── rag/                  # Production RAG pipeline (retrieval, reranking, generation)
├── finetune/             # LoRA / QLoRA / DPO fine-tuning
├── api/                  # FastAPI server + Docker config
├── notebooks/            # Exploration notebooks
└── docs/                 # Blog post drafts, architecture notes, writeups
```


