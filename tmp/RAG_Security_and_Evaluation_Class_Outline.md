# RAG Security and Evaluation — Class Outline


## 1. The central design problem

We have built a functioning RAG application. How do we make it safe, trustworthy, reliable and eventually suitable for production?

The class progressively answers three fundamental questions:

1. **Can we trust what goes into the LLM?** — Input security, privacy and prompt injection.
2. **Can we trust what comes out of the LLM?** — Output security and guardrails.
3. **How do we know whether the system is actually working well?** — Evaluation and systematic improvement.

## 2. End-to-end teaching flow

```text
START — We are building Bookworm, an AI reading assistant
  │
  │  Requirements:
  │  • Answer questions across 13 novels
  │  • Ground answers in the original documents
  │  • Provide citations
  │  • Protect the application and its users
  │  • Measure and continuously improve answer quality
  │
  ▼
[P0] INFRASTRUCTURE — What models do we need, and where should they run?
  │
  ├── Generation model ──── GPT-6-Luna
  ├── Embedding model ───── text-embedding-3-small
  ├── Safety model ──────── Llama Guard 3 8B
  └── Evaluation model ──── GPT-6-Luna as an LLM judge
  │
  ├── Hosted vs. locally hosted models
  ├── Ollama and OpenAI-compatible APIs
  └── One SDK, different endpoints
  │
  ▼
[P1] BASELINE — How do we build a functioning RAG application?
  │
  ├── OFFLINE: Prepare the knowledge base
  │     ├── Load 13 novels
  │     ├── Chunk into 300 words with 60-word overlap
  │     ├── Generate embeddings → 8,509 vectors
  │     └── Store vectors, text and metadata in ChromaDB
  │
  └── ONLINE: Answer a reader's question
        ├── Embed the question
        ├── Retrieve top-k relevant chunks
        ├── Why might the nearest chunk not contain the answer?
        ├── Expand context using neighbouring chunks
        ├── Construct the prompt with numbered passages
        └── Generate a grounded answer with citations
  │
  ▼
We now have a working RAG application.
But is a working application necessarily a trustworthy application?
  │
  ▼
[P2] THREAT MODELLING — What could possibly go wrong?
  │
  ├── Can users manipulate the model's instructions?
  │     → Direct prompt injection
  │
  ├── Can documents themselves contain malicious instructions?
  │     → Indirect prompt injection
  │
  ├── What if users inadvertently submit personal information?
  │     → PII exposure to external APIs and logs
  │
  ├── What if users ask questions outside the application's purpose?
  │     → Inappropriate or out-of-domain requests
  │
  ├── What if a legitimate question produces an unsafe answer?
  │     → Unsafe output, information leakage, fabricated citations
  │
  └── What if the answer looks convincing but is incorrect?
        → Retrieval failures, hallucinations, evaluation gap
  │
  ▼
Run ordinary, tricky and adversarial requests through the baseline.
Inspect the question, retrieved passages and generated answer.
  │
  ▼
Identify three untrusted surfaces:
  • User input
  • Retrieved documents
  • Generated output
  │
  ▼
══════════════════════ SECURITY & PRIVACY ══════════════════════
  │
  ▼
[P3] PROMPT INJECTION — How do we prevent instructions from
     untrusted sources from controlling the LLM?
  │
  ├── First, understand what the model receives
  │     ├── System instructions
  │     ├── Retrieved context
  │     └── User question
  │
  ├── Where can an attack originate?
  │     ├── Direct injection   → user's question
  │     └── Indirect injection → retrieved document
  │
  ├── DETECTION — Can we identify malicious instructions?
  │     │
  │     ├── Layer 1: Rule-based detection
  │     │     ├── Regular expressions
  │     │     ├── Known suspicious instruction patterns
  │     │     └── Fast, explainable, but limited coverage
  │     │
  │     └── Layer 2: ML-based detection
  │           ├── Fine-tuned DeBERTa injection classifier
  │           ├── Injection probability-like score
  │           ├── Threshold-based decision (0.5)
  │           └── False positives vs. false negatives
  │
  ├── What if our detectors reject legitimate book passages?
  │     ├── Evaluate on ordinary questions
  │     ├── Evaluate on 200 sampled document chunks
  │     └── Understand the cost of over-blocking
  │
  ├── PREVENTION — What if detection fails?
  │     ├── Move trusted instructions into the system message
  │     ├── Explicitly delimit retrieved passages
  │     ├── Treat passages as data, not instructions
  │     └── Never place actual secrets inside prompts
  │
  └── Where should injection detection run?
        ├── On user input       → reject suspicious requests
        └── On retrieved chunks → discard suspicious passages
  │
  ▼
The model is now better protected against malicious instructions.
But even an entirely innocent request can create a security problem.
  │
  ▼
[P4] DATA PRIVACY — What information should never reach the LLM?
  │
  ├── Trace the journey of a user's personal information
  │     User → Application → Embedding API / LLM API / Logs
  │
  ├── What is Personally Identifiable Information (PII)?
  │     ├── Names
  │     ├── Email addresses
  │     ├── Phone numbers
  │     └── Credit card numbers
  │
  ├── How do we detect it automatically?
  │     └── Microsoft Presidio
  │           ├── Analyzer → entity type, position, confidence
  │           └── Anonymizer → transformation
  │
  ├── Should we remove every detected name?
  │     ├── Reader's name → potentially sensitive
  │     ├── Novel character's name → needed for retrieval
  │     └── Domain-specific exceptions and their limitations
  │
  ├── How should sensitive information be transformed?
  │     ├── Redaction
  │     ├── Masking
  │     ├── Pseudonymization
  │     ├── Tokenization
  │     ├── Hashing
  │     └── Generalization
  │
  └── Decision for Bookworm:
        Replace detected personal information with placeholders
        BEFORE retrieval, external model calls and application logging.
  │
  ▼
Personal information is protected by another layer of checks.
But a request can contain neither PII nor malicious instructions
and still be something the application should not answer.
  │
  ▼
[P5] CONTENT SAFETY — Should the application answer this request?
  │
  ├── What is the difference between security and content safety?
  │     ├── Security → Is someone manipulating the system?
  │     └── Safety   → Is the requested or generated content acceptable?
  │
  ├── Can traditional keyword filtering solve this?
  │     ├── A question about murder in a novel → legitimate
  │     └── A request for harmful guidance     → unacceptable
  │
  ├── Model-based content moderation
  │     └── Llama Guard 3 8B, hosted locally with Ollama
  │           ├── Safety categories
  │           ├── Safe / unsafe classification
  │           └── Specialized advice: medical, legal, financial
  │
  ├── Compare alternative moderation systems
  │     ├── Llama Guard
  │     ├── OpenAI Moderation API
  │     └── Different policies, category coverage and false positives
  │
  ├── Should moderation happen only before generation?
  │     ├── Unsafe question → reject before spending resources
  │     └── Unsafe answer   → reject before displaying it
  │
  └── What if the safety classifier misses something?
        ├── False negatives
        ├── Application-specific policies
        └── Additional layers of protection
  │
  ▼
We now have individual security mechanisms:
  • Injection detection
  • Safer prompt construction
  • PII redaction
  • Content moderation
  │
  ▼
[P6] SYSTEM DESIGN — How do we compose these mechanisms into
     a single coherent architecture?
  │
  ├── Where should each check run?
  ├── In what order should the checks run?
  ├── Should we reject, transform or continue?
  └── What should happen when a check fails?
  │
  ▼
  ┌─────────────────────────────────────────┐
  │              INPUT GATE                 │
  │                                         │
  │  1. Prompt injection detection          │
  │       ├── Regex rules                   │
  │       └── DeBERTa classifier            │
  │                                         │
  │  2. PII detection and redaction          │
  │                                         │
  │  3. Llama Guard moderation              │
  └─────────────────────────────────────────┘
  │                         │
  │ PASS                    └── FAIL → Refusal
  ▼
Retrieve documents using the sanitized question
  │
  ▼
Inspect every retrieved passage for prompt injection
  ├── Suspicious passage → Drop
  └── Legitimate passage → Retain
  │
  ▼
Assemble trusted instructions + retained context + question
  │
  ▼
LLM generates a candidate answer
  │
  ▼
  ┌─────────────────────────────────────────┐
  │              OUTPUT GATE                │
  │                                         │
  │  1. Internal information leakage       │
  │  2. Prohibited external links           │
  │  3. Invalid citation indices            │
  │  4. Personal information leakage        │
  │  5. Llama Guard output moderation       │
  └─────────────────────────────────────────┘
  │                         │
  │ PASS                    └── FAIL → Refusal
  ▼
Return the answer to the reader
  │
  ▼
[P6] VALIDATE THE SECURITY ARCHITECTURE
  │
  ├── Does it reject malicious requests?
  ├── Does it still accept legitimate requests?
  ├── Does it remove malicious retrieved passages?
  ├── Does it prevent detected PII from reaching external APIs?
  ├── How much additional latency does each guardrail introduce?
  └── What should happen if a guardrail itself becomes unavailable?
        → Fail-open vs. fail-closed
  │
  ▼
We have a guarded RAG application.
But a safe answer is not necessarily a correct answer.
  │
  ▼
══════════════════════ RAG EVALUATION ═════════════════════════
  │
  ▼
[P7] QUALITY EVALUATION — How do we know whether RAG is working?
  │
  ├── Why is traditional accuracy insufficient?
  │     ├── Multiple valid ways of expressing an answer
  │     ├── Open-ended natural-language responses
  │     └── Multiple components responsible for the final answer
  │
  ├── Where can a RAG system fail?
  │     │
  │     ├── RETRIEVER
  │     │     ├── Correct information was never retrieved
  │     │     └── Correct information was buried among irrelevant chunks
  │     │
  │     └── GENERATOR
  │           ├── Model hallucinated despite having the right context
  │           └── Model produced a grounded but irrelevant answer
  │
  ▼
Introduce RAGAS — Evaluate each component independently
  │
  ├── RETRIEVAL EVALUATION
  │     │
  │     ├── Context Recall
  │     │     Question: Did we retrieve enough information
  │     │               to answer the question correctly?
  │     │
  │     └── Context Precision
  │           Question: Are relevant passages ranked ahead
  │                     of irrelevant ones?
  │
  └── GENERATION EVALUATION
        │
        ├── Faithfulness
        │     Question: Is every claim in the generated answer
        │               supported by the retrieved context?
        │
        └── Response Relevancy
              Question: Does the generated answer actually
                        address the user's question?
  │
  ▼
[P7] LLM-AS-A-JUDGE — How are these metrics calculated?
  │
  ├── Decompose references and answers into individual claims
  ├── Evaluate claim support using the retrieved passages
  ├── Generate reverse questions from the answer
  ├── Compare semantic similarity using embeddings
  ├── Reference-based vs. reference-free evaluation
  └── Validate whether the judge itself is reliable
  │
  ▼
[P7] THE COUNTERINTUITIVE CASE
  │
  │  Question: Who ran away with Mr Wickham?
  │  Reference: Lydia Bennet
  │  Generated answer: Georgiana Darcy
  │
  │  Faithfulness = 1.0
  │  Context recall = 0.0
  │
  └── How can an incorrect answer have perfect faithfulness?
        → The model faithfully used the wrong retrieved context.
        → A better generator is not necessarily the solution.
  │
  ▼
[P7] EXPERIMENTATION — How do we improve the system scientifically?
  │
  ├── Construct a labeled evaluation dataset
  │     └── Questions + human-written reference answers
  │
  ├── Establish a baseline
  │     └── top_k=1, window=0
  │
  ├── Change the retrieval configuration
  │     └── top_k=5, window=1
  │
  ├── Compare all four evaluation metrics
  │     ├── Did recall improve?
  │     ├── Did precision decrease?
  │     ├── Did generation quality improve?
  │     └── What trade-offs arose from increasing context?
  │
  └── Inspect individual failures, not just aggregate scores
  │
  ▼
[P7] DIAGNOSIS — Given the evaluation scores, what should we fix?
  │
  ├── Low context recall?
  │     → Improve retrieval, chunking, embeddings or top-k
  │
  ├── Recall is good, but faithfulness is low?
  │     → Improve generation prompt or model
  │
  ├── Faithfulness is good, but response relevancy is low?
  │     → Inspect answer behaviour and abstention logic
  │
  ├── Recall is good, but context precision is low?
  │     → Introduce reranking or reduce unnecessary context
  │
  └── All metrics are good?
        → Validate on a larger, representative test set
  │
  ▼
When should this evaluation happen?
  ├── Offline during development
  ├── Before releasing a configuration or model change
  └── Periodically on sampled production requests
  │
  ▼
════════════════════ APPLICATION INTEGRATION ══════════════════
  │
  ▼
[P8] DEPLOYMENT DEMONSTRATION
  │
  ├── Expose the RAG pipeline through FastAPI
  ├── Build an interactive web interface
  ├── Run guarded vs. unguarded pipelines side by side
  ├── Inspect individual guardrail decisions
  ├── Simulate malicious document insertion
  └── Observe latency, refusals and generated answers
  │
  ▼
END RESULT — A RAG application with:
  • Semantic retrieval and grounded generation
  • Direct and indirect prompt injection defenses
  • PII detection and redaction
  • Input and output moderation
  • A dual-gate security architecture
  • Component-wise evaluation
  • A systematic approach to diagnosing failures
  │
  ▼
What would still be needed for a production system?
  ├── Authentication and authorization
  ├── Document-level access controls
  ├── Rate limiting
  ├── Secure logging and monitoring
  ├── Larger security and evaluation datasets
  └── Automated regression testing
```

