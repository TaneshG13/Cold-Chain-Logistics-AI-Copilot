# 🧊 Cold-Chain Logistics AI Copilot
 
**Ask a question in plain English. Get an answer built from fleet telemetry, live weather and company SOPs.**
 
`Python 3.12` · `LangGraph` · `SQL Server 2022` · `Pinecone` · `Streamlit` · `AWS EC2`
 
---
 
## 1. Problem
 
Refrigerated cargo can spoil while a dispatcher is still collecting facts. The data exists, but it is spread across places that do not talk to each other:
 
- **Telemetry** sits in a legacy MS SQL Server with cryptic columns (`IOT_TEMP_VAL_C`, `PRT_CNG_LVL`) and no API.
- **Rules** sit in SOP documents.
- **Weather** sits in external services.
 
One question, such as *"Is any shipment near Los Angeles breaching the fresh-perishables limit?"*, needs all three.
 
**Goal:** answer it in one conversation, without giving the AI any way to change operational data and without migrating the legacy database.
 
## Screenshots
 
### Dispatch console
![Dispatch console](docs/screenshots/dispatch-console.png)
 
### Agent tool trace
![Agent tool calls and outputs](docs/screenshots/tool-trace.png)
 
### Security and audit logs
![Audit log viewer](docs/screenshots/audit-logs.png)
 
## 2. Legacy vs. AI-Powered Architecture
 
### Legacy workflow
 
```mermaid
flowchart LR
    D([Dispatcher]) --> Q[Write SQL] --> DB[(Legacy MSSQL)]
    D --> S[Search SOP documents]
    D --> W[Check weather site]
    DB --> M{{Correlate by hand}}
    S --> M
    W --> M
    M --> A([Decision])
```
 
### AI-powered workflow
 
```mermaid
flowchart LR
    U([Dispatcher]) --> UI[Streamlit UI]
    UI --> R[LangGraph reasoner]
    R -->|tool call| T[Tool node]
    T -->|result| R
    T --> V[Read-only SQL view] --> DB[(Legacy MSSQL)]
    T --> P[(Pinecone: SOP index)]
    T --> W[Open-Meteo API]
    R --> UI
    UI -->|INSERT only| L[(Audit log)]
```
 
### Comparison
 
| Dimension | Legacy | AI copilot |
|---|---|---|
| Interface | SQL client, documents, websites | One chat window |
| Skills needed | SQL, schema and SOP knowledge | Plain English |
| Correlating sources | Manual | Agent chains tool calls |
| Schema | Raw legacy names | Readable semantic view |
| SOP lookup | Keyword search or memory | Semantic retrieval |
| Traceability | Depends on the operator | Tool inputs, outputs and answers are logged |
| Predictability | High: same query, same result | Lower: the LLM can pick a wrong query or misread a rule |
| Running cost | Staff time | Staff time plus LLM and vector DB usage |
| Best for | Fixed reports, exact figures | Ad-hoc, multi-source triage |
 
**Takeaway:** the copilot does not replace the database or the dispatcher. It shortens the path from question to evidence. A person still makes the decision.
 
## 3. How It Works
 
```mermaid
sequenceDiagram
    participant U as Dispatcher
    participant A as Agent
    participant DB as SQL view
    participant W as Weather API
    participant S as SOP index
    U->>A: Any breach near Los Angeles?
    A->>DB: SELECT by latitude and longitude
    DB-->>A: Temperature, risk, delay
    A->>W: Conditions at those coordinates
    W-->>A: Air temperature, wind
    A->>S: Fresh perishables temperature rule
    S-->>A: 0 to 4 °C
    A-->>U: Assessment and action plan
```
 
The diagram shows a typical path. The LLM decides which tools to call and in what order.
 
| Tool | Source | Purpose |
|---|---|---|
| `query_telemetry_db` | `FDE_VIEWS.VW_ACTIVE_FLEET` | Run a `SELECT` (returns up to 10 rows) |
| `fetch_corridor_conditions` | Open-Meteo | Weather and a wind-based corridor risk score |
| `search_compliance_sop` | Pinecone | Retrieve the 2 most relevant SOP chunks |
 
### SOP ingestion
 
```mermaid
flowchart LR
    F[md, txt, pdf, csv, xlsx] --> H{Hash changed?}
    H -->|no| K[Skip]
    H -->|yes| C[Chunk by file type] --> E[Embed] --> P[(Pinecone)]
```
 
Changed files are re-indexed and deleted files are purged, so unchanged documents are not embedded again.
 
## 4. Design Decisions and Trade-offs
 
| Decision | Why | Trade-off |
|---|---|---|
| Semantic view over the raw table | Gives the LLM clear names and leaves the legacy schema untouched | The view must be maintained |
| Permissions enforced in the database | Holds even if the prompt is injected | More setup than a prompt rule |
| Text-to-SQL, not fixed APIs | Handles questions nobody planned for | Queries can be wrong or slow |
| LangGraph reason-act loop | Explicit state, multi-step tool use | Extra latency per step |
| RAG for SOPs, SQL for telemetry | Each data shape gets a suitable retrieval method | Two systems to operate |
| Swappable models (OpenAI, DeepSeek, Ollama) | Choose between quality, cost and data locality | Behaviour differs between models |
 
## 5. Security Model
 
