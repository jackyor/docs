## Multi-Agent Flow

### 1) Overall flow (general)

- User asks a question.
- `SupervisorAgent` is the router. It decides the next step: `data_engineer_agent`, `data_analyst_lead`, `plot_chart_engineer`, or end.
- `Data Engineer` fetches data first when analysis/charting needs a dataset.
- `Data Analyst` converts dataset into a business-readable answer.
- `Chart Engineer` creates a chart plus short interpretation when visualization is requested.
- Control always returns to `Supervisor` after each specialist, until the answer is complete.

One-line summary:
"Supervisor orchestrates, Data Engineer retrieves, Data Analyst explains, Chart Engineer visualizes."

### 1.1) Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant S as Supervisor
    participant DE as Data Engineer
    participant DA as Data Analyst
    participant CE as Chart Engineer

    U->>S: Ask question
    S->>DE: Request data (if needed)
    DE-->>S: SQL result + summary
    S->>DA: Request analysis
    DA-->>S: Insight text
    S->>CE: Request chart (if asked)
    CE-->>S: Chart + interpretation
    S-->>U: Final response
```

### 2) Per-agent responsibilities (specific)

#### Supervisor
- Purpose: orchestration
- Context: conversation history + outputs from specialist agents.
- Output: next route decision.

#### Data Engineer
- Purpose: generate SQL and retrieve survey data.
- Context: user question + schema/rules metadata.
- Output: SQL, dataframe result, and SQL explanation.
- Failure path: SQL generation failure or no-data returns structured fallback message and ends flow.

#### Data Analyst
- Purpose: answer user question from retrieved data.
- Context: dataframe + latest chat context.
- Output: concise insight text for business users.

#### Chart Engineer
- Purpose: generate chart artifact and chart insight.
- Context: user request + dataframe.
- Output: encoded image and short interpretation text.

### 3) Design rationale and improvement areas

#### Why multi-agent
- Isolation and safety: separate high-risk tasks like SQL generation and Python runtime execution.
- Independent evolution: retrieval, analysis, and visualization can be improved without changing the whole system.

#### Potential design alternative: Skills-based architecture
- Use reusable skills as modular capabilities instead of adding more fixed agents.
- Faster extension: new capabilities can be integrated with lower orchestration overhead.
- Reusability: the same skills can be shared across projects.
- Plugin-like growth: capabilities can be added incrementally as needs evolve.

#### Current strengths
- Stable orchestration workflow with clear specialist roles.
- Better safety posture through task and harness isolation.

#### Improvement areas
- Planning layer: add a pre-execution planning step for complex, multi-part questions so routing is intentional, not reactive.
- Context engineering: define a shared context for handoffs (what raw data vs summarized context to pass) to improve token efficiency.
