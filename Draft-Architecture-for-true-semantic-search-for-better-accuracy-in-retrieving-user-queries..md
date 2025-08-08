
# Architecture: Semantic Intent Detection Subsystem

*   **Status:** Proposed
*   **Author:** Gemini
*   **Last Updated:** August 7, 2025

## 1. Overview

This document outlines the architecture for the Semantic Intent Detection subsystem. The primary goal of this system is to allow end-users to interact with the application using natural language. Instead of clicking buttons, a user can type a query (e.g., "I need to bill client X"), and the system will intelligently map this query to the most relevant internal action (e.g., `create_invoice`).

This system is designed to be resilient, scalable, and responsive, ensuring that this powerful feature does not compromise the performance of the main application.

## 2. Goals and Non-Goals

### Goals

*   **High Accuracy:** The system must accurately map user queries to the correct internal actions, even when there are no shared keywords.
*   **Real-time Performance:** User search queries must return results nearly instantly (< 200ms).
*   **API Responsiveness:** The process of creating embeddings for new labels must not block the main API thread or slow down user-facing operations.
*   **Resilience:** The system must be able to handle temporary failures (e.g., the embedding service is down) and recover gracefully.
*   **Scalability:** The architecture should be able to scale to handle a large number of actions and a high volume of user queries.
*   **Technology Agnostic Queue:** The queuing system should be usable by other current and future microservices, regardless of programming language.

### Non-Goals

*   **Building Custom ML Models:** We will leverage pre-trained, open-source sentence-transformer models.
*   **Full Conversational AI:** This system is for one-shot intent detection, not for multi-turn chatbot-like conversations.
*   **Multi-language Support (Phase 1):** The initial implementation will focus on English.

## 3. High-Level Architecture

The system is designed using a polyglot microservice architecture. This allows us to use the best technology for each job: Java/Quarkus for robust enterprise logic and Python for its mature Machine Learning ecosystem. A message queue decouples the components for resilience and responsiveness.

```mermaid
C4Context
  title System Architecture - Semantic Intent Detection Subsystem

  Enterprise_Boundary(b0, "Your B2B SaaS Platform") {
    System(quarkus_app, "Quarkus Backend", "Java, Main Business Logic, API")
    System(fast_api_app, "Embedding Service", "Python, FastAPI, Sentence Transformers")
    SystemDb(es, "Elasticsearch", "Search & Analytics Engine")
    SystemQueue(rabbitmq, "RabbitMQ", "Message Broker / Job Queue")

    SystemDb(mariadb, "MariaDB", "Primary Application Database")
    System_Ext(keycloak, "Keycloak", "Authentication Service")
    System_Ext(user_browser, "User's Browser", "Web Client")
  }

  Rel(user_browser, quarkus_app, "Makes API calls")
  Rel(quarkus_app, keycloak, "Validates JWT")
  Rel(quarkus_app, mariadb, "Reads/Writes App Data")
  Rel(quarkus_app, es, "Performs kNN Search Queries")
  Rel(quarkus_app, rabbitmq, "Publishes & Consumes Jobs")
  Rel(quarkus_app, fast_api_app, "Requests Embeddings (via REST)")
```

### Component Responsibilities

*   **Quarkus Backend:** The main application. It handles all user API requests, business logic, and database persistence. It acts as both a **Producer** and **Consumer** for the job queue.
*   **Embedding Service:** A small Python/FastAPI microservice. Its sole responsibility is to generate vector embeddings from text using a sentence-transformer model.
*   **RabbitMQ:** A message broker that manages the queue for background jobs (embedding creation). It decouples the main API from the time-consuming embedding process.
*   **Elasticsearch:** The search engine. It stores the action labels and their corresponding vector embeddings and performs the high-speed k-Nearest Neighbor (kNN) semantic search.
*   **MariaDB:** The primary "source of truth" database. It stores all application data, including a backup of the generated embeddings.

## 4. Core Technologies

