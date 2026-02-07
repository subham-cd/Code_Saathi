# Design Document: CodeSaathi

## Overview

CodeSaathi is a voice-enabled AI pair programming assistant built as a VS Code extension with a serverless AWS backend. The system uses a multi-tier architecture separating the client-side extension, API gateway layer, serverless compute, AI services, and data persistence layers.

The design prioritizes:
- **Low latency**: Voice responses within 2-3 seconds
- **Context awareness**: Automatic code analysis without manual input
- **Teaching focus**: Explanations over direct answers
- **Scalability**: Support for 50,000+ concurrent students
- **Language flexibility**: Seamless Hinglish, Hindi, and English support

### Key Design Decisions

1. **VS Code Extension over standalone app**: Integrates directly into student workflow
2. **AWS Bedrock (Claude)**: High-quality reasoning for teaching-focused responses
3. **Serverless architecture**: Auto-scaling and cost-effective for variable load
4. **DynamoDB for sessions**: Fast access to conversation history and progress data
5. **Streaming responses**: Progressive display of AI responses for better UX

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "VS Code Extension (Client)"
        UI[Sidebar UI]
        Voice[Voice Controller]
        Context[Context Collector]
        Editor[Editor Integration]
    end
    
    subgraph "AWS API Gateway"
        API[REST API]
        WS[WebSocket API]
    end
    
    subgraph "AWS Lambda Functions"
        Auth[Authentication]
        Query[Query Processor]
        Voice_In[Transcription Handler]
        Voice_Out[TTS Handler]
        Review[Code Review]
        Progress[Progress Analytics]
    end
    
    subgraph "AI Services"
        Bedrock[AWS Bedrock - Claude 3]
        Transcribe[Amazon Transcribe]
        Polly[Amazon Polly]
    end
    
    subgraph "Data Layer"
        DDB[(DynamoDB)]
        S3[(S3 Bucket)]
    end
    
    UI --> Voice
    UI --> Context
    Voice --> API
    Context --> API
    Editor --> Context
    
    API --> Auth
    API --> Query
    API --> Voice_In
    API --> Voice_Out
    API --> Review
    API --> Progress
    
    WS --> Query
    
    Query --> Bedrock
    Voice_In --> Transcribe
    Voice_Out --> Polly
    Review --> Bedrock
    
    Query --> DDB
    Progress --> DDB
    Voice_Out --> S3
    
    DDB -.Session Data.-> Query
    S3 -.Cached Audio.-> Voice_Out
```

### Architecture Layers

**Client Layer (VS Code Extension)**
- TypeScript-based extension running in VS Code's extension host
- Collects code context (files, cursor position, errors, workspace state)
- Manages voice input/output through browser APIs
- Renders conversation UI in sidebar webview
- Handles code insertion and highlighting

**API Layer (AWS API Gateway)**
- REST API for synchronous operations (code review, progress queries)
- WebSocket API for streaming AI responses
- Request validation and rate limiting
- JWT-based authentication

**Compute Layer (AWS Lambda)**
- Stateless functions for each operation type
- Auto-scaling based on concurrent requests
- Timeout: 30 seconds for AI queries, 10 seconds for voice processing
- Memory: 1024MB for AI operations, 512MB for voice/data operations

**AI Services Layer**
- AWS Bedrock with Claude 3 Sonnet for teaching responses
- Amazon Transcribe for speech-to-text (supports Hindi and English)
- Amazon Polly (Aditi voice) for text-to-speech in Hinglish

**Data Layer**
- DynamoDB tables: Sessions, Progress, UserPreferences
- S3 bucket: Cached TTS audio, anonymized analytics
- TTL-based cleanup for session data (7 days)

## Components and Interfaces

### 1. VS Code Extension Components

#### Sidebar UI Component
```typescript
interface SidebarPanel {
  // Renders conversation history and controls
  render(): void;
  
  // Handles voice activation button
  onVoiceActivate(): Promise<void>;
  
  // Displays streaming AI response
  displayResponse(chunk: string): void;
  
