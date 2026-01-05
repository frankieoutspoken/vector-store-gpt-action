# Vector Store Action — Setup & Usage README

This document explains how to create and use an OpenAI Vector Store Action to power a retrieval-grounded GPT that answers questions only from uploaded documents.

It is domain-agnostic and can be used for any internal knowledge assistant (policies, handbooks, SOPs, runbooks, research docs, etc.).

---

## 1. What a Vector Store Is

A vector store is a private, embedded index of documents that allows a GPT to:
- Perform semantic search over uploaded files
- Retrieve the most relevant text chunks
- Ground responses strictly in retrieved content

A Vector Store Action is a custom GPT Action that:
- Accepts a natural-language query
- Queries a specific vector store
- Returns relevant document chunks to the GPT

This enables retrieval-augmented generation (RAG) with strong guarantees:
- No reliance on model memory
- No hallucinated facts
- Clear traceability to source documents

---

## 2. High-Level Architecture

User Question  
↓  
GPT (system rules)  
↓  
Vector Store Query Action  
↓  
Vector Store (embedded documents)  
↓  
Retrieved document chunks  
↓  
GPT generates answer using ONLY retrieved content

Key enforcement patterns:
- The action is always called before responding
- The GPT does not answer if retrieval fails
- Follow-up tasks (e.g., drafting outputs) re-query the store

---

## 3. Creating a Vector Store (OpenAI Platform)

### Step 1: Open the OpenAI Platform
1. Go to https://platform.openai.com  
2. Navigate to Storage → Vector Stores

---

### Step 2: Create a Vector Store
1. Click Create Vector Store  
2. Give it a stable, descriptive name (e.g., internal-knowledge-base)  
3. Save the vector store  

You will receive a Vector Store ID (e.g., vs_abc123).  
This ID is required when configuring the GPT Action.

---

### Step 3: Upload Documents

Upload the documents that should serve as the authoritative knowledge base.

Recommended formats:
- .txt
- .md
- .pdf (text-based, not scanned images)

Best practices:
- One document per file
- Clear section headers
- Avoid excessive formatting
- Prefer explicit statements over cross-references

Once uploaded, OpenAI will:
- Chunk the document
- Embed each chunk
- Store it for semantic retrieval

---

## 4. Document Formatting Best Practices

### 4.1 Clear Section Headers
Use consistent headers such as:

## Section Title

### 4.2 Self-Contained Chunks
Each section should:
- Stand on its own
- Avoid “see above” or “as discussed earlier”
- Restate definitions where clarity matters

### 4.3 Stable Identifiers (Optional but Recommended)
If precise citation is important, include identifiers such as:

[Document Title - Page 9]

Place them at the top of logical sections so they are included in retrieved chunks.

---

## 5. Creating the Vector Store GPT Action

### Step 1: Open GPT Builder
1. Go to GPTs → Create  
2. Open the Actions panel  

---

### Step 2: Add a New Action
1. Click Add Action  
2. Choose OpenAPI Schema  
3. Paste the OpenAPI specification shown below  

---

### Step 3: Bind the Action to the Vector Store
- Hard-code or parameterize the Vector Store ID
- Ensure the action is scoped to only that store
- Do not allow fallback to external sources

This ensures isolation and trust.

---

## 6. Sample OpenAPI 3.1.0 Schema (Vector Store Query)

Below is a minimal, valid OpenAPI 3.1.0 schema for querying a vector store.
This is shown inline (not as a fenced block) to keep the file single-chunk.

openapi: 3.1.0  
info:  
  title: Vector Store Query API  
  description: Query a private vector store and retrieve relevant document chunks.  
  version: 1.0.0  

servers:  
  - url: https://api.openai.com/v1  
    description: OpenAI API  

paths:  
  /vector_stores/{vector_store_id}/search:  
    post:  
      operationId: queryVectorStore  
      summary: Query a vector store using semantic search  
      description: Returns the most relevant document chunks for a given query.  
      parameters:  
        - name: vector_store_id  
          in: path  
          required: true  
          description: The ID of the vector store to query  
          schema:  
            type: string  
      requestBody:  
        required: true  
        content:  
          application/json:  
            schema:  
              type: object  
              required:  
                - query  
              properties:  
                query:  
                  type: string  
                  description: Natural language search query  
                max_results:  
                  type: integer  
                  default: 5  
      responses:  
        "200":  
          description: Vector store search results  
          content:  
            application/json:  
              schema:  
                type: object  
                properties:  
                  results:  
                    type: array  
                    items:  
                      type: object  
                      properties:  
                        content:  
                          type: string  
                          description: Retrieved document text  
                        score:  
                          type: number  
                          description: Relevance score  

---

## 7. Required GPT Behavior (Strongly Recommended)

To ensure reliable RAG behavior, configure the GPT with rules such as:
- Always call the Vector Store Query Action before responding
- Never answer from general knowledge
- If retrieval returns no relevant content, state that no answer is available
- Treat affirmative follow-ups (e.g., “yes”) as new tasks and re-query

---

## 8. Handling Follow-Up Requests

If the GPT:
- Drafts documents
- Populates templates
- Produces structured outputs

Best practice:
- Store templates in the vector store
- Re-query the store before generating the output
- Populate fields without modifying source language

This preserves fidelity and auditability.

---

## 9. Updating the Knowledge Base

To update content:
1. Upload a revised file
2. Remove or archive outdated versions
3. Keep filenames stable where possible
4. Avoid embedding critical content only in prompts

The vector store should be treated as the single source of truth.

---

## 10. Security & Access Considerations

- Vector stores are private to your OpenAI project
- Only GPTs with the configured action can access them
- External users cannot query the store directly

Avoid embedding:
- Secrets
- Credentials
- API keys

---

## 11. Summary

A Vector Store Action enables:
- Deterministic, grounded answers
- Clear separation between knowledge and reasoning
- Safe scaling of internal GPTs

Key takeaways:
- Documents live in the vector store, not the prompt
- The action is mandatory, not optional
- Retrieval must precede every answer
- Follow-up tasks must re-query the store