| Technology | Role | Justification |
| :--- | :--- | :--- |
| **Quarkus (Java)** | Main Application Backend | Robust, high-performance, enterprise-grade framework for our core business logic. |
| **Python / FastAPI** | Embedding Microservice | Access to the best-in-class, most performant ML libraries (`sentence-transformers`). FastAPI is fast and simple for building the service. |
| **`sentence-transformers`** | ML Model Library | State-of-the-art library for creating high-quality semantic embeddings. We will use the `all-MiniLM-L6-v2` model for its excellent balance of speed and accuracy. |
| **RabbitMQ** | Message Queue | A mature, language-agnostic, and feature-rich message broker. Perfect for the task queue pattern and provides high resilience through message persistence. |
| **Elasticsearch** | Search Engine | Industry standard for search. Provides powerful and fast kNN vector search capabilities required for semantic matching. |
| **MariaDB**| Primary Database | The existing relational database and source of truth for all application data. |

## 5. Detailed Workflows

### 5.1 Real-time: Creating a New Label (Asynchronous)

To ensure the API remains fast, the computationally expensive process of creating an embedding is handled asynchronously in the background.

```mermaid
sequenceDiagram
    title Workflow: Creating a New Label

    participant User
    participant Quarkus_API as "Quarkus API Endpoint"
    participant MariaDB
    participant RabbitMQ
    participant Quarkus_Consumer as "Quarkus BG Worker"
    participant FastAPI_Service as "Embedding Service"
    participant Elasticsearch

    User->>+Quarkus_API: POST /actions (label="New Label Text")
    Quarkus_API->>+MariaDB: INSERT action (text="New Label Text")
    MariaDB-->>-Quarkus_API: Returns newAction (id=123)
    Quarkus_API->>+RabbitMQ: Publish Job (actionId=123, labelText="...")
    RabbitMQ-->>-Quarkus_API: Acknowledge Publish
    Quarkus_API-->>-User: 201 Created (actionId=123)

    Note right of RabbitMQ: Job is now queued.<br/>The following happens in the background.

    RabbitMQ->>+Quarkus_Consumer: Push Job (actionId=123)
    Quarkus_Consumer->>+FastAPI_Service: POST /create-embedding (text="...")
    FastAPI_Service-->>-Quarkus_Consumer: Returns embedding vector [0.1, ...]
    Quarkus_Consumer->>+MariaDB: UPDATE action SET embedding=[...] WHERE id=123
    MariaDB-->>-Quarkus_Consumer: OK
    Quarkus_Consumer->>+Elasticsearch: INDEX document (id=123, text="...", embedding=[...])
    Elasticsearch-->>-Quarkus_Consumer: OK
    Quarkus_Consumer->>-RabbitMQ: Acknowledge Job (ack)
```
**Explanation:**
1.  The Quarkus API receives the request, saves the label text to MariaDB, and immediately publishes a job to RabbitMQ.
2.  It instantly returns a `201 Created` response to the user.
3.  A separate background worker (`Quarkus_Consumer`) picks up the job, calls the Python service to get the embedding, updates MariaDB, and indexes the document in Elasticsearch.
4.  Once complete, the job is acknowledged and removed from the queue.

### 5.2 Real-time: Semantic Search (User Query)

This workflow is synchronous and optimized for speed. It leverages a model deployed directly within Elasticsearch to generate the query embedding on-the-fly, simplifying the application logic.

```mermaid
sequenceDiagram
    title Workflow: Performing a Semantic Search (with Integrated Embedding)

    participant User
    participant Quarkus_API as "Quarkus API Endpoint"
    participant Elasticsearch

    User->>+Quarkus_API: GET /search?q="bill my client"
    Quarkus_API->>+Elasticsearch: kNN Search with query_vector_builder(model_text="bill my client")
    Elasticsearch-->>-Quarkus_API: Returns Top Matching Actions [{id: 1, score: 0.92}, ...]
    Quarkus_API-->>-User: 200 OK (Returns search results)
```
**Explanation:**
Explanation:
1. The Quarkus API receives the search query from the user.
1. It constructs a single knn query for Elasticsearch. Instead of providing a pre-computed vector, it uses the query_vector_builder feature, passing the user's raw text directly to Elasticsearch. 
1. Elasticsearch intercepts this, uses its internal deployed model to convert the text to a vector, and then executes the search.
1. Elasticsearch returns the closest matching documents, and the API forwards these to the user.
``` json
GET /your-b2b-index/_search
{
  "knn": {
    "field": "action_embedding",
    "k": 5,
    "num_candidates": 50,
    "min_score": 0.85,
    "query_vector_builder": {
      "text_embedding": {
        "model_id": "sentence-transformers__all-minilm-l6-v2",
        "model_text": "Generate an invoice for client X"
      }
    }
  }
}
```


