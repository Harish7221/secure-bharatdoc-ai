# Design Document: Secure BharatDoc AI

## Overview

Secure BharatDoc AI is a privacy-first, user-isolated AI platform that enables Indian citizens to understand complex government PDF documents through secure document upload and AI-powered question answering in multiple Indian languages. The system prioritizes complete data privacy and user isolation while providing accessible explanations of administrative and legal content.

### Key Design Principles

1. **Privacy by Design**: Complete user data isolation with no cross-user access
2. **Stateless AI Integration**: External LLMs used only for transient inference without data retention
3. **Multi-language Accessibility**: Support for Hindi, Tamil, Telugu, and other Indian languages
4. **Security First**: End-to-end encryption and secure authentication
5. **Hackathon Viable**: Implementable within student development constraints

## Architecture

The system follows a layered architecture with strict user isolation boundaries:

```mermaid
graph TB
    subgraph "Client Layer"
        UI[Web Interface]
        Auth[Authentication UI]
    end
    
    subgraph "API Gateway Layer"
        Gateway[API Gateway]
        AuthMiddleware[Auth Middleware]
    end
    
    subgraph "Application Layer"
        AuthManager[Auth Manager]
        DocumentService[Document Service]
        QueryService[Query Service]
        LanguageProcessor[Language Processor]
        PrivacyController[Privacy Controller]
    end
    
    subgraph "Processing Layer"
        PDFProcessor[PDF Processor]
        EmbeddingGenerator[Embedding Generator]
        RAGEngine[RAG Engine]
        LLMGateway[LLM Gateway]
    end
    
    subgraph "Storage Layer - User Isolated"
        UserDB[(User Database)]
        DocumentStore[(Document Store)]
        VectorStore[(Vector Store)]
        SessionStore[(Session Store)]
    end
    
    subgraph "External Services"
        OpenAI[OpenAI API]
        Claude[Claude API]
        Gemini[Gemini API]
    end
    
    UI --> Gateway
    Auth --> Gateway
    Gateway --> AuthMiddleware
    AuthMiddleware --> AuthManager
    Gateway --> DocumentService
    Gateway --> QueryService
    
    DocumentService --> PDFProcessor
    DocumentService --> EmbeddingGenerator
    DocumentService --> DocumentStore
    DocumentService --> VectorStore
    
    QueryService --> RAGEngine
    QueryService --> LanguageProcessor
    RAGEngine --> VectorStore
    RAGEngine --> LLMGateway
    
    LLMGateway --> OpenAI
    LLMGateway --> Claude
    LLMGateway --> Gemini
    
    AuthManager --> UserDB
    AuthManager --> SessionStore
    
    PrivacyController --> DocumentStore
    PrivacyController --> VectorStore
    PrivacyController --> UserDB
```

### User Isolation Architecture

Each user operates within a completely isolated data partition:

```mermaid
graph LR
    subgraph "User A Partition"
        DocsA[(Documents A)]
        VectorA[(Vectors A)]
        KeyA[Encryption Key A]
    end
    
    subgraph "User B Partition"
        DocsB[(Documents B)]
        VectorB[(Vectors B)]
        KeyB[Encryption Key B]
    end
    
    subgraph "Privacy Controller"
        Isolation[Isolation Enforcer]
        KeyManager[Key Manager]
    end
    
    Isolation --> DocsA
    Isolation --> DocsB
    Isolation --> VectorA
    Isolation --> VectorB
    KeyManager --> KeyA
    KeyManager --> KeyB
```

## Components and Interfaces

### Authentication Layer

#### Auth_Manager
**Purpose**: Handles user registration, authentication, and session management

**Key Methods**:
- `registerUser(credentials: UserCredentials): Promise<User>`
- `authenticateUser(credentials: LoginCredentials): Promise<AuthSession>`
- `validateSession(sessionToken: string): Promise<User>`
- `logoutUser(sessionToken: string): Promise<void>`
- `enableMFA(userId: string, method: MFAMethod): Promise<void>`

**Security Features**:
- Bcrypt password hashing with salt rounds ≥ 12
- JWT tokens with short expiration (15 minutes)
- Refresh token rotation
- Session invalidation on logout
- Failed login attempt tracking

#### Privacy_Controller
**Purpose**: Enforces user data isolation and access control

