# CodeSaathi - AI Pair Programmer for Students


//Easy to understand

## Problem
Indian students learning to code face:
- Difficulty understanding English documentation
- No real-time guidance while coding
- Fear of asking "stupid" questions
- Expensive tutoring/bootcamps
- Isolation (no coding buddy)

## Solution
Voice-activated AI coding companion in VS Code that:
- Converses in Hindi + English (code-switching)
- Explains concepts in real-time
- Debugs alongside you
- Teaches by guiding, not just answering

## Core Features

### 1. Voice Interaction
- Hotkey-activated (Ctrl+Shift+V)
- Speaks in Hinglish (natural for Indian students)
- Continuous conversation (not one-off Q&A)

### 2. Context-Aware Teaching
- Analyzes current file + cursor position
- Understands project structure
- Remembers previous explanations in session

### 3. Debugging Assistant
- Reads compiler errors in Hindi
- Suggests debugging approach
- Explains error messages in simple terms

### 4. Best Practices Coach
- Code review on-demand
- Suggests optimizations
- Teaches design patterns gradually

### 5. Progress Tracking
- Identifies knowledge gaps
- Suggests learning resources
- Celebrates milestones

## Technical Requirements

### AI/ML
- **LLM**: Amazon Bedrock (Claude 3 Sonnet)
- **Speech-to-Text**: Amazon Transcribe (Hindi + English)
- **Text-to-Speech**: Amazon Polly (Indian accent)
- **Code Analysis**: Custom prompts for educational guidance

### Platform
- **IDE**: VS Code Extension
- **Backend**: AWS Lambda (serverless)
- **Database**: DynamoDB (user progress, code snippets)
- **Storage**: S3 (voice logs, session data)

### Integration
- VS Code Extension API
- Language Server Protocol (for code intelligence)
- Git integration (track learning journey)

## User Personas

### Persona 1: College Student (CS)
- Learning DSA, struggles with recursion
- Wants immediate help, not YouTube videos
- Prefers Hindi explanations

### Persona 2: Self-Taught Developer
- Learning web dev from online courses
- Gets stuck on errors, no one to ask
- Needs confidence boost

### Persona 3: Competitive Programmer
- Solving LeetCode, needs optimization tips
- Wants to understand time complexity
- Prefers quick, to-the-point guidance

## Success Metrics
- 10,000 active student users in 6 months
- Average 30 min daily usage
- 80% report "learning improved"
- 4.5+ rating on VS Code marketplace

## Differentiation

| Feature | GitHub Copilot | ChatGPT | CodeSaathi |
|---------|---------------|---------|------------|
| Voice-first | ❌ | ❌ | ✅ |
| Hinglish | ❌ | Partial | ✅ |
| Real-time IDE | ✅ | ❌ | ✅ |
| Teaching focus | ❌ | Partial | ✅ |
| Context-aware | ✅ | ❌ | ✅ |
| Free for students | ❌ | Limited | ✅ |