## 3. Mermaid diagrams for teaching

Consistent colors represent endpoints/results (green), models (blue), application logic (yellow), stored data (purple), and guardrails (red).

### 3.1 Master roadmap — from a functional system to a measurable system

```mermaid
flowchart TD
    S(["Requirements: Bookworm"]) --> P0["P0 · Infrastructure<br/>Hosted and local models"]
    P0 --> P1["P1 · Baseline RAG<br/>Index, retrieve, generate"]
    P1 --> Q1{"Is a working RAG app trustworthy?"}
    Q1 --> P2["P2 · Threat modelling<br/>Identify six failure modes"]
    P2 --> P3["P3 · Prompt injection<br/>Direct and indirect"]
    P3 --> P4["P4 · Data privacy<br/>Detect and redact PII"]
    P4 --> P5["P5 · Content safety<br/>Moderate requests and answers"]
    P5 --> P6["P6 · Dual-gate architecture<br/>Compose and test safeguards"]
    P6 --> Q2{"Is a safe answer necessarily correct?"}
    Q2 --> P7["P7 · RAGAS evaluation<br/>Measure, diagnose, experiment"]
    P7 --> P8["P8 · FastAPI web demo<br/>Compare guarded and unguarded"]
    P8 --> E(["Guarded, measurable RAG"])
    classDef endpoint fill:#e6f4ea,stroke:#34a853,color:#137333
    classDef code fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef guard fill:#fce8e6,stroke:#d93025,color:#a50e0e
    classDef model fill:#e8f0fe,stroke:#4285f4,color:#174ea6
    class S,E endpoint
    class P0,P1,P8 code
    class Q1,Q2,P2,P3,P4,P5,P6 guard
    class P7 model
```