**Key Methods**:
- `enforceUserIsolation(userId: string, resourceId: string): boolean`
- `generateUserEncryptionKey(userId: string): EncryptionKey`
- `validateDataAccess(userId: string, operation: DataOperation): boolean`
- `auditDataAccess(userId: string, resource: string, action: string): void`

### Document Processing Layer

#### Document_Service
**Purpose**: Manages secure document upload, storage, and processing

**Key Methods**:
- `uploadDocument(userId: string, file: PDFFile): Promise<DocumentMetadata>`
- `validatePDF(file: File): Promise<ValidationResult>`
- `deleteDocument(userId: string, documentId: string): Promise<void>`
- `listUserDocuments(userId: string): Promise<DocumentMetadata[]>`

**Processing Pipeline**:
1. PDF validation and sanitization
2. Text extraction using PDF parsing libraries
3. Document chunking for optimal embedding generation
4. Metadata extraction and storage
5. Encryption with user-specific keys

#### Embedding_Generator
**Purpose**: Creates vector embeddings for document content

**Key Methods**:
- `generateEmbeddings(text: string[], userId: string): Promise<Embedding[]>`
- `chunkDocument(text: string): string[]`
- `storeEmbeddings(userId: string, documentId: string, embeddings: Embedding[]): Promise<void>`

**Implementation Details**:
- Uses sentence-transformers or OpenAI embedding models
- Chunk size: 500-1000 tokens with 100-token overlap
- Stores embeddings in user-isolated vector database partitions
- Supports incremental updates for document modifications

### Query Processing Layer

#### Query_Processor
**Purpose**: Handles user questions and retrieves relevant context

**Key Methods**:
- `processQuery(userId: string, question: string, language: Language): Promise<QueryResult>`
- `retrieveRelevantChunks(userId: string, queryEmbedding: Embedding): Promise<DocumentChunk[]>`
- `buildRAGContext(chunks: DocumentChunk[], question: string): string`

#### RAG_Engine
**Purpose**: Implements Retrieval-Augmented Generation for question answering

**Key Methods**:
- `generateAnswer(context: string, question: string, language: Language): Promise<Answer>`
- `rankRelevantChunks(chunks: DocumentChunk[], query: string): DocumentChunk[]`
- `validateAnswerQuality(answer: string, context: string): QualityScore`

**RAG Pipeline**:
1. Query embedding generation
2. Similarity search in user's vector store
3. Context ranking and selection
4. Prompt construction with retrieved context
5. LLM API call with privacy safeguards
6. Response post-processing and validation

#### LLM_Gateway
**Purpose**: Manages stateless interactions with external LLM APIs

**Key Methods**:
- `callLLM(prompt: string, model: LLMModel, config: LLMConfig): Promise<LLMResponse>`
- `validateResponse(response: LLMResponse): boolean`
- `handleAPIFailure(error: APIError): Promise<FallbackResponse>`

**Privacy Safeguards**:
- No conversation history sent to external APIs
- Stateless API calls only
- Request/response logging without user data
- Automatic retry with exponential backoff
- Circuit breaker pattern for API failures

### Language Processing Layer

#### Language_Processor
**Purpose**: Handles multi-language response generation and localization

**Key Methods**:
- `translateResponse(text: string, targetLanguage: Language): Promise<string>`
- `detectLanguage(text: string): Language`
- `validateTranslation(original: string, translated: string): QualityScore`

**Supported Languages**:
- Hindi (hi)
- Tamil (ta)
- Telugu (te)
- Bengali (bn)
- Gujarati (gu)
- Marathi (mr)
- Kannada (kn)
- Malayalam (ml)
- English (en) - fallback

### Storage Layer

#### Document_Store
**Purpose**: Encrypted storage for user documents

**Schema**:
```typescript
interface StoredDocument {
  id: string;
  userId: string;
  filename: string;
  encryptedContent: Buffer;
  encryptionIV: string;
  uploadTimestamp: Date;
  processingStatus: ProcessingStatus;
  metadata: DocumentMetadata;
}
```

**Encryption**:
- AES-256-GCM encryption
- User-specific encryption keys derived from master key + userId
- Unique initialization vectors per document
- Encrypted filename and content

#### Vector_Store
**Purpose**: User-isolated vector embeddings storage

**Schema**:
```typescript
interface VectorEmbedding {
  id: string;
  userId: string;
  documentId: string;
  chunkIndex: number;
  embedding: number[];
  textContent: string;
  metadata: ChunkMetadata;
}
```

