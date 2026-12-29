# AI application engineering: learning handbook

One place to revise concepts, trace code, and prepare an honest project explanation. Read the [application README](https://github.com/tlsomashekar/employee-leave-ai-assistant) for setup and [roadmap](ROADMAP.md) for exercises. Examples use the employee-leave application. Status reflects source reviewed on 1 November 2026; migrated here on 14 November 2026 without a new runtime review.

## Contents

1. [Project explanation](#1-the-project-in-30-seconds)
2. [Concepts](#2-the-concepts-in-plain-language)
3. [Current architecture and source map](#3-current-architecture)
4. [Structured extraction](#4-structured-extraction)
5. [Tool calling and MCP](#5-tool-calling-and-mcp)
6. [RAG pipelines](#6-rag-two-pipelines)
7. [Planned reliability design](#7-reliability-desired-next-design)
8. [Tradeoffs](#8-tradeoffs-to-defend)
9. [Interview questions](#9-interview-question-bank)
10. [Revision and demo routes](#10-revision-and-demo-routes)

## 1. The project in 30 seconds

“I am building a Java employee-leave assistant to learn AI application engineering. It calls Gemini through Spring AI, extracts structured requests, uses tools for employee facts, retrieves policy context with RAG, and exposes a balance tool over MCP to a separate client. My next milestones are deterministic assessment, tests, and measured evaluations. It uses synthetic data and does not approve or book leave.”

Add personal learning claims after doing the experiments yourself.

## 2. The concepts in plain language

| Concept | Simple meaning | Example here | Common mistake |
| --- | --- | --- | --- |
| LLM | Generates a response from context and learned patterns | Gemini answers `/ai` | Assuming it knows current balances |
| Token | A unit of text processed by a model | Prompt, tools, policy context, output | Treating tokens as words |
| Context window | Bounded capacity for context and generation | Question plus retrieved policy | Adding unlimited history/documents |
| System instruction | Application guidance for model behavior | “Do not invent balances” | Treating guidance as enforced access control |
| Structured output | Map generated content into a defined shape | `LeaveRequest` | Assuming valid JSON means valid dates |
| Tool calling | Model requests a function; application executes it | Fetch John’s balance | Assuming the model executes Java |
| Embedding | Numeric representation useful for comparing meaning | Policy and question vectors | Treating similarity as truth |
| Vector store | Stores/searches embeddings and associated documents | `SimpleVectorStore` | Assuming storage ensures grounded answers |
| RAG | Retrieve relevant context and supply it to the model | Find the carry-forward rule | Confusing retrieval with training |
| MCP | Protocol to discover and invoke server capabilities | Remote balance tool | Assuming it is a model or authorization system |
| Memory | Previous conversation context supplied to future calls | Planned follow-up clarification | Assuming HTTP chat remembers prior requests |
| Evaluation | Repeatable checks against expected behavior | Planned labeled datasets | Judging quality from one good answer |

### Choose the mechanism

```mermaid
flowchart TD
    Q[What does this step need?] --> Shape[Extract fields from text]
    Q --> Docs[Find a policy passage]
    Q --> Fact[Read an employee balance]
    Q --> Rule[Calculate eligibility]
    Shape --> Structured[Structured output plus validation]
    Docs --> RAG[RAG plus evidence]
    Fact --> Tool[Tool backed by a trusted service]
    Rule --> Java[Deterministic Java rules]
    Tool --> Remote{Separate reusable server?}
    Remote -->|Yes| MCP[MCP adapter]
    Remote -->|No| Local[Local tool adapter]
```

This is a design guide. Deterministic eligibility is planned; the current prompt delegates comparison to the model.

## 3. Current architecture

```mermaid
flowchart TB
    User[HTTP caller] --> Chat[ChatController]
    Chat <--> Gemini[Gemini chat model]
    Chat --> Tools[Three local Tool methods]
    Tools --> Balance[EmployeeService]
    Tools --> Policy[LeavePolicyService]
    Tools --> Dates[DateCalculationService]
    User --> Knowledge[KnowledgeController]
    Knowledge --> Advisor[QuestionAnswerAdvisor]
    Advisor --> Store[SimpleVectorStore]
    Store <--> Embed[Gemini embedding model]
    Knowledge <--> Gemini
    Client[Separate MCP client] --> MCP[LeaveMcpTools]
    MCP --> Mock[Duplicated balance switch]
```

The controller constructs services with `new`. The MCP balance switch is separate from `EmployeeService`. Three policy documents are embedded at startup.

### Follow the source

| Question | Source |
| --- | --- |
| Where are model calls and local tools? | [ChatController](https://github.com/tlsomashekar/employee-leave-ai-assistant/blob/master/src/main/java/com/java/example/springai/controller/ChatController.java) |
| What is the extracted schema? | [LeaveRequest](https://github.com/tlsomashekar/employee-leave-ai-assistant/blob/master/src/main/java/com/java/example/springai/model/LeaveRequest.java) |
| Where are balances stored? | [EmployeeService](https://github.com/tlsomashekar/employee-leave-ai-assistant/blob/master/src/main/java/com/java/example/springai/service/EmployeeService.java) |
| Where are weekends excluded? | [DateCalculationService](https://github.com/tlsomashekar/employee-leave-ai-assistant/blob/master/src/main/java/com/java/example/springai/service/DateCalculationService.java) |
| What does policy promise? | [LeavePolicyService](https://github.com/tlsomashekar/employee-leave-ai-assistant/blob/master/src/main/java/com/java/example/springai/service/LeavePolicyService.java) |
| What is indexed? | [KnowledgeConfig](https://github.com/tlsomashekar/employee-leave-ai-assistant/blob/master/src/main/java/com/java/example/springai/config/KnowledgeConfig.java) |
| How is retrieval attached? | [KnowledgeController](https://github.com/tlsomashekar/employee-leave-ai-assistant/blob/master/src/main/java/com/java/example/springai/controller/KnowledgeController.java) |
| What is exposed remotely? | [LeaveMcpTools](https://github.com/tlsomashekar/employee-leave-ai-assistant/blob/master/src/main/java/com/java/example/springai/LeaveMcpTools.java) |

## 4. Structured extraction

```mermaid
flowchart LR
    Text[Employee message] --> Prompt[Extraction instructions]
    Prompt --> Model[Model response]
    Model --> Record[LeaveRequest record]
    Record --> Validation[Domain validation - planned]
    Validation --> Decision[Accept or clarify]
```

Input: “John needs annual leave from 2026-11-10 to 2026-11-12.” Expected fields include John, annual leave, and the ISO dates. A reason was not supplied; evaluate that none is invented. Missing-value representation is not an enforced contract yet.

**Remember:** parsing, schema validation, domain validation, and factual correctness are different checks. `2026-02-30` is a JSON string but not a valid date. An end-before-start range can contain valid dates but be invalid for this use case.

**Try:** label 20 messages with missing employees, contradictory dates, and “next Monday.” Define a reference date/timezone for relative dates. Measure each field independently.

## 5. Tool calling and MCP

Successful remote balance path:

```mermaid
sequenceDiagram
    actor U as User
    participant C as MCP client app
    participant M as Gemini
    participant S as MCP server
    C->>S: Initialize and list tools
    S-->>C: Names, descriptions, input schemas
    U->>C: What is John's balance?
    C->>M: Question plus tool definitions
    M-->>C: Tool request with employeeName John
    C->>S: Invoke get_leave_balance
    S-->>C: Balance result
    C->>M: Tool result as context
    M-->>C: Final answer
    C-->>U: Answer
```

**Who executes what?** Gemini selects a tool request. Spring AI and client infrastructure execute it. The server returns data. Gemini composes an answer. The model may choose incorrectly, so evaluate tool selection separately.

**Local versus remote:** `@Tool` integrates local methods with model tool calls. `@McpTool` exposes a capability to MCP clients. MCP adds discovery, schemas, transport, lifecycle, and connection failures to understand.

**Access boundary:** employee authorization belongs in trusted services. A prompt cannot establish the caller’s identity or permissions.

**Try:** compare John, ` JOHN `, unknown, and blank names through both adapters. The current adapters normalize input differently. Record that before unifying them.

## 6. RAG: two pipelines

```mermaid
flowchart LR
    subgraph Ingestion[Ingestion - currently at startup]
        Docs[Three policy documents] --> Embed[Embedding model]
        Embed --> Store[Vector store]
    end
    subgraph Answering[Question answering]
        Q[User question] --> QE[Embed query and search]
        QE --> Context[Retrieved policy text]
        Context --> Prompt[Question plus context]
        Prompt --> LLM[Chat model]
        LLM --> Answer[Answer]
    end
    Store --> QE
```

**Why:** relevant company policy enters context at request time. Retrieval does not update model weights.

**Limits:** retrieval can select irrelevant or outdated passages; generation can misread them. The API currently returns text without source references. Grounding and source presentation need verification.

**Parameters:** chunk size controls the retrieval unit; overlap preserves neighboring context; top-k limits match count; thresholds can reject weak matches; metadata can restrict policy version/type. The current three short documents do not constitute a full chunking pipeline.

**Try:** label the correct document for each question. Measure retrieval hit rate first, then final answer correctness. Include unanswerable questions.

## 7. Reliability: desired next design

```mermaid
flowchart LR
    Message[Message] --> Extract[Extract fields]
    Extract --> Validate[Validate or clarify]
    Validate --> Facts[Fetch balance and policy]
    Facts --> Rules[Java date and eligibility rules]
    Rules --> Explain[Model explains typed result]
    Explain --> Response[Assessment with evidence]
```

This is **planned**. It makes arithmetic and eligibility reproducible while retaining natural language. Manager approval remains separate.

Concrete issue: policy excludes public holidays; the calculator only excludes weekends. Configure a synthetic weekday holiday, demonstrate the failing case, fix it, and retain the regression test. This becomes an interview story with evidence. The failing regression test now lives at `src/test/java/com/java/example/springai/service/DateCalculationServiceTest.java`.

## 8. Tradeoffs to defend

| Choice | Learning benefit | Limitation / next decision |
| --- | --- | --- |
| Java / Spring AI | Build on backend skills | Understand the prompt/tool loop behind fluent APIs |
| One HR use case | Compare patterns against the same facts | Fixtures are not a real HR integration |
| In-memory store | Easy setup and inspection | Rebuilds on restart; persistence is a later exercise |
| Separate MCP client | Makes the protocol boundary visible | Two applications to run and test |
| Text tool results | Easy to inspect | Typed results simplify comparison and validation |
| Model-driven assessment | Demonstrates multi-tool reasoning | Authoritative eligibility should use Java rules |

## 9. Interview question bank

Use the separate [interview questions and short answers](../interviews/QUESTIONS.md). Trace each answer to code or experiment evidence.

## 10. Revision and demo routes

**15-minute revision:** 3 minutes concepts; 4 tool/MCP sequence; 3 RAG pipelines; 3 tradeoffs/gaps; 2 explain your latest completed experiment without notes.

**Five-minute demo:** 30 seconds use case; 60 extraction; 60 balance/tool interaction; 60 policy question; 60 tested failure or limitation; 30 next decision. Capture an actual trace before claiming tool invocation. A plausible balance answer alone is not proof of tool use.

**Weekly loop:** explain -> implement one change -> test -> record evidence -> revise the explanation. Commit meaningful increments with the problem and result in the message.

## Official references

Live docs describe Spring AI 2.1.x; this project's BOM is being moved from the old 2.0.1 pin to the **2.1.1** target — see the [roadmap stack baseline](ROADMAP.md). Spring AI 2.0.4/2.1.1 shipped in December 2026: the newer lines fix 13 CVEs carried by the 2.0.1 pin, and 2.1 adds the MCP 2026-07-28 “modern” protocol revision and the Session API. After the bump, re-verify every copied API against the pinned version before relying on tutorials or generated examples.

- [Structured output](https://docs.spring.io/spring-ai/reference/api/structured-output.html)
- [Tool calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
- [MCP client](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html)
- [MCP server](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-server-boot-starter-docs.html)
- [Spring AI project](https://spring.io/projects/spring-ai/)
