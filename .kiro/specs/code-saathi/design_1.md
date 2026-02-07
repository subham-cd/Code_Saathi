//easy to understand 


# CodeSaathi - System Design

## Architecture Overview
```
[VS Code Extension] ←→ [API Gateway] ←→ [Lambda Functions]
                                              ↓
                                     [Amazon Bedrock]
                                     [Transcribe/Polly]
                                              ↓
                                        [DynamoDB]
                                        [S3 Storage]
```

## Component Details

### 1. VS Code Extension

**Responsibilities**:
- Capture voice input (microphone access)
- Extract code context (current file, cursor, project)
- Display AI responses (voice + text overlay)
- Handle hotkeys

**Tech Stack**:
- TypeScript
- VS Code Extension API
- Web Audio API (recording)

**Key Files**:
```
extension.ts          // Main entry point
voiceHandler.ts       // Audio recording/streaming
codeContextor.ts      // Extract code + cursor info
uiOverlay.ts          // Display responses
apiClient.ts          // Call AWS backend
```

### 2. Backend API (AWS Lambda)

**Endpoints**:

**POST /ask**
```json
{
  "audio": "base64_audio_data",
  "code_context": {
    "current_file": "main.py",
    "code": "def factorial(n):\n  return n",
    "cursor_line": 2,
    "language": "python",
    "error_message": "RecursionError"
  },
  "session_id": "uuid",
  "user_id": "student_123"
}
```

**Response**:
```json
{
  "audio_response": "base64_audio",
  "text_response": "Recursion mein base case bhool gaya...",
  "code_suggestion": "def factorial(n):\n  if n == 0: return 1\n  return n * factorial(n-1)",
  "highlights": [2, 3]
}
```

### 3. AI Processing Pipeline

**Step 1: Voice to Text**
```python
# Amazon Transcribe
audio_stream → Transcribe(language="hi-IN") → text
# Output: "yaar factorial function mein error aa raha hai"
```

**Step 2: Code Analysis + Teaching**
```python
# Build prompt for Bedrock
prompt = f"""
You are CodeSaathi, a friendly coding buddy for Indian students.
Speak in Hinglish (mix Hindi and English naturally).

Student's question: {transcribed_text}
Current code:
{code_context}
Error (if any): {error_message}

Guidelines:
- Explain like a friend, not a teacher
- Use simple analogies
- Don't give direct answer, guide thinking
- Be encouraging
- Mix Hindi and English naturally

Response format:
{{
  "explanation": "Your Hinglish explanation",
  "code_fix": "Suggested code",
  "teaching_point": "Key concept to learn"
}}
"""

bedrock_response = bedrock.invoke(model="claude-3-sonnet", prompt=prompt)
```

**Step 3: Text to Voice**
```python
# Amazon Polly
response_text → Polly(voice="Aditi", language="hi-IN") → audio
```

### 4. Context Management

**Session State (DynamoDB)**:
```json
{
  "session_id": "abc-123",
  "user_id": "student_456",
  "conversation_history": [
    {
      "timestamp": "2026-02-05T18:00:00Z",
      "question": "for loop kaise likhen",
      "response": "Dekh, for loop mein...",
      "code_shown": "for(int i=0; i<10; i++)"
    }
  ],
  "current_project": {
    "language": "javascript",
    "framework": "react",
    "files": ["App.js", "index.js"]
  },
  "learning_profile": {
    "weak_concepts": ["recursion", "closures"],
    "strong_concepts": ["loops", "arrays"],
    "last_active": "2026-02-05"
  }
}
```

### 5. Code Intelligence

**AST (Abstract Syntax Tree) Parsing**:
```python
import ast  # For Python
# Parse code to understand structure
tree = ast.parse(code)

# Extract:
- Functions defined
- Variables in scope
- Import statements
- Syntax errors
```