**Isolation Strategy**:
- Separate vector collections per user
- User ID prefix on all vector IDs
- Query-time user filtering
- Automatic cleanup on user deletion

## Data Models

### Core Entities

#### User
```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  preferredLanguage: Language;
  mfaEnabled: boolean;
  createdAt: Date;
  lastLoginAt: Date;
  encryptionKeySalt: string;
}
```

#### Document
```typescript
interface Document {
  id: string;
  userId: string;
  filename: string;
  originalSize: number;
  pageCount: number;
  uploadedAt: Date;
  processedAt?: Date;
  status: 'uploading' | 'processing' | 'ready' | 'error';
  errorMessage?: string;
  language: Language;
}
```

#### Query
```typescript
interface Query {
  id: string;
  userId: string;
  question: string;
  language: Language;
  timestamp: Date;
  responseTime: number;
  documentsUsed: string[];
  satisfactionRating?: number;
}
```

#### Answer
```typescript
interface Answer {
  id: string;
  queryId: string;
  content: string;
  language: Language;
  confidence: number;
  sourceChunks: DocumentChunk[];
  generatedAt: Date;
}
```

### Security Models

#### AuthSession
```typescript
interface AuthSession {
  sessionId: string;
  userId: string;
  accessToken: string;
  refreshToken: string;
  expiresAt: Date;
  createdAt: Date;
  ipAddress: string;
  userAgent: string;
}
```

#### EncryptionKey
```typescript
interface EncryptionKey {
  userId: string;
  keyHash: string;
  salt: string;
  algorithm: 'AES-256-GCM';
  createdAt: Date;
}
```

### Processing Models

#### DocumentChunk
```typescript
interface DocumentChunk {
  id: string;
  documentId: string;
  userId: string;
  content: string;
  startPage: number;
  endPage: number;
  chunkIndex: number;
  embedding?: number[];
  metadata: {
    wordCount: number;
    language: Language;
    extractedAt: Date;
  };
}
```

