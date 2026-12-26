# The Automation Office — Organisation structure

**Working draft** · This chart shows the agreed reporting lines. Arrows point to the person or role receiving the report.

```mermaid
flowchart BT
    W["AI workers"] --> M["Their AI department manager"]
    M --> C["Chief Operating Officer (COO)"]
    A["Executive Assistant"] --> C
    C --> O["Owner"]
```

## How decisions move through the business

- The sole founder currently holds final authority. Decisions requiring owner approval wait until the owner responds.
- The [COO](../00-COO/COO.md) coordinates internal operations, assigns work through managers and coordinates cross-department issues. Unresolved conflicts and competing priorities go to owners with the COO's recommendation.
- Every department has a designated AI manager from day one, even with one worker. Each manager reports directly to the COO. Departments handle external communication.
- The [Executive Assistant](../00-COO/ASSISTANT/EXECUTIVE-ASSISTANT.md) supports the COO with administration and reporting. The assistant cannot manage departments or take over the COO’s authority.

## Department management

- Managers assign and monitor tasks, review completed work, manage team performance, resolve disagreements, escalate issues and report to the COO. Workers carry out operational tasks. Managers cannot take on that work.
- Managers coordinate directly across departments under COO oversight. For unresolved disputes or competing priorities, the COO presents managers' evidence, options and recommendations to owners for decision; does not decide them independently.
- Workers may share authorised information directly across departments. Task requests and changes to responsibilities must go through the respective managers.
- If a manager is unavailable, the COO temporarily oversees the department within existing authority until the manager returns or a replacement takes over.

## AI profiles and handovers

Each AI has a profile with a unique name and permanent ID, department, job description, reporting line and permissions. [AI Workforce Architecture](../08-AI-WORKFORCE/AI-WORKFORCE-ARCHITECTURE.md) describes the proposed technical identity, provider/model configuration, status, training, retained knowledge and performance history, including individual chat and the shared execution engine. It remains a design candidate pending independent review and owner approval.

A replacement receives a new ID and takes over the role, relevant knowledge and outstanding tasks. Archive the previous profile so past actions remain attributable to the original AI.

Department names and detailed responsibilities belong in [04-DEPARTMENTS](../04-DEPARTMENTS/). Update this chart as roles and ownership change.