### 5.3 Resilience: Fallback Cron Job

A scheduled job runs periodically to ensure any failed jobs are eventually processed.

```mermaid
sequenceDiagram
    title Workflow: Scheduled Cron Job for Resilience

    participant Quarkus_Scheduler as "Quarkus Scheduler (@Scheduled)"
    participant MariaDB
    participant RabbitMQ

    loop Every Hour
        Quarkus_Scheduler->>Quarkus_Scheduler: Cron job triggers
    end

    Quarkus_Scheduler->>+MariaDB: SELECT id, label FROM actions WHERE embedding IS NULL
    MariaDB-->>-Quarkus_Scheduler: Returns list of failed actions [action1, action2]

    loop For Each Failed Action
        Quarkus_Scheduler->>+RabbitMQ: Publish Job (actionId=action.id, labelText=action.label)
        RabbitMQ-->>-Quarkus_Scheduler: Acknowledge Publish
    end
```
**Explanation:**
The cron job queries the database for actions that are missing an embedding. For any it finds, it re-publishes the job to RabbitMQ, giving it another chance to be processed by the background worker.

## 6. Data Schema and Storage

### MariaDB

The `actions` table (or equivalent) will be modified to include a column for the embedding.

```sql
ALTER TABLE actions
ADD COLUMN embedding BLOB;
```
*   **`BLOB`** is used to efficiently store the binary representation of the float vector.

### Elasticsearch

An index will be created with a specific mapping for the vector field.

```json
PUT /actions-index
{
  "mappings": {
    "properties": {
      "action_id": {
        "type": "keyword"
      },
      "action_text": {
        "type": "text"
      },
      "action_embedding": {
        "type": "dense_vector",
        "dims": 384,
        "index": "true",
        "similarity": "cosine"
      }
    }
  }
}
```
*   **`dense_vector`**: The field type for storing embeddings.
*   **`dims: 384`**: The dimension of the `all-MiniLM-L6-v2` model. This must match the model output.
*   **`similarity: "cosine"`**: The metric used to compare vectors.

#### Additional configuration for Elastic
To enable on-the-fly embedding generation for queries using query_vector_builder, the sentence-transformer model must be deployed directly into the Elasticsearch cluster. This is a one-time setup step for each new model version.
* Mechanism: The recommended tool for this is Eland, a Python client for bridging the gap between Hugging Face models and Elasticsearch.
* Action: Run the Eland import script from a machine with Python and access to your Elasticsearch cluster.

``` Bash
# Install Eland first: pip install eland (Bash script)
# Then run the import command
eland_import_hub_model \
  --url http://your-elasticsearch-host:9200 \
  --hub-model-id sentence-transformers/all-MiniLM-L6-v2 \
  --task-type text_embedding \
  --start
```

## 7. Deployment & Operations

*   **Containerization:** All components (Quarkus App, FastAPI Service, Elasticsearch, RabbitMQ, MariaDB) should be containerized using Docker for consistent deployments.
*   **Configuration:** All external endpoints (RabbitMQ host, Python service URL, Elasticsearch host) will be managed via Quarkus's `application.properties` and environment variables.
*   **Monitoring:** Key metrics to monitor include:
    *   RabbitMQ queue depth (a consistently growing queue indicates a problem with the consumer).
    *   Latency of the Embedding Service.
    *   Latency of Elasticsearch `knn` queries.
    *   Error rates in the Quarkus Consumer.