## Interview Speech Notes: Multi-Agent Flow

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
- Purpose: central orchestration and routing.
- Context used: conversation history + outputs from specialist agents.
- Output: next route decision.
- Extra behavior: logs and persists final state when conversation ends.

#### Data Engineer
- Purpose: generate SQL and retrieve survey data.
- Context used: user question + schema/rules metadata.
- Output: SQL, dataframe result, and SQL explanation.
- Failure path: SQL generation failure or no-data returns structured fallback message and ends flow.

#### Data Analyst
- Purpose: answer user question from retrieved data.
- Context used: dataframe + latest chat context.
- Output: concise insight text for business users.
- Dependency: if dataset is missing, routes back to Data Engineer.

#### Chart Engineer
- Purpose: generate chart artifact and chart insight.
- Context used: user request + dataframe.
- Output: encoded image, csv, and short interpretation text.
- Dependency: if dataset is missing, routes back to Data Engineer.

### 3) Areas to improve

why multi agent
- isolation, safety for prompt injesion (sql, python runtime)
- independent development
why skills
- easier
- skill are reusable in other project
- easy to expand, like plugin

pros:
- stable workflow
- isolated agents and environment (safety)

to improve:
- Planning layer: add a planning step for complex, multi-part questions 
  - so the agent sequence is intentional, not reactive.
- context engineering
  - Shared context strategy: define what memory is passed at each handoff (raw data vs summarized context) to improve consistency and token efficiency.