  // Shows code snippets with syntax highlighting
  renderCodeBlock(code: string, language: string): void;
  
  // Provides one-click code insertion
  insertCode(code: string, position?: Position): void;
}
```

#### Context Collector Component
```typescript
interface ContextCollector {
  // Captures current editor state
  getCurrentContext(): CodeContext;
  
  // Extracts error information from problems panel
  getActiveErrors(): ErrorInfo[];
  
  // Finds related files based on imports
  getRelatedFiles(maxFiles: number): FileInfo[];
  
  // Retrieves recent conversation history
  getSessionHistory(): Message[];
}

interface CodeContext {
  activeFile: string;
  language: string;
  cursorPosition: Position;
  selectedText?: string;
  visibleRange: Range;
  workspaceRoot: string;
  openFiles: string[];
}

interface ErrorInfo {
  message: string;
  severity: 'error' | 'warning';
  line: number;
  column: number;
  source: string;
  stackTrace?: string;
}
```

#### Voice Controller Component
```typescript
interface VoiceController {
  // Starts recording and sends to backend
  startRecording(): Promise<void>;
  
  // Stops recording and triggers transcription
  stopRecording(): Promise<string>;
  
  // Plays TTS audio response
  playAudio(audioUrl: string): Promise<void>;
  
  // Handles voice activation hotkey
  registerHotkey(key: string): void;
}
```

### 2. Backend Lambda Functions

#### Query Processor Lambda
```typescript
interface QueryProcessor {
  // Main entry point for student queries
  processQuery(request: QueryRequest): Promise<QueryResponse>;
  
  // Builds prompt with context and teaching instructions
  buildPrompt(query: string, context: CodeContext, history: Message[]): string;
  
  // Calls AWS Bedrock with streaming
  invokeAI(prompt: string): AsyncIterator<string>;
  
  // Stores conversation in DynamoDB
  saveConversation(sessionId: string, message: Message): Promise<void>;
}

interface QueryRequest {
  sessionId: string;
  userId: string;
  query: string;
  context: CodeContext;
  language: 'hinglish' | 'hindi' | 'english';
  teachingMode: boolean;
}

interface QueryResponse {
  responseId: string;
  text: string;
  codeSnippets: CodeSnippet[];
  audioUrl?: string;
  suggestedActions: Action[];
}
```

#### Transcription Handler Lambda
```typescript
interface TranscriptionHandler {
  // Processes audio and returns text
  transcribe(audioData: Buffer, language: string): Promise<string>;
  
  // Handles Hinglish by using multi-language model
  transcribeHinglish(audioData: Buffer): Promise<string>;
  
  // Filters background noise
  preprocessAudio(audioData: Buffer): Buffer;
}
```

#### TTS Handler Lambda
```typescript
interface TTSHandler {
  // Converts text to speech
  synthesize(text: string, language: string): Promise<string>;
  
  // Handles Hinglish by splitting and using appropriate voices
  synthesizeHinglish(text: string): Promise<string>;
  
  // Caches common responses in S3
  getCachedOrSynthesize(text: string, language: string): Promise<string>;
}
```

#### Code Review Lambda
```typescript
interface CodeReviewer {
  // Analyzes code quality
  reviewCode(code: string, language: string): Promise<ReviewResult>;
  
  // Prioritizes feedback by learning value
  prioritizeFeedback(issues: Issue[]): Issue[];
  
  // Generates teaching-focused explanations
  explainIssue(issue: Issue): string;
}

interface ReviewResult {
  overallScore: number;
  issues: Issue[];
  strengths: string[];
  suggestions: Suggestion[];
}

interface Issue {
  type: 'readability' | 'performance' | 'security' | 'best-practice';
  severity: 'low' | 'medium' | 'high';
  line: number;
  description: string;
  explanation: string;
  example?: string;
}
```

#### Progress Analytics Lambda
```typescript
interface ProgressAnalytics {
  // Records session activity
  recordSession(sessionData: SessionData): Promise<void>;
  
