

# Important !!! - This document is obsolete. The new architecture is here: [Simplified Architecture](https://github.com/Digital-Assistant/Digital-Assistant-Server/wiki/Architecture:-Semantic-Intent-Detection-Subsystem)



# Architecture: Semantic Intent Detection Subsystem

*   **Status:** Final
*   **Author:** KC + Gemini
*   **Last Updated:** August 8, 2025

## 1. Overview

This document outlines the architecture for the Semantic Intent Detection subsystem. The primary goal of this system is to allow end-users to interact with the application using natural language. Instead of clicking buttons, a user can type a query (e.g., "I need to bill client X"), and the system will intelligently map this query to the most relevant internal action (e.g., `create_invoice`).

This system is designed to be resilient, scalable, and responsive, ensuring that this powerful feature does not compromise the performance of the main application. The architecture is based on a **polyglot microservice pattern**, which leverages the best technology for each specific task.

## 2. Goals and Non-Goals

### Goals

*   **High Accuracy:** The system must accurately map user queries to the correct internal actions, even when there are no shared keywords.
*   **Real-time Performance:** User search queries must return results nearly instantly (< 200ms).
*   **API Responsiveness:** The process of creating embeddings for new labels must not block the main API thread or slow down user-facing operations.
*   **Resilience & Decoupling:** The system must be able to handle temporary failures (e.g., the embedding service is down) and recover gracefully. Core components should be independently scalable and deployable.
*   **Technology Agnostic Queue:** The queuing system should be usable by other current and future microservices, regardless of programming language.

### Non-Goals

*   **Building Custom ML Models:** We will leverage pre-trained, open-source sentence-transformer models.
*   **Full Conversational AI:** This system is for one-shot intent detection, not for multi-turn chatbot-like conversations.
*   **Multi-language Support (Phase 1):** The initial implementation will focus on English.

## 3. High-Level Architecture

The system uses a dedicated Python microservice for ML inference, a Java/Quarkus backend for core logic, and a message queue to decouple the components for resilience and responsiveness.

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

*   **Quarkus Backend:** The main application. It handles all user API requests, business logic, and database persistence. It acts as both a **Producer** and **Consumer** for the job queue and orchestrates calls to other services.
*   **Embedding Service:** A small, specialized Python/FastAPI microservice. Its sole responsibility is to generate vector embeddings from text. It is a stateless service.
*   **RabbitMQ:** A message broker that manages the queue for asynchronous background jobs (embedding creation). It decouples the main API from time-consuming tasks.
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

### 5.2 Real-time: Semantic Search (User Query)

This workflow is synchronous and optimized for speed. It involves two distinct network calls orchestrated by the Quarkus backend.

```mermaid
sequenceDiagram
    title Workflow: Performing a Semantic Search

    participant User
    participant Quarkus_API as "Quarkus API Endpoint"
    participant FastAPI_Service as "Embedding Service"
    participant Elasticsearch

    User->>+Quarkus_API: GET /search?q="bill my client"
    Quarkus_API->>+FastAPI_Service: POST /create-embedding (text="bill my client")
    FastAPI_Service-->>-Quarkus_API: Returns query vector [0.4, ...]
    Quarkus_API->>+Elasticsearch: kNN Search (query_vector=[0.4,...], min_score=0.85)
    Elasticsearch-->>-Quarkus_API: Returns Top Matching Actions [{id: 1, score: 0.92}, ...]
    Quarkus_API-->>-User: 200 OK (Returns search results)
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

## 6. Component Design: Embedding Service

The Embedding Service is a critical but simple component. It is a stateless REST API with a single, primary endpoint.

```mermaid
graph TD
    subgraph "Embedding Service (Python/FastAPI)"
        direction LR
        
        A["POST /create-embedding"] --> B{"Request Body Validation"}
        B -->|Valid| C{"Load SentenceTransformer Model"}
        C --> D["Encode Text to Vector"]
        D --> E["Return JSON Response (200 OK)"]
        B -->|Invalid| F["Return Error (422)"]

        subgraph " "
           NoteForC["Note:<br/>The model is loaded once<br/>on startup to ensure<br/>low latency for all requests."]
        end
    end

    C -.-> NoteForC

    style C fill:#f9f,stroke:#333,stroke-width:2px
    style NoteForC stroke:#999,stroke-width:1px,stroke-dasharray:3 3,fill:#fff
```

*   **Endpoint:** `/create-embedding`
*   **Method:** `POST`
*   **Request Body:** `{"text": "string to embed"}`
*   **Success Response (200 OK):** `{"embedding": [0.1, 0.2, ...]}`
*   **Failure Response (422):** Unprocessable Entity (if `text` field is missing or invalid).

## 7. Data Schema and Storage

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

## 8. Deployment & Operations

*   **Containerization:** All components (Quarkus App, FastAPI Service, Elasticsearch, RabbitMQ, MariaDB) should be containerized using Docker for consistent deployments.
*   **Configuration:** All external endpoints (RabbitMQ host, Python service URL, Elasticsearch host) will be managed via Quarkus's `application.properties` and environment variables.
*   **Monitoring:** Key metrics to monitor include:
    *   RabbitMQ queue depth (a consistently growing queue indicates a problem with the consumer).
    *   Latency and error rate of the Embedding Service.
    *   Latency of Elasticsearch `knn` queries.
    *   Error rates in the Quarkus Consumer.