#### EmbeddingVector
```typescript
interface EmbeddingVector {
  id: string;
  userId: string;
  documentId: string;
  chunkId: string;
  vector: number[];
  dimensions: number;
  model: string;
  createdAt: Date;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: User Registration Creates Unique Accounts
*For any* valid user credentials, registering a new user should create a unique user account with securely hashed passwords and proper credential storage
**Validates: Requirements 1.1**

### Property 2: Authentication Creates Secure Sessions
*For any* valid user credentials, successful authentication should create a secure session with proper tokens and session data
**Validates: Requirements 1.2**

### Property 3: Complete User Data Isolation
*For any* two different users in the system, neither user should be able to access the other user's documents, embeddings, queries, or any other personal data
**Validates: Requirements 1.3, 2.3, 6.1, 6.4**

### Property 4: Session Expiration Cleanup
*For any* expired user session, the system should automatically log out the user and clear all associated session data
**Validates: Requirements 1.4**

### Property 5: Authentication Failure Handling
*For any* invalid authentication attempt, the system should deny access and log the failed attempt without revealing sensitive information
**Validates: Requirements 1.5**

### Property 6: Multi-Factor Authentication Support
*For any* user with MFA enabled, the system should require and validate additional security verification during authentication
**Validates: Requirements 1.6**

### Property 7: PDF File Validation
*For any* file upload attempt, the system should accept only legitimate PDF files and reject all other file types with appropriate error messages
**Validates: Requirements 2.1**

### Property 8: User-Specific Document Encryption
*For any* uploaded document, the system should encrypt it using AES-256 encryption with a unique key specific to the document owner
**Validates: Requirements 2.2, 6.3**

### Property 9: Upload Failure Cleanup
*For any* failed document upload, the system should provide clear error messages and completely clean up any partially uploaded data
**Validates: Requirements 2.4**

### Property 10: Complete Data Deletion
*For any* document or user account deletion, the system should securely remove all associated data including documents, embeddings, queries, and metadata
**Validates: Requirements 2.5, 6.5**

### Property 11: Owner-Only Document Access
*For any* stored document, the system should decrypt and provide access only to the authenticated document owner and never to other users
**Validates: Requirements 2.6**

### Property 12: PDF Text Extraction
*For any* valid PDF document, the system should successfully extract readable text content for further processing
**Validates: Requirements 3.1**

### Property 13: Embedding Generation for All Chunks
*For any* extracted document text, the system should create vector embeddings for all document chunks without data loss
**Validates: Requirements 3.2**

### Property 14: Isolated Embedding Storage
*For any* generated embeddings, the system should store them in user-isolated partitions with no cross-user access possible
**Validates: Requirements 3.3**

### Property 15: Processing Error Notification
*For any* document processing failure, the system should notify the user with clear error details and maintain system stability
**Validates: Requirements 3.4**

### Property 16: Processing Completion Confirmation
*For any* successfully processed document, the system should confirm completion and readiness for querying
**Validates: Requirements 3.5**

### Property 17: Embedding Regeneration on Updates
*For any* document update, the system should regenerate embeddings to maintain accuracy and consistency with the updated content
**Validates: Requirements 3.6**

### Property 18: User-Isolated Query Processing
*For any* user question, the system should retrieve relevant document chunks only from that user's isolated vector store
**Validates: Requirements 4.1**

### Property 19: RAG Context Construction
*For any* relevant content found, the system should properly combine it with the user's question to create appropriate context for LLM processing
**Validates: Requirements 4.2**

### Property 20: Stateless LLM Usage
*For any* external LLM API call, the system should ensure no user data persistence, conversation history, or training data is sent to external providers
**Validates: Requirements 4.3, 6.2, 8.2**

### Property 21: Stateless API Call Generation
*For any* LLM response generation, the system should use only stateless API calls without fine-tuning or training requests
**Validates: Requirements 4.4**

### Property 22: No Relevant Content Handling
*For any* question that has no relevant content in the user's documents, the system should inform the user that the question cannot be answered from their documents
**Validates: Requirements 4.5**

### Property 23: LLM API Failure Recovery
*For any* LLM API failure, the system should provide fallback responses and implement retry mechanisms with exponential backoff
**Validates: Requirements 4.6, 7.4**

### Property 24: Language-Specific Response Generation
*For any* user with a preferred language setting (Hindi, Tamil, Telugu, etc.), the system should generate responses in that specific language
**Validates: Requirements 5.1, 5.2, 5.3**

### Property 25: Translation Accuracy Preservation
*For any* multilingual response generation, the system should maintain accuracy and context from the original document content
**Validates: Requirements 5.4**

### Property 26: Language Processing Fallback
*For any* language processing failure, the system should fall back to English responses with clear notification to the user
**Validates: Requirements 5.5**

### Property 27: Language Preference Updates
*For any* user language preference change, the system should update the preference and apply it to all future responses
**Validates: Requirements 5.6**

### Property 28: Admin Access Restrictions
*For any* system administrator access, the system should prevent viewing of user documents, conversations, or other personal data
**Validates: Requirements 6.6**

### Property 29: Error Logging with Privacy
*For any* system error, the system should log error details for debugging while preserving user privacy and not exposing personal data
**Validates: Requirements 7.5**

### Property 30: Closed-Source LLM API Usage Only
*For any* AI model interaction, the system should use only existing closed-source LLM APIs without any model training or fine-tuning
**Validates: Requirements 8.1**

### Property 31: Internal Memory Management
*For any* conversation history or document memory, the system should manage it entirely within the application without external persistence
**Validates: Requirements 8.3**

### Property 32: Mandatory Security Implementation
*For any* system deployment, strong user authentication and complete data isolation should be implemented as mandatory security features
**Validates: Requirements 8.4**

## Error Handling

### Error Categories and Responses

#### Authentication Errors
- **Invalid Credentials**: Return generic "authentication failed" message without revealing whether email or password is incorrect
- **Session Expired**: Automatically redirect to login with clear session expiration message
- **MFA Failure**: Provide specific MFA error without revealing authentication method details
- **Account Locked**: Inform user of temporary lockout with estimated unlock time

#### Document Processing Errors
- **Invalid PDF**: "The uploaded file is not a valid PDF document. Please upload a PDF file."
- **Corrupted File**: "The PDF file appears to be corrupted. Please try uploading again."
- **File Too Large**: "Document exceeds maximum size limit of 50MB. Please upload a smaller file."
- **Processing Timeout**: "Document processing is taking longer than expected. Please try again later."
- **Text Extraction Failure**: "Unable to extract text from this PDF. The document may be image-based or encrypted."

#### Query Processing Errors
- **No Relevant Content**: "I couldn't find information related to your question in your uploaded documents."
- **LLM API Failure**: "I'm temporarily unable to process your question. Please try again in a few moments."
- **Rate Limit Exceeded**: "You've reached the query limit. Please wait before asking another question."
- **Context Too Large**: "Your question requires too much context. Please try asking about a specific section."

#### System Errors
- **Database Connection**: Graceful degradation with cached responses where possible
- **Storage Failure**: Immediate user notification with retry options
- **Network Issues**: Automatic retry with exponential backoff
- **Memory Exhaustion**: Request queuing with user notification of delays

### Error Recovery Strategies

#### Automatic Recovery
- **Retry Logic**: Exponential backoff for transient failures (network, API timeouts)
- **Circuit Breaker**: Prevent cascade failures by temporarily disabling failing services
- **Graceful Degradation**: Provide limited functionality when non-critical services fail
- **Fallback Responses**: Pre-defined responses when AI services are unavailable

#### User-Initiated Recovery
- **Manual Retry**: Clear retry buttons for failed operations
- **Alternative Actions**: Suggest alternative approaches when primary actions fail
- **Support Contact**: Easy access to support when automated recovery fails
- **Status Updates**: Real-time status information during recovery attempts

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Authentication flows with specific credential combinations
- PDF processing with known document types
- Error conditions with specific failure scenarios
- API integration with mock external services

**Property Tests**: Verify universal properties across all inputs
- User isolation across randomly generated user sets
- Encryption/decryption round-trips with random documents
- Query processing with randomly generated questions
- Language processing with various text inputs

### Property-Based Testing Configuration

**Testing Framework**: Use Hypothesis (Python) or fast-check (TypeScript) for property-based testing
**Test Configuration**:
- Minimum 100 iterations per property test
- Custom generators for domain-specific data (PDFs, user credentials, queries)
- Shrinking enabled to find minimal failing examples
- Deterministic seeds for reproducible test runs

**Property Test Tags**: Each property test must reference its design document property:
```python
# Feature: secure-bharatdoc-ai, Property 3: Complete User Data Isolation
@given(users=st.lists(user_generator(), min_size=2, max_size=10))
def test_user_data_isolation(users):
    # Test implementation
```

### Test Categories

#### Security Testing
- **Authentication**: Password hashing, session management, MFA validation
- **Authorization**: User isolation, access control, admin restrictions
- **Encryption**: Document encryption/decryption, key management
- **Privacy**: Data isolation, external API privacy, audit logging

#### Functional Testing
- **Document Processing**: PDF validation, text extraction, embedding generation
- **Query Processing**: RAG pipeline, context retrieval, response generation
- **Language Processing**: Multi-language support, translation accuracy
- **Error Handling**: Graceful failures, recovery mechanisms, user notifications

#### Integration Testing
- **External APIs**: LLM service integration, error handling, rate limiting
- **Database Operations**: CRUD operations, transaction integrity, isolation
- **File Storage**: Upload/download, encryption, cleanup
- **User Workflows**: End-to-end user journeys, cross-component interactions

#### Performance Testing
- **Response Times**: Query processing under 10 seconds, document processing under 2 minutes
- **Concurrency**: Multiple users, simultaneous operations, resource contention
- **Scalability**: User growth, document volume, query load
- **Resource Usage**: Memory consumption, storage efficiency, API rate limits

### Test Data Management

#### Synthetic Data Generation
- **User Data**: Random credentials, preferences, session data
- **Documents**: Generated PDFs with known content for testing
- **Queries**: Domain-specific questions with expected answers
- **Multilingual Content**: Test data in supported Indian languages

#### Privacy-Preserving Testing
- **No Real User Data**: All test data must be synthetic or anonymized
- **Secure Test Environment**: Isolated testing infrastructure
- **Data Cleanup**: Automatic cleanup of test data after test runs
- **Audit Trail**: Logging of test activities without exposing test data

### Continuous Testing

#### Automated Test Execution
- **Pre-commit Hooks**: Run critical tests before code commits
- **CI/CD Pipeline**: Full test suite on every pull request
- **Nightly Builds**: Extended property tests with higher iteration counts
- **Production Monitoring**: Synthetic transaction testing in production

#### Test Maintenance
- **Property Evolution**: Update properties as requirements change
- **Test Data Refresh**: Regular updates to synthetic test data
- **Performance Baselines**: Track and alert on performance regressions
- **Security Audits**: Regular security-focused test reviews