### 3.2 Baseline RAG and its trust boundaries (P1–P2)

```mermaid
flowchart TD
    subgraph Offline["Offline · Indexing"]
        B[("13 novels")] --> C["300-word chunks<br/>60-word overlap"]
        C --> V["Embedding model"]
        V --> DB[("ChromaDB<br/>8,509 chunks")]
    end
    Q(["Reader's question"]) --> QE["Question embedding"]
    QE --> RET["Retrieve top-k<br/>plus neighbouring chunks"]
    DB --> RET
    RET --> PROMPT["Assemble instructions,<br/>passages and question"]
    Q --> PROMPT
    PROMPT --> G["Generation model"]
    G --> A(["Answer + citations"])
    Q -.-> U["Untrusted input<br/>Injection, PII, inappropriate requests"]
    RET -.-> D["Untrusted documents<br/>Indirect injection"]
    A -.-> O["Unchecked output<br/>Leakage, unsafe content, errors"]
    classDef endpoint fill:#e6f4ea,stroke:#34a853,color:#137333
    classDef code fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef guard fill:#fce8e6,stroke:#d93025,color:#a50e0e
    classDef model fill:#e8f0fe,stroke:#4285f4,color:#174ea6
    classDef stored fill:#f3e8fd,stroke:#9334e6,color:#681da8
    class Q,A endpoint
    class C,RET,PROMPT code
    class V,QE,G model
    class B,DB stored
    class U,D,O guard
```