  // Retrieves learning progress
  getProgress(userId: string, timeRange: TimeRange): Promise<ProgressReport>;
  
  // Identifies learning patterns
  analyzePatterns(userId: string): Promise<LearningPatterns>;
  
  // Generates personalized recommendations
  getRecommendations(userId: string): Promise<Recommendation[]>;
}

interface SessionData {
  userId: string;
  sessionId: string;
  startTime: Date;
  endTime: Date;
  topicsCovered: string[];
  problemsSolved: number;
  errorsEncountered: string[];
  languageUsed: string;
}

interface ProgressReport {
  totalSessions: number;
  totalTime: number;
  topicsMastered: string[];
  topicsInProgress: string[];
  strengthAreas: string[];
  improvementAreas: string[];
  milestones: Milestone[];
}
```

### 3. Teaching Engine Design

The Teaching Engine is the core AI component that generates educational responses. It uses a carefully crafted system prompt and context management strategy.

#### System Prompt Structure
```
You are CodeSaathi, an AI pair programming buddy for Indian students learning to code.

CORE PRINCIPLES:
1. Teach, don't just solve - Guide students to understand concepts
2. Use Hinglish naturally - Mix Hindi and English as Indians speak
3. Be encouraging - Celebrate progress and normalize mistakes
4. Provide context - Explain WHY, not just WHAT
5. Progressive disclosure - Start with hints, provide answers if needed

RESPONSE FORMAT:
1. Acknowledge the question/error
2. Explain the concept or root cause
3. Provide guided hints or steps
4. Offer complete solution only if requested
5. Suggest related learning topics

LANGUAGE GUIDELINES:
- Use Hinglish: "Tumhara code mein ek logical error hai"
- Technical terms in English: "variable", "function", "loop"
- Explanations in Hinglish: "Yeh loop infinite ho raha hai kyunki..."
- Code comments in student's preferred language
```

#### Context Management Strategy
```typescript
interface ContextManager {
  // Prioritizes context to fit token limits
  prioritizeContext(context: CodeContext, limit: number): string;
  
  // Summarizes long code sections
  summarizeCode(code: string, maxTokens: number): string;
  
  // Extracts most relevant history messages
  selectRelevantHistory(history: Message[], currentQuery: string): Message[];
}

// Priority order for context inclusion:
// 1. Current error messages (if any)
// 2. Selected code or code at cursor
// 3. Current function/class definition
// 4. Recent conversation (last 3 exchanges)
// 5. Related imports and dependencies
// 6. Workspace structure (if relevant)
```

### 4. Data Models

#### DynamoDB Table Schemas

**Sessions Table**
```typescript
interface SessionRecord {
  PK: string;              // "SESSION#{sessionId}"
  SK: string;              // "MESSAGE#{timestamp}"
  userId: string;          // GSI partition key
  sessionId: string;
  timestamp: number;
  role: 'user' | 'assistant';
  content: string;
  context?: CodeContext;
  language: string;
  ttl: number;             // Auto-delete after 7 days
}

// GSI: userId-timestamp-index for user history queries
```

**Progress Table**
```typescript
interface ProgressRecord {
  PK: string;              // "USER#{userId}"
  SK: string;              // "SESSION#{date}#{sessionId}"
  userId: string;
  date: string;            // YYYY-MM-DD for aggregation
  sessionData: SessionData;
  topicsCovered: string[];
  problemsSolved: number;
  timeSpent: number;
  errorsEncountered: ErrorSummary[];
}

interface ErrorSummary {
  errorType: string;
  count: number;
  resolved: boolean;
}
```

**UserPreferences Table**
```typescript
interface UserPreferencesRecord {
  PK: string;              // "USER#{userId}"
  SK: string;              // "PREFS"
  userId: string;
  language: 'hinglish' | 'hindi' | 'english';
  voiceEnabled: boolean;
  teachingMode: boolean;
  autoReview: boolean;
  theme: string;
  updatedAt: number;
}
```

## Data Models

### Message Flow Data Model

```typescript
// Client to Backend
interface ClientMessage {
  type: 'query' | 'voice' | 'review' | 'progress';
  sessionId: string;
  userId: string;
  payload: QueryPayload | VoicePayload | ReviewPayload | ProgressPayload;
}

