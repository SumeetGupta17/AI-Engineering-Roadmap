# Phase 5: LLM Frameworks & AI Agents
## 1. LangChain Fundamentals
1. LangChain Architecture
2. LangChain Components
3. Models (Chat Models & LLMs)
4. Model Providers (Gemini, OpenAI, Hugging Face)
5. Prompt Templates
6. Chat Prompt Templates
7. Message Types (System, Human, AI, Tool)
8. Output Parsers
9. Structured Output
10. Runnable Interface
11. Chains
12. LCEL vs Traditional Chains
    
## 2. LangChain Expression Language (LCEL)
1. Runnable Interface
2. RunnableSequence
3. RunnableParallel
4. RunnablePassthrough
5. RunnableLambda
6. RunnableBranch
7. RunnableAssign
8. RunnableConfig
9. Input & Output Schemas
10. Streaming
11. Async Execution
12. Batch Execution
13. Error Handling & Retries
    
## 3. LangChain Retrievers
1. Retriever Architecture
2. BaseRetriever
3. Vector Store Retrievers
4. Similarity Search
5. MMR Search
6. Metadata Filtering
7. Multi-Query Retriever
8. Contextual Compression Retriever
9. Parent Document Retriever
10. Self-Query Retriever
11. Ensemble Retriever
12. Custom Retrievers
13. Retriever Evaluation
    
## 4. LangGraph Fundamentals
1. LangGraph Architecture
2. Graph-Based Workflows
3. StateGraph
4. Graph Compilation
5. Graph Execution
6. Graph Visualization
7. LangGraph vs LangChain
8. Workflow vs Agent
   
## 5. State & Nodes
1. State Schema
2. TypedDict
3. Pydantic State
4. MessagesState
5. Nodes
6. Node Functions
7. State Updates
8. Reducers
9. Annotated Types
10. add_messages
11. State Persistence
12. Runtime Context
    
## 6. Edges & Conditional Routing
1. START & END
2. Normal Edges
3. Conditional Edges
4. Routing Functions
5. Command API
6. Send API
7. Parallel Execution
8. Fan-out & Fan-in
9. Cyclic Workflows
10. Subgraphs
    
## 7. Tool Calling
1. Tool Architecture
2. Defining Custom Tools
3. @tool Decorator
4. Tool Schemas
5. Tool Descriptions
6. ToolNode
7. tools_condition
8. Tool Binding
9. Tool Execution
10. Tool Error Handling
11. Parallel Tool Calling
12. Tool Selection & Routing
    
## 8. Function Calling
1. Function Calling Fundamentals
2. JSON Schema
3. Function Definitions
4. Tool Calling vs Function Calling
5. Structured Function Arguments
6. Argument Validation
7. Function Execution
8. Parallel Function Calling
9. Error Handling
10. Provider-Specific Function Calling
    
## 9. AI Agents
1. Agent Architecture
2. Agentic Workflow
3. ReAct Architecture
4. Reasoning & Acting
5. Tool Selection
6. Agent Executors
7. Agent State
8. Agent Planning
9. Reflection
10. Self-Correction
11. Agent Termination
12. Agent Evaluation
13. Agent Reliability
    
## 10. Multi-Agent Systems
1. Multi-Agent Architecture
2. Supervisor Pattern
3. Network Pattern
4. Hierarchical Agents
5. Sequential Agents
6. Parallel Agents
7. Agent Handoff
8. Agent Communication
9. Shared State
10. Agent Coordination
11. Task Delegation
12. Multi-Agent Evaluation
    
## 11. Agent Memory
1. Short-Term Memory
2. Long-Term Memory
3. Conversation History
4. Checkpointing
5. Thread Management
6. Memory Stores
7. Semantic Memory
8. Episodic Memory
9. Procedural Memory
10. Memory Retrieval
11. Memory Management Strategies
    
## 12. Human-in-the-Loop (HITL)
1. HITL Architecture
2. Interrupt Mechanism
3. Interrupt & Resume
4. Approval Workflows
5. Human Review
6. State Inspection
7. State Modification
8. Checkpoint-Based Recovery
9. Rejection & Retry
10. Production Use Cases
    
## 13. MCP (Model Context Protocol)
1. MCP Architecture
2. MCP Client
3. MCP Server
4. MCP Host
5. MCP Protocol
6. Resources
7. Tools
8. Prompts
9. Transport Mechanisms
10. STDIO Transport
11. Streamable HTTP
12. Tool Discovery
13. Tool Execution
14. Authentication & Authorization
15. MCP Security
16. Building a Custom MCP Server
17. Integrating MCP with LangChain/LangGraph
