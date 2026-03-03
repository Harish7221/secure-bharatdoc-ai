# Requirements Document

## Project Overview

Secure Bharat RAG AI is a privacy-focused AI system designed to help Indian citizens understand complex government PDF documents. The system enables users to securely upload government documents and ask questions using a Retrieval-Augmented Generation (RAG) pipeline.

The platform is deployed on AWS EC2 and uses:
- Streamlit (Frontend)
- FastAPI (Backend)
- FAISS (Vector Store)
- Closed-source LLM APIs (Stateless)

The system ensures strict user data isolation and does not train or fine-tune any AI models.

---

## Problem Statement

Indian citizens face major challenges when interacting with government documents:

- Complex legal and administrative language
- Heavy English usage limiting accessibility
- Lack of regional language explanations
- Privacy concerns with generic AI tools
- No secure persistent document understanding systems

---

## Solution Overview

The system allows users to:

- Upload personal government PDF documents
- Generate embeddings for document content
- Ask questions strictly based on uploaded documents
- Receive simplified explanations
- Get answers in Indian languages (Hindi, Telugu, Tamil, etc.)
- Maintain complete data isolation

---

## Glossary

- System: Secure Bharat RAG AI platform
- User: Citizen using the system
- Document: Uploaded government PDF
- Document_Store: User-specific storage
- Vector_Store: FAISS embedding storage
- RAG_Engine: Retrieval-based QA module
- LLM_Gateway: Stateless LLM API interface
- Language_Processor: Multilingual response generator
- Conversation_Manager: Handles summary + last N messages

---

# Requirements

## Requirement 1: User-Based Document Isolation

### User Story
As a citizen, I want my documents to remain private and accessible only to me.

### Acceptance Criteria

1. WHEN a user uploads a document, THE System SHALL store it in a user-specific directory.
2. WHEN embeddings are generated, THE System SHALL store them in user-isolated vector storage.
3. WHEN querying, THE System SHALL retrieve data only from that user's vector store.
4. WHEN another user logs in, THE System SHALL prevent access to other users’ documents.
5. WHEN a document is deleted, THE System SHALL remove all associated embeddings.

---

## Requirement 2: Secure Document Upload and Processing

### User Story
As a user, I want my uploaded PDF to be processed for intelligent querying.

### Acceptance Criteria

1. WHEN a PDF is uploaded, THE System SHALL validate the file type.
2. WHEN text is extracted, THE System SHALL split it into chunks.
3. WHEN chunks are created, THE Embedding_Generator SHALL generate embeddings.
4. WHEN embeddings are generated, THE Vector_Store SHALL store them securely.
5. WHEN processing fails, THE System SHALL notify the user.
6. WHEN processing completes, THE System SHALL confirm readiness.

---

## Requirement 3: Retrieval-Augmented Generation (RAG)

### User Story
As a citizen, I want answers strictly based on my document.

### Acceptance Criteria

1. WHEN a user asks a question, THE Query_Processor SHALL retrieve top-k relevant chunks.
2. WHEN relevant chunks are found, THE RAG_Engine SHALL combine them with the question.
3. WHEN calling external LLM APIs, THE System SHALL send only retrieved context.
4. WHEN generating responses, THE LLM_Gateway SHALL use stateless API calls.
5. WHEN no relevant content is found, THE System SHALL inform the user.
6. WHEN API calls fail, THE System SHALL handle errors gracefully.

---

## Requirement 4: Multi-Language Response Generation

### User Story
As a citizen, I want explanations in my preferred Indian language.

### Acceptance Criteria

1. WHEN Hindi is selected, THE Language_Processor SHALL generate responses in Hindi.
2. WHEN Telugu is selected, THE Language_Processor SHALL generate responses in Telugu.
3. WHEN Tamil is selected, THE Language_Processor SHALL generate responses in Tamil.
4. WHEN language generation fails, THE System SHALL fallback to English.
5. WHEN preference changes, THE System SHALL apply it to future responses.

---

## Requirement 5: Long Conversation Handling

### User Story
As a user, I want long conversation support without losing context.

### Acceptance Criteria

1. WHEN conversation exceeds token limits, THE System SHALL summarize older messages.
2. THE System SHALL maintain last N messages in active memory.
3. THE Conversation_Manager SHALL combine summary + recent messages.
4. THE System SHALL prevent token overflow.
5. THE System SHALL use summarized context during RAG calls.

---

## Requirement 6: Data Privacy and Stateless AI Usage

### User Story
As a privacy-conscious citizen, I want assurance that my data is not used for model training.

### Acceptance Criteria

1. THE System SHALL use only closed-source LLM APIs.
2. THE System SHALL not fine-tune or train any AI models.
3. THE System SHALL treat LLMs as stateless reasoning engines.
4. THE System SHALL manage memory internally.
5. THE System SHALL not persist user data in external AI systems.

---

## Requirement 7: AWS Deployment and Security

### User Story
As a developer, I want secure deployment on AWS.

### Acceptance Criteria

1. THE System SHALL run backend on AWS EC2.
2. THE System SHALL expose frontend via Streamlit (Port 8501).
3. THE System SHALL restrict ports using AWS Security Groups.
4. THE System SHALL isolate backend and frontend services.
5. THE System SHALL support scaling (t2.micro to t3.small).
6. THE System SHALL operate within hackathon constraints.

---

## Requirement 8: System Performance and Reliability

### User Story
As a user, I want fast and reliable responses.

### Acceptance Criteria

1. THE System SHALL respond within 10 seconds under normal load.
2. THE System SHALL process documents up to 50 pages.
3. THE System SHALL log errors without exposing user data.
4. THE System SHALL degrade gracefully under load.
5. THE System SHALL ensure minimal downtime during maintenance.

---

## Real-World Impact

Secure Bharat RAG AI empowers Indian citizens to:
- Understand government documents easily
- Access explanations in regional languages
- Upload sensitive documents securely
- Maintain full privacy
- Interact with persistent document memory
