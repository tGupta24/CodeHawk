# CodeHawk — AI-Powered Code Review Platform

CodeHawk is an AI-powered code review platform that integrates with GitHub to automatically review pull requests using **Retrieval-Augmented Generation (RAG)** and large language models (LLMs).

Unlike conventional AI reviewers that analyze only the changed code, CodeHawk retrieves relevant context from the repository to generate more informed, context-aware review feedback directly within GitHub pull requests.

## Problem Statement

In collaborative software development, developers frequently raise pull requests that require manual review. With the growing use of AI-generated code, reviewing changes for bugs, security risks, and inconsistencies can become increasingly time-consuming.

Traditional AI-based reviews that rely only on a pull request diff may miss important dependencies and relationships across files.

CodeHawk addresses this problem by combining automated code review with repository-level context retrieval.

## Key Features

- **Automated Code Review:** Reviews pull requests when they are opened or updated.
- **GitHub Integration:** Uses GitHub webhooks and APIs to receive pull request events, fetch changes, and publish feedback.
- **Context-Aware Reviews:** Retrieves relevant code snippets from the repository using RAG.
- **Semantic Code Search:** Uses vector embeddings and Pinecone to retrieve relevant code beyond exact keyword matches.
- **Incremental Indexing:** Updates embeddings for changed files instead of rebuilding the entire repository index for every change.
- **Actionable Feedback:** Identifies potential bugs, security vulnerabilities, code quality issues, and missing tests.
- **Developer Workflow Integration:** Publishes review feedback directly on GitHub pull requests.

## System Architecture

```mermaid
flowchart TD
    A[GitHub Repository] --> B[Repository Indexing]
    B --> C[Code Chunking]
    C --> D[Embedding Model]
    D --> E[(Pinecone Vector Database)]
    F[Pull Request Opened or Updated] --> G[GitHub Webhook]
    G --> H[Fetch PR Diff]
    H --> I[Retrieve Relevant Code Context]
    E --> I
    H --> J[LLM Review Engine]
    I --> J
    J --> K[Structured Review Feedback]
    K --> L[GitHub Pull Request Comments]
    H --> M[Incremental Index Update]
    M --> E
```

## How It Works

### 1. Repository Indexing

The repository is fetched and its source code is divided into smaller chunks. Each chunk is converted into a vector embedding and stored in Pinecone with associated source file metadata.

### 2. Pull Request Detection

When a developer opens or updates a pull request, a GitHub webhook triggers the backend. The GitHub API is used to retrieve the changed files and their diffs.

### 3. Context Retrieval

CodeHawk performs semantic similarity search to retrieve relevant code chunks from the vector database. This provides additional context about related functions, dependencies, and existing implementation patterns.

### 4. AI-Powered Review

The pull request diff and retrieved context are passed to the LLM, which generates structured feedback covering potential bugs, security risks, code quality, and testing gaps.

### 5. Publish Review

The generated feedback is posted directly on the GitHub pull request through the GitHub API, allowing developers to review suggestions without leaving their existing workflow.

### 6. Incremental Indexing

The indexing pipeline handles added, modified, and deleted files by inserting, replacing, or removing the corresponding code embeddings. This avoids unnecessary full-repository re-indexing.

## Why RAG?

| Conventional LLM Review | CodeHawk's RAG-Based Review |
| --- | --- |
| Primarily analyzes the supplied diff | Uses the diff and retrieved repository context |
| May miss cross-file relationships | Can retrieve relevant code from other files |
| Limited by the context supplied to the model | Selectively retrieves relevant code chunks |
| May provide generic suggestions | Aims to provide repository-specific feedback |

RAG improves the information available to the model without requiring the entire repository to be included in every prompt. Review quality still depends on retrieval accuracy and the LLM; generated feedback should be validated by developers.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Next.js | Application and backend API routes |
| GitHub API | Repository access, pull request diffs, and review comments |
| GitHub Webhooks | Event-driven pull request processing |
| Pinecone | Vector storage and similarity search |
| Embedding Model | Semantic representation of source code |
| Large Language Model (LLM) | Context-aware review generation |
| RAG | Retrieval and augmentation of repository context |

## Example Review

Suppose a developer modifies an authentication function but forgets to update the code that calls it. A diff-only reviewer may not see the calling function. CodeHawk can retrieve relevant callers from the repository index and provide feedback about the potential mismatch.

Illustrative feedback:

> **Potential compatibility issue:** The updated authentication function expects an additional parameter, but an existing caller may still use the previous signature. Verify the affected call sites and update the associated tests.

## Engineering Highlights

- Designed an event-driven workflow using GitHub webhooks.
- Implemented a RAG pipeline for semantic retrieval of source code context.
- Used incremental vector index updates to reduce redundant embedding operations.
- Integrated AI-generated feedback into an existing developer workflow.
- Combined full-stack development, vector databases, API integration, and generative AI in a practical software engineering use case.

## Future Improvements

- Hybrid search and reranking for better context retrieval.
- Automated evaluation of review accuracy and retrieval relevance.
- Support for repository-specific coding guidelines.
- Duplicate review detection and feedback-based refinement.

## Author

**Tarun Gupta**  
B.Tech — Mathematics and Data Science  
MANIT Bhopal

---
CodeHawk is designed to assist developers with code review, not replace human reviewers.
