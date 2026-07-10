# LLM-BRAIN

LLM-WIKI main link LLM-WIKI-KARPATHY-LINK | (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f#file-llm-wiki-md)
The best way to think about Wiki LLM is not as another chatbot or RAG application. It's an AI Knowledge Operating System where the LLM continuously builds and maintains your knowledge instead of answering from raw documents every time.

The central idea is not another RAG system, but a persistent, LLM-maintained knowledge operating system where knowledge continuously compounds instead of being rediscovered for every query.

## My understanding is:

Raw sources remain immutable. Articles, books, PDFs, meeting notes, images, transcripts, etc. are the source of truth and are never modified.

The wiki becomes the primary knowledge layer. Instead of searching raw documents every time, the LLM continuously builds and maintains an interconnected markdown wiki (ideal for Obsidian or Git).

Knowledge compounds over time. Every new source updates existing entity pages, concept pages, summaries, comparisons, timelines, and cross-links rather than creating isolated summaries.

The LLM acts as the knowledge engineer. It performs summarization, synthesis, contradiction detection, cross-referencing, indexing, filing, and maintenance while the human focuses on selecting sources and asking questions.

The schema (AGENTS.md / CLAUDE.md) defines behavior. It specifies directory structure, conventions, workflows, ingestion rules, naming, metadata, and maintenance policies so the LLM behaves consistently across sessions.

Three core operations exist:
Ingest → Read new sources and update multiple wiki pages.
Query → Answer questions from the curated wiki rather than raw files.
Lint → Periodically improve the wiki by finding stale information, contradictions, missing links, orphan pages, and research gaps.

Two important system files:
index.md for navigating content.
log.md for chronological history of ingests, queries, and maintenance.

Search is optional. 

Initially the index is sufficient; later, tools like qmd or hybrid BM25/vector search can be added as the wiki grows.
Everything is markdown + Git. This provides versioning, branching, history, collaboration, and compatibility with tools like Obsidian, Dataview, and Marp.

A typical workflow looks like this:

                NEW INFORMATION
                       │
        PDFs • Articles • Videos • Books
       Meetings • GitHub • Slack • Notes
                       │
                       ▼
            RAW SOURCES (Immutable)
                       │
             "Ingest this document"
                       │
                       ▼
            LLM Knowledge Engineer
     ┌──────────────────────────────┐
     │ Reads                        │
     │ Summarizes                   │
     │ Extracts entities            │
     │ Creates concepts             │
     │ Updates pages                │
     │ Adds citations               │
     │ Detects contradictions       │
     │ Builds links                 │
     └──────────────────────────────┘
                       │
                       ▼
             WIKI (Markdown Vault)
        Entities • Concepts • Topics
      Timelines • Comparisons • Index
             Everything Linked
                       │
                       ▼
               Ask Questions
                       │
                       ▼
        LLM answers from the Wiki
      instead of rediscovering knowledge

## Daily usage

Imagine you're researching AI agents.

### Day 1

You clip an article about MCP.

Ingest:
Understanding MCP Architecture.md

The LLM automatically:

- Creates MCP.md
- Updates AI Agents.md
- Creates Protocols.md
- Links to existing pages
- Updates index.md
- Records the ingest in log.md

###Day 5

You read another paper about Agent2Agent.
```
Ingest:
Google Agent2Agent.pdf
```
Instead of creating another isolated summary, the LLM:

- Updates MCP.md
- Creates Agent2Agent.md
- Adds a comparison page
- Notes similarities
- Notes differences
- Updates architecture pages

The wiki becomes richer.

### Day 30
You ask

```Compare MCP vs Agent2Agent vs ACP.```

The LLM doesn't search 30 PDFs.

Instead it reads
```
MCP.md
Agent2Agent.md
ACP.md
Protocols.md
Comparison.md
```
and produces an answer.

If it's a useful comparison, that comparison itself becomes another wiki page.

Knowledge compounds.
      