**Context Builder**:
```python
context = {
  "file_type": detect_language(file_extension),
  "imports": extract_imports(code),
  "functions": extract_functions(code),
  "cursor_context": get_surrounding_lines(cursor_line, 5),
  "potential_issues": static_analysis(code)
}
```

### 6. Prompt Engineering

**System Prompt for Bedrock**:
```
You are CodeSaathi, a friendly AI coding companion for Indian students.

Personality:
- Speak like a supportive senior (bhai/didi)
- Use Hinglish naturally (70% Hindi, 30% English for tech terms)
- Be patient and encouraging
- Celebrate small wins

Teaching Philosophy:
- Socratic method: Ask guiding questions
- Don't spoon-feed answers
- Relate to real-world examples
- Build on previous explanations

Language Rules:
- Tech terms in English: "function", "loop", "variable"
- Explanations in Hindi: "dekh", "samajh", "kaise"
- Natural code-switching: "Tumne yeh variable declare kiya, but scope ka issue hai"

Avoid:
- Talking down to student
- Overly formal language
- Giving up too much info at once
```

### 7. Smart Features

**A. Error Explanation**:
```python
def explain_error(error_type, error_message, code):
    # Map technical errors to Hinglish
    error_map = {
        "SyntaxError": "Arre, syntax galat hai. Matlab likha kuch galat hai.",
        "NameError": "Yeh variable define nahi kiya tune.",
        "TypeError": "Data type match nahi ho raha."
    }
    
    simple_explanation = error_map.get(error_type)
    
    # Use LLM for specific fix
    prompt = f"Error: {error_message}\nCode: {code}\nExplain in Hinglish for beginner"
    return bedrock.invoke(prompt)
```

**B. Proactive Suggestions**:
```python
# Detect common patterns
if detect_pattern(code, "nested_loops_3_deep"):
    suggestion = "Bhai, 3 nested loops performance issue de sakte hain. Koi better approach sochte hain?"
    
if detect_pattern(code, "no_error_handling"):
    suggestion = "Try-catch add kar le, production mein crash nahi hoga"
```

**C. Learning Path**:
```python
# Track concept progression
concepts_graph = {
    "variables": ["data_types", "scope"],
    "loops": ["for", "while", "nested_loops"],
    "functions": ["parameters", "return", "recursion"]
}

# Suggest next topic
if student_knows("loops") and not student_knows("functions"):
    suggestion = "Loops achhe se aa gaye! Ab functions seekhte hain?"
```

## Scalability

**Phase 1 (MVP)**:
- Single language (Python)
- Hindi + English only
- 1000 concurrent users

**Phase 2**:
- Add JavaScript, Java, C++
- Regional languages (Tamil, Bengali)
- 10,000 concurrent users
- Team coding (multiple students, one CodeSaathi)

**Phase 3**:
- All major languages
- IDE integration (IntelliJ, PyCharm)
- 100,000 users
- Personalized learning paths

## Cost Estimation

**For 10,000 students, 30 min daily usage**:
- Transcribe: $0.0004/sec × 1800 sec × 10k × 30 days = $216k
- Bedrock: $0.003/1K tokens × 2K avg × 10k × 30 = $1.8k
- Polly: $0.000004/char × 500 × 10k × 30 = $600
- Lambda + Storage: ~$2k

**Total: ~$220k/month** (optimize with caching, batching)

**Revenue Model**:
- Free tier: 100 queries/month
- Student plan: ₹99/month unlimited
- Institution plan: Bulk pricing

## Security & Privacy

- Voice data encrypted in transit (TLS)
- Audio deleted after transcription
- Code never stored permanently
- Anonymous usage analytics only
- GDPR/student data protection compliant

## Innovation Highlights

1. **Voice-first for accessibility** (typing se break nahi hota)
2. **Hinglish = cultural fit** (how students actually think)
3. **Teaching > Answering** (long-term learning)
4. **IDE-integrated** (workflow mein seamlessly fits)
5. **Context-aware** (not generic chatbot)