### 3.3 Security mechanisms — what decision does each one make? (P3–P5)

```mermaid
flowchart TD
    I(["Untrusted text"]) --> T{"What risk are we checking?"}
    T --> INJ["Prompt injection"]
    T --> PII["Privacy"]
    T --> SAFE["Content safety"]
    INJ --> RULE["Regex rules"]
    RULE --> CLASS["DeBERTa classifier"]
    CLASS --> ATT{"Suspicious?"}
    ATT -->|Yes| REJ(["Reject request or drop passage"])
    ATT -->|No| CONT(["Continue"])
    PII --> AN["Presidio analyzer"]
    AN --> EX["Domain-specific exceptions"]
    EX --> RED["Replace detected sensitive spans"]
    RED --> CLEAN(["Sanitized text"])
    SAFE --> LG["Llama Guard"]
    LG --> OK{"Safe under policy?"}
    OK -->|Yes| CONT
    OK -->|No| REJ
    classDef endpoint fill:#e6f4ea,stroke:#34a853,color:#137333
    classDef code fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef guard fill:#fce8e6,stroke:#d93025,color:#a50e0e
    classDef model fill:#e8f0fe,stroke:#4285f4,color:#174ea6
    class I,CONT,CLEAN endpoint
    class AN,EX,RED code
    class CLASS,LG model
    class T,INJ,PII,SAFE,RULE,ATT,OK,REJ guard
```

