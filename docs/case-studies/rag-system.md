# Experimental RAG system for community messages

## Status

The source corpus, chunking, SQLite index, retrieval functions, and local BalasGPT context integration are implemented and tested. Production population, retrieval-quality evaluation, automated curation, and long-term operation are not fully established. I do not present this as a finished production RAG service.

## Problem

BalasGPT has access to a large community history: approximately 504,000 Discord messages and 246,000 Minecraft messages. Passing that history directly to a language model is impossible and would produce poor context. I needed a retrieval layer that could select recent channel context, a speaker's history, and potentially relevant older messages while preserving source and identity metadata.

## Approach

```mermaid
flowchart LR
    A[Discord and Minecraft messages] --> B[Normalized corpus]
    B --> C[Chunks and metadata]
    C --> D[SQLite search and embeddings]
    D --> E[Retrieval functions]
    E --> F[BalasGPT context block]
```

The corpus layer reads both message sources through a shared shape. Chunking keeps source, channel, author, player, and time metadata attached to the text. SQLite stores the chunks, optional full-text search, and compact numeric representations used for similarity search.

The current embedding is a deterministic 384-dimensional feature hash. It is inexpensive, works without a GPU or external embedding API, and makes tests reproducible. It is also much less semantically capable than a learned embedding model. I chose it as a working baseline so the storage, filtering, and integration contracts could be built before committing to a model and production infrastructure.

Retrieval supports recent channel messages, recent messages from a user, metadata filters, and similarity search. BalasGPT has an asynchronous adapter that turns the results into a bounded context block and degrades gracefully when retrieval is unavailable.

## How AI was used

Agents implemented parts of the corpus adapter, chunker, schema, feature-hash baseline, retrieval functions, bot adapter, and tests. I defined the required context sources, metadata boundaries, deterministic fallback, and incomplete-status wording. I also separated building the retrieval path from claiming that it improves answer quality, because that requires evaluation rather than implementation evidence.

## Verification

Focused tests cover schema creation, deterministic embeddings, retrieval helpers, metadata filters, recent-context behavior, and graceful failure in the bot adapter. The builder can create and rebuild the local RAG tables. These checks prove that the pipeline functions locally. They do not establish retrieval relevance across the full corpus or improvement in chatbot answers.

## Current limitations

The production index is not established by the public evidence. There is no measured retrieval benchmark, no comparison against a neural embedding model, and no sustained latency or quality monitoring. Automated daily curation with a separate model remains planned. Identity coverage is partial, so user-specific retrieval must remain conservative. The next meaningful milestone is an evaluation set with real questions, expected evidence, retrieval metrics, and privacy review.