| Layer | Control |
|---|---|
| Database (primary) | `USR_FDE_RO` can `SELECT` from the view and `INSERT` into the audit log |
| Database (explicit deny) | No read of the raw table; no insert, update, delete or alter on `dbo` |
| Application | Rejects SQL that does not start with `SELECT` (a convenience check, not a boundary) |
| Audit | The agent account cannot read, edit or delete log rows |
| Secrets | Loaded from `.env`, which is git-ignored |
 
## 6. Project Structure
 
```
├── data/
│   ├── raw/        # Telemetry dataset (32,065 rows, 2021-01 to 2024-08)
│   ├── policy/     # SOP documents
│   └── cache/      # Ingestion hash cache
├── scripts/
│   ├── ingest_legacy_data.py
│   ├── ingest_sop_pinecone.PY
│   └── setup_security_and_view.sql
├── src/
│   ├── agent_tools.py
│   ├── orchestrator.py
│   ├── ui.py
│   └── prompts/system_prompt.txt
└── docs/instructions.md
```
 
## 7. Quick Start
 
**Prerequisites:** Python 3.12, Docker, [ODBC Driver 18 for SQL Server](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server), a Pinecone API key.
 
**1. Install**
 
```bash
git clone https://github.com/TaneshG13/Cold-Chain-Logistics-AI-Copilot.git
cd Cold-Chain-Logistics-AI-Copilot
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```
 
**2. Start SQL Server**
 
```bash
docker run -d --name legacy-mssql -p 127.0.0.1:1433:1433 \
  -v mssql_data:/var/opt/mssql \
  -e "ACCEPT_EULA=Y" \
  -e "MSSQL_SA_PASSWORD=<strong-admin-password>" \
  mcr.microsoft.com/mssql/server:2022-latest
```
 
**3. Create `.env` in the project root**
 
```ini
SQL_SERVER_HOST=localhost
SQL_SERVER_PORT=1433
SQL_ADMIN_USER=sa
SQL_ADMIN_PASSWORD=<strong-admin-password>
SQL_AGENT_USER=USR_FDE_RO
SQL_AGENT_PASSWORD=<strong-agent-password>
 
PINECONE_API_KEY=<key>
Embeddings_model=LOCAL            # LOCAL or OPENAI
Local_Embedding_Model=BAAI/bge-m3
Agent_llm=OLLAMA                  # OLLAMA, OPENAI or DEEPSEEK
OPENAI_API_KEY=                   # if using OpenAI
DEEPSEEK_API_KEY=                 # if using DeepSeek
```
 
For `OLLAMA`, first run `ollama pull qwen2.5:7b`.
 
**4. Load data and lock down access**
 
```bash
python scripts/ingest_legacy_data.py
```
 
As `sa`, run `scripts/setup_security_and_view.sql` (replace the sample password with your `SQL_AGENT_PASSWORD`), then:
 
```sql
CREATE TABLE FDE_VIEWS.AgentAuditLog (
    LogID INT IDENTITY(1,1) PRIMARY KEY,
    Timestamp DATETIME DEFAULT GETDATE(),
    SessionID VARCHAR(50),
    NodeExecuted VARCHAR(50),
    ToolName VARCHAR(100),
    Content NVARCHAR(MAX)
);
GRANT INSERT ON FDE_VIEWS.AgentAuditLog TO USR_FDE_RO;
```
 
**5. Index the SOPs and run**
 
```bash
rm -f data/cache/ingestion_hash_cache.json   # first run only
python scripts/ingest_sop_pinecone.PY
streamlit run src/ui.py                      # or: python src/orchestrator.py
```
 
## 8. Deployment
 
Target topology on AWS:
 
```mermaid
flowchart LR
    I([Internet]) -->|8501| APP
    subgraph VPC
      subgraph Public subnet
        APP[App EC2: Streamlit and LangGraph]
      end
      subgraph Private subnet
        DB[(DB EC2: SQL Server in Docker)]
      end
      APP -->|1433, private IP| DB
    end
```
 
Run Streamlit as a `systemd` service (steps in [`docs/instructions.md`](docs/instructions.md)). Never open port 1433 to the internet. Before real use, add authentication and HTTPS in front of port 8501.
 
## 9. Known Limitations
 
This is a prototype. These gaps are known:
 
| Limitation | Impact | Planned fix |
|---|---|---|
| The Streamlit UI does not send the system prompt (only the CLI does) | UI answers may skip the required format and tool flow | Inject the prompt inside the reasoning node |
| Wind above 10 km/h yields a congestion score of 8.5, above the SOP diversion limit of 7.0 | The agent could recommend a false diversion | Rename the score and use `Port_Congestion_Level` for the SOP rule |
| The view has no shipment ID or cargo type | Cannot identify a shipment or confirm it is perishable | Extend the source data and view |
| The data is historical, with no "active" filter | Results are not live fleet status | Add streaming ingestion and a freshness filter |
| User prompts are not logged, and log failures are silent | Audit trail is incomplete | Log prompts and fail loudly |
| Chat memory is in-process (`MemorySaver`) | Lost on restart; single instance only | Persistent checkpointer |
| No automated evaluation | Answer quality is unmeasured | Build a labelled test set |
 
## 10. Roadmap
 
- **Correctness:** fix the first two limitations above.
- **Evaluation:** track tool-selection accuracy, SQL success rate, SOP retrieval hit rate, breach-detection precision and recall, p95 latency and cost per query.
- **Safety:** compute SOP threshold checks in code and let the LLM explain the result; add query timeouts.
- **Scale:** pool database connections, cache weather calls, run stateless app replicas behind a load balancer.