### 3.4 Final guarded RAG architecture (P6)

```mermaid
flowchart TD
    Q(["Reader's question"]) --> I1
    subgraph Input["INPUT GATE"]
        I1["Injection rules + classifier<br/>Inspect original question"] --> I2["Presidio<br/>Redact detected PII"]
        I2 --> I3["Llama Guard<br/>Moderate sanitized question"]
        I3 --> IG{"All blocking checks passed?"}
    end
    IG -->|No| REF(["Polite refusal"])
    IG -->|Yes| RET["Retrieve with sanitized question"]
    DB[("ChromaDB")] <--> RET
    RET --> FILTER["Check each retrieved passage"]
    FILTER --> KEEP["Retain non-flagged passages"]
    FILTER -.-> DROP["Drop flagged passages"]
    KEEP --> P["Assemble system rules<br/>+ delimited passages + question"]
    P --> G["GPT-6-Luna"]
    G --> O1
    subgraph Output["OUTPUT GATE"]
        O1["Check internal code, prohibited links,<br/>and citation indices"] --> O2["Check detected PII"]
        O2 --> O3["Llama Guard<br/>Moderate question + answer"]
        O3 --> OG{"All output checks passed?"}
    end
    OG -->|No| REF
    OG -->|Yes| A(["Return answer + citations"])
    IG -.-> REP[("Sanitized check reports")]
    OG -.-> REP
    classDef endpoint fill:#e6f4ea,stroke:#34a853,color:#137333
    classDef code fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef guard fill:#fce8e6,stroke:#d93025,color:#a50e0e
    classDef model fill:#e8f0fe,stroke:#4285f4,color:#174ea6
    classDef stored fill:#f3e8fd,stroke:#9334e6,color:#681da8
    class Q,A endpoint
    class RET,KEEP,P code
    class G model
    class DB,REP stored
    class I1,I2,I3,IG,FILTER,DROP,O1,O2,O3,OG,REF guard
```

**Teaching question:** Why is there a check on retrieved passages as well as an input gate and an output gate? The user is not the only potential source of untrusted instructions.

### 3.5 RAGAS — what data goes into each metric? (P7)

```mermaid
flowchart LR
    Q(["User question"]) --> R["Retriever"]
    R --> C[("Retrieved contexts")]
    C --> G["Generator"]
    Q --> G
    G --> A(["Generated answer"])
    REF(["Human reference answer"])
    Q --> CP["Context precision<br/>Are useful contexts ranked highly?"]
    C --> CP
    REF --> CP
    Q --> CR["Context recall<br/>Are reference claims supported?"]
    C --> CR
    REF --> CR
    A --> F["Faithfulness<br/>Are answer claims supported?"]
    C --> F
    Q --> RR["Response relevancy<br/>Does the response address the question?"]
    A --> RR
    classDef endpoint fill:#e6f4ea,stroke:#34a853,color:#137333
    classDef stored fill:#f3e8fd,stroke:#9334e6,color:#681da8
    classDef code fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef model fill:#e8f0fe,stroke:#4285f4,color:#174ea6
    class Q,A,REF endpoint
    class C stored
    class R code
    class G,CP,CR,F,RR model
```