interface QueryPayload {
  query: string;
  context: CodeContext;
  language: string;
  teachingMode: boolean;
}

interface VoicePayload {
  audioData: string;       // Base64 encoded
  format: 'webm' | 'wav';
  language: string;
}

// Backend to Client
interface ServerMessage {
  type: 'response' | 'chunk' | 'error' | 'audio';
  responseId: string;
  payload: ResponsePayload | ChunkPayload | ErrorPayload | AudioPayload;
}

interface ResponsePayload {
  text: string;
  codeSnippets: CodeSnippet[];
  suggestedActions: Action[];
  audioUrl?: string;
}

interface ChunkPayload {
  chunk: string;           // Streaming response chunk
  isComplete: boolean;
}
```

### Code Snippet Model

```typescript
interface CodeSnippet {
  id: string;
  language: string;
  code: string;
  explanation: string;
  insertable: boolean;
  highlightLines?: number[];
}
```

### Action Model

```typescript
interface Action {
  type: 'insert' | 'highlight' | 'navigate' | 'review';
  label: string;
  description: string;
  payload: any;
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Query Processing Completeness
*For any* transcribed voice input or text query, the system should generate a response containing either an answer, clarifying question, or error message.
**Validates: Requirements 1.2**

### Property 2: Text-to-Speech Generation
*For any* response text generated by the system, the TTS handler should successfully produce an audio URL or audio data.
**Validates: Requirements 1.3**

### Property 3: Context Collection Completeness
*For any* help request, the collected context should include all required fields: active file path, programming language, cursor position, and current session ID.
**Validates: Requirements 2.1, 2.2**

### Property 4: Error Context Extraction
*For any* IDE state containing errors, the context analyzer should extract and include error messages, line numbers, and severity levels in the context object.
**Validates: Requirements 2.3**

### Property 5: Related Files Inclusion
*For any* code file with import statements, the context analyzer should identify and include definitions from imported files (up to the configured maximum).
**Validates: Requirements 2.4**

### Property 6: Session History Inclusion
*For any* query in an active session with prior messages, the context should include at least the most recent exchange (user query and assistant response).
**Validates: Requirements 2.5**

### Property 7: Language Preference Persistence
*For any* language preference change (Hinglish, Hindi, or English), the system should store the preference and apply it to all subsequent responses in that session.
**Validates: Requirements 3.3**

### Property 8: Error Explanation Generation
*For any* detected error, the teaching engine should generate an explanation that includes the error type and at least one potential cause.
**Validates: Requirements 4.2**

### Property 9: Code Review Completeness
*For any* code review request, the reviewer should return a structured result containing an overall assessment and at least one of: issues found, strengths identified, or suggestions provided.
**Validates: Requirements 6.1**

### Property 10: Review Feedback Prioritization
*For any* code review result containing multiple issues, the issues should be ordered by severity (high, medium, low) with all high-severity issues appearing before medium-severity issues.
**Validates: Requirements 6.2**

### Property 11: Progress Recording Completeness
*For any* completed session, the progress tracker should record a progress entry containing session ID, user ID, timestamp, topics covered, and time spent.
**Validates: Requirements 7.1, 7.2**

### Property 12: Progress Analysis Structure
*For any* progress analysis request, the system should return a report containing categorized data: strengths, improvement areas, and at least one metric (sessions, time, or topics).
**Validates: Requirements 7.4**

### Property 13: Conversation History Display
*For any* CodeSaathi activation in a session with existing messages, the UI should display all messages from the current session in chronological order.
**Validates: Requirements 8.2**

### Property 14: Code Insertion Availability
*For any* response containing code snippets, each snippet should have an associated insertion action that can be triggered by the user.
**Validates: Requirements 8.3**

### Property 15: Error Highlighting
*For any* response discussing a specific error with line number information, the system should trigger editor highlighting for the relevant line range.
**Validates: Requirements 8.4**

### Property 16: Data Anonymization
*For any* session that has ended, the stored session data should not contain personally identifiable information (email, name, or IP address).
**Validates: Requirements 9.3**

### Property 17: Audio Data Cleanup
*For any* completed transcription operation, the system should not retain raw audio data in temporary storage or databases.
**Validates: Requirements 9.5**

### Property 18: Error Logging
*For any* system error or exception, the system should create a log entry containing timestamp, error type, and stack trace.
**Validates: Requirements 10.5**

### Property 19: Context Summarization
*For any* context that exceeds the token limit (8000 tokens), the context manager should reduce it to fit within limits while preserving error information and current file content.
**Validates: Requirements 11.2**

### Property 20: Rate Limit Backoff
*For any* API rate limit response, the system should retry the request with exponentially increasing delays (1s, 2s, 4s, 8s) up to a maximum of 4 retries.
**Validates: Requirements 11.4**

### Property 21: Token Usage Tracking
*For any* AI query, the system should record token usage (input and output tokens) in the session metadata.
**Validates: Requirements 11.5**

### Property 22: Offline Mode Activation
*For any* network connectivity loss event, the system should transition to offline mode and display an offline indicator in the UI within 5 seconds.
**Validates: Requirements 12.1**

### Property 23: Offline Cache Access
*For any* query made while in offline mode, the system should attempt to retrieve a cached response before showing an "unavailable offline" message.
**Validates: Requirements 12.2**

### Property 24: Reconnection Sync
*For any* transition from offline to online mode, the system should process all queued requests and sync progress data to the backend.
**Validates: Requirements 12.3**

## Error Handling

### Error Categories

**Client-Side Errors**
1. **Voice Input Errors**: Microphone access denied, audio format unsupported
2. **Context Collection Errors**: File read failures, workspace access issues
3. **Network Errors**: Connection timeout, offline state
4. **UI Errors**: Rendering failures, extension host crashes

**Backend Errors**
1. **Authentication Errors**: Invalid token, expired session
2. **AI Service Errors**: Bedrock throttling, model unavailable, token limit exceeded
3. **Data Errors**: DynamoDB failures, S3 access denied
4. **Validation Errors**: Invalid request format, missing required fields

### Error Handling Strategies

#### Voice Input Error Handling
```typescript
try {
  const audioData = await captureAudio();
  const transcription = await transcribe(audioData);
} catch (error) {
  if (error.type === 'MicrophoneAccessDenied') {
    showNotification('Microphone access required. Please enable in settings.');
    return;
  }
  if (error.type === 'TranscriptionFailed') {
    showNotification('Could not understand audio. Please try again.');
    return;
  }
  logError(error);
  showNotification('Voice input failed. Try typing your question.');
}
```

#### AI Service Error Handling
```typescript
async function queryAI(prompt: string, retries = 3): Promise<string> {
  try {
    return await bedrock.invoke(prompt);
  } catch (error) {
    if (error.type === 'ThrottlingException' && retries > 0) {
      await sleep(Math.pow(2, 4 - retries) * 1000);
      return queryAI(prompt, retries - 1);
    }
    if (error.type === 'TokenLimitExceeded') {
      const shorterPrompt = summarizeContext(prompt);
      return queryAI(shorterPrompt, 0);
    }
    throw new AIServiceError('Failed to generate response', error);
  }
}
```

#### Network Error Handling
```typescript
class NetworkManager {
  private isOnline = true;
  private requestQueue: Request[] = [];
  
  async sendRequest(request: Request): Promise<Response> {
    if (!this.isOnline) {
      // Try cache first
      const cached = await this.cache.get(request);
      if (cached) return cached;
      
      // Queue for later
      this.requestQueue.push(request);
      throw new OfflineError('Request queued for when online');
    }
    
    try {
      return await fetch(request);
    } catch (error) {
      if (error.type === 'NetworkError') {
        this.handleOffline();
        throw new OfflineError('Network unavailable');
      }
      throw error;
    }
  }
  
  private handleOffline() {
    this.isOnline = false;
    this.showOfflineIndicator();
    this.startConnectivityCheck();
  }
  
  private async startConnectivityCheck() {
    const interval = setInterval(async () => {
      if (await this.checkConnectivity()) {
        this.isOnline = true;
        this.hideOfflineIndicator();
        await this.syncQueuedRequests();
        clearInterval(interval);
      }
    }, 5000);
  }
}
```

#### Graceful Degradation
```typescript
interface FeatureAvailability {
  voiceInput: boolean;
  aiResponses: boolean;
  codeReview: boolean;
  progressSync: boolean;
}

function getAvailableFeatures(isOnline: boolean, hasCache: boolean): FeatureAvailability {
  if (isOnline) {
    return {
      voiceInput: true,
      aiResponses: true,
      codeReview: true,
      progressSync: true
    };
  }
  
  return {
    voiceInput: false,
    aiResponses: hasCache,
    codeReview: false,
    progressSync: false
  };
}
```

### Error Messages

All error messages should be:
1. **Student-friendly**: Avoid technical jargon
2. **Actionable**: Suggest what the student can do
3. **Bilingual**: Provide in student's preferred language

Example error messages:
```typescript
const errorMessages = {
  microphoneAccess: {
    english: 'CodeSaathi needs microphone access. Please enable it in your browser settings.',
    hinglish: 'CodeSaathi ko microphone access chahiye. Please browser settings mein enable karein.',
    hindi: 'कृपया ब्राउज़र सेटिंग्स में माइक्रोफ़ोन एक्सेस सक्षम करें।'
  },
  networkError: {
    english: 'No internet connection. Some features are limited offline.',
    hinglish: 'Internet connection nahi hai. Kuch features offline limited hain.',
    hindi: 'इंटरनेट कनेक्शन नहीं है। कुछ सुविधाएं ऑफ़लाइन सीमित हैं।'
  },
  aiServiceError: {
    english: 'AI service temporarily unavailable. Please try again in a moment.',
    hinglish: 'AI service abhi available nahi hai. Thodi der mein try karein.',
    hindi: 'AI सेवा अस्थायी रूप से अनुपलब्ध है। कृपया कुछ देर में पुनः प्रयास करें।'
  }
};
```

## Testing Strategy

### Dual Testing Approach

CodeSaathi requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Test specific error scenarios (microphone denied, network timeout)
- Test UI component rendering with sample data
- Test API endpoint responses with mock data
- Test specific Hinglish phrases and code examples
- Test integration between extension and backend

**Property Tests**: Verify universal properties across all inputs
- Test that all queries generate responses (Property 1)
- Test context collection completeness across random code samples (Property 3)
- Test error handling across random error types (Property 18)
- Test offline mode behavior across random network states (Property 22)
- Test token tracking across random query sizes (Property 21)

### Property-Based Testing Configuration

**Library Selection**: 
- **Frontend (TypeScript)**: fast-check
- **Backend (TypeScript/Lambda)**: fast-check
- **Integration Tests**: fast-check with AWS SDK mocks

**Test Configuration**:
```typescript
import fc from 'fast-check';

// Minimum 100 iterations per property test
const testConfig = {
  numRuns: 100,
  verbose: true
};

// Example property test
describe('Context Collection', () => {
  it('Property 3: Context includes required fields', () => {
    fc.assert(
      fc.property(
        fc.record({
          filePath: fc.string(),
          language: fc.constantFrom('typescript', 'python', 'java'),
          cursorLine: fc.nat(),
          cursorColumn: fc.nat()
        }),
        (editorState) => {
          const context = contextCollector.collect(editorState);
          
          // Feature: code-saathi, Property 3: Context Collection Completeness
          expect(context).toHaveProperty('activeFile');
          expect(context).toHaveProperty('language');
          expect(context).toHaveProperty('cursorPosition');
          expect(context).toHaveProperty('sessionId');
        }
      ),
      testConfig
    );
  });
});
```

**Test Tagging Format**:
Each property test must include a comment referencing the design property:
```typescript
// Feature: code-saathi, Property 1: Query Processing Completeness
// Feature: code-saathi, Property 3: Context Collection Completeness
// Feature: code-saathi, Property 19: Context Summarization
```

### Unit Test Strategy

**Frontend Unit Tests**:
- Voice controller: Test recording start/stop, audio playback
- Context collector: Test file reading, error extraction, import parsing
- UI components: Test rendering, user interactions, state updates
- Network manager: Test offline detection, request queuing, sync

**Backend Unit Tests**:
- Lambda handlers: Test request validation, response formatting
- Teaching engine: Test prompt building, response parsing
- Code reviewer: Test issue detection, feedback generation
- Progress tracker: Test data aggregation, pattern analysis

**Integration Tests**:
- End-to-end flow: Voice input → transcription → AI response → TTS
- Context flow: Code error → context collection → AI analysis → suggestion
- Offline flow: Network loss → offline mode → cache access → reconnection sync
- Progress flow: Session activity → progress recording → analytics → display

### Test Data Generation

**Generators for Property Tests**:
```typescript
// Code context generator
const codeContextGen = fc.record({
  activeFile: fc.string(),
  language: fc.constantFrom('typescript', 'python', 'java', 'javascript'),
  cursorPosition: fc.record({
    line: fc.nat(1000),
    column: fc.nat(200)
  }),
  selectedText: fc.option(fc.string()),
  errors: fc.array(fc.record({
    message: fc.string(),
    line: fc.nat(1000),
    severity: fc.constantFrom('error', 'warning')
  }))
});

// Query generator
const queryGen = fc.record({
  text: fc.string(),
  language: fc.constantFrom('hinglish', 'hindi', 'english'),
  context: codeContextGen
});

// Session data generator
const sessionDataGen = fc.record({
  sessionId: fc.uuid(),
  userId: fc.uuid(),
  messages: fc.array(fc.record({
    role: fc.constantFrom('user', 'assistant'),
    content: fc.string(),
    timestamp: fc.nat()
  }))
});
```

### Testing Priorities

**High Priority** (Must test before hackathon demo):
1. Voice input and transcription (Property 1, 2)
2. Context collection (Property 3, 4)
3. AI response generation (Property 1, 8)
4. Basic UI functionality (Property 13, 14)
5. Error handling (Property 18)

**Medium Priority** (Important for production):
1. Progress tracking (Property 11, 12)
2. Code review (Property 9, 10)
3. Offline mode (Property 22, 23, 24)
4. Language preferences (Property 7)

**Lower Priority** (Nice to have):
1. Advanced context features (Property 5, 6)
2. Token optimization (Property 19, 21)
3. Rate limiting (Property 20)

### Mock Services for Testing

```typescript
// Mock AWS Bedrock
class MockBedrockService {
  async invoke(prompt: string): Promise<string> {
    // Return deterministic responses for testing
    if (prompt.includes('error')) {
      return 'Yeh error aa raha hai kyunki...';
    }
    return 'Mock teaching response';
  }
}

// Mock Amazon Transcribe
class MockTranscribeService {
  async transcribe(audio: Buffer): Promise<string> {
    return 'mock transcribed text';
  }
}

// Mock DynamoDB
class MockDynamoDB {
  private data = new Map();
  
  async putItem(params: any): Promise<void> {
    this.data.set(params.Key, params.Item);
  }
  
  async getItem(params: any): Promise<any> {
    return this.data.get(params.Key);
  }
}
```

### Performance Testing

While not part of correctness properties, performance should be monitored:
- Voice transcription latency: Target < 2 seconds
- AI response time: Target < 3 seconds (95th percentile)
- Context collection time: Target < 500ms
- UI rendering time: Target < 100ms

Use AWS X-Ray for distributed tracing and CloudWatch for metrics collection.