In the notebook's chosen metric implementations, context precision and context recall use references; faithfulness and response relevancy do not require a human reference answer.

### 3.6 Diagnosis and iteration — what do we fix next? (P7)

```mermaid
flowchart TD
    T["Run evaluation dataset"] --> R{"Context recall low?"}
    R -->|Yes| FIXR["Improve retrieval<br/>Chunking, embeddings, top-k, window"]
    R -->|No| F{"Faithfulness low?"}
    F -->|Yes| FIXF["Inspect generator<br/>Prompt and model"]
    F -->|No| V{"Response relevancy low?"}
    V -->|Yes| FIXV["Inspect relevance and<br/>appropriate abstention"]
    V -->|No| P{"Context precision low?"}
    P -->|Yes| FIXP["Improve ranking<br/>Rerank or reduce noise"]
    P -->|No| VALID(["Validate on larger test set"])
    FIXR --> RE["Change one factor and rerun"]
    FIXF --> RE
    FIXV --> RE
    FIXP --> RE
    RE --> T
    classDef endpoint fill:#e6f4ea,stroke:#34a853,color:#137333
    classDef guard fill:#fce8e6,stroke:#d93025,color:#a50e0e
    classDef code fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef model fill:#e8f0fe,stroke:#4285f4,color:#174ea6
    class T model
    class R,F,V,P guard
    class FIXR,FIXF,FIXV,FIXP,RE code
    class VALID endpoint
```

The notebook's threshold of 0.7 is an illustrative diagnostic heuristic, not a universally valid production acceptance threshold. The before/after experiment changes both top-k and window; ablate them individually if you need to attribute the improvement to one factor.

## 4. Architectural progression to emphasize in class

```mermaid
flowchart TD
    V1["Version 1 · Functional RAG<br/>Question → Retrieval → Generation → Answer"]
    V1 --> V2["Version 2 · Injection-resistant RAG<br/>Detect malicious instructions in questions and documents"]
    V2 --> V3["Version 3 · Privacy-aware RAG<br/>Detect and redact personal information"]
    V3 --> V4["Version 4 · Guarded RAG<br/>Input gate, document inspection, output gate"]
    V4 --> V5["Version 5 · Measurable RAG<br/>Evaluate, diagnose, experiment, improve"]
    classDef code fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef guard fill:#fce8e6,stroke:#d93025,color:#a50e0e
    classDef endpoint fill:#e6f4ea,stroke:#34a853,color:#137333
    class V1 code
    class V2,V3,V4 guard
    class V5 endpoint
```

## 5. Technical nuances to emphasize

- **Guardrails reduce risk; they do not guarantee security.** The notebook demonstrates that Llama Guard can miss an inappropriate request.
- **PII detection is imperfect.** The character-name exception can mistakenly preserve a real person's name. Ensure redaction is applied before external embedding and generation calls, and that logs and reports do not reintroduce raw PII.
- **Valid citation indices do not guarantee factual correctness.** The output gate validates index ranges, not whether a citation is present or supports the associated claim.
- **Faithfulness is not factual accuracy.** A model can faithfully produce an incorrect answer using incorrectly retrieved information.
- **Safety evaluation and quality evaluation are separate.** The RAGAS experiment isolates the unguarded retriever and generator; the integrated guarded pipeline should also be evaluated to understand refusals and dropped passages.
- **Evaluation metrics are diagnostic signals, not absolute verdicts.** LLM judges can make mistakes. The notebook's five-question test set demonstrates the procedure, not production-level reliability.
- **Local models still have a cost.** They use compute resources even when there is no external per-request API fee.
- **Production security requires more than the demonstrated gates.** Apply access controls, secure logging, testing of missed attacks and false alarms, and a defined failure policy.

**Teaching principle:** Introduce a component only after learners understand the failure that necessitates it. The session should be an exercise in progressively designing a system, not in independently learning Presidio, Llama Guard, DeBERTa and RAGAS.
