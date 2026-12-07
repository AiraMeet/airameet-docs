# AiraMeet — Chapter 3 Documentation Package

Textual specifications for AiraMeet Chapter 3 (System Requirements, Analysis, Workflow, Data, and Architecture Models). All specifications are structured in tables to make manual diagramming (e.g., Draw.io) and academic report writing clear and traceable.

> [!NOTE]
> This package contains **textual diagram specifications only** (no rendered diagram images or `.drawio` source files). Original `.docx` deliverables are preserved under [`Deliverables/`](Deliverables/). Reconcile all specifications with the final graduation proposal before submission.

---

## Chapter Structure & Contents

| # | Folder | Document(s) | Scope / Focus | Status |
|---|---|---|---|---|
| 01 | `01_Introduction` | [`3.1_Introduction.md`](01_Introduction/3.1_Introduction.md) | Source basis, status legend, scope summary, notation rules | Reference |
| 02 | `02_System_Requirements` | [`3.2.1_Functional_Requirements.md`](02_System_Requirements/3.2.1_Functional_Requirements.md)<br>[`3.2.2_Non_Functional_Requirements.md`](02_System_Requirements/3.2.2_Non_Functional_Requirements.md) | 22 Functional Requirements (User, Host, System) & 14 Non-Functional Requirements | MVP + Planned |
| 03 | `03_Use_Case_Documentation` | [`Use_Case_Diagram_Specification.md`](03_Use_Case_Documentation/Use_Case_Diagram_Specification.md)<br>[`Use_Case_Descriptions.md`](03_Use_Case_Documentation/Use_Case_Descriptions.md) | System boundary, actors, relationships, and UC-01 to UC-13 specs | MVP + Planned |
| 04 | `04_Activity_Diagrams` | [`Activity_01_Authentication.md`](04_Activity_Diagrams/Activity_01_Authentication.md) … [`Activity_06_AI_Copilot.md`](04_Activity_Diagrams/Activity_06_AI_Copilot.md) | 6 swimlane activity workflow specifications | 01–04 MVP / 05–06 Planned |
| 05 | `05_Sequence_Diagrams` | [`Sequence_01_Authentication.md`](05_Sequence_Diagrams/Sequence_01_Authentication.md) … [`Sequence_08_AI_Copilot.md`](05_Sequence_Diagrams/Sequence_08_AI_Copilot.md) | 8 UML sequence interaction specifications | 01–06 MVP / 07–08 Planned |
| 06 | `06_Data_Flow_Diagrams` | [`DFD_Level_0.md`](06_Data_Flow_Diagrams/DFD_Level_0.md)<br>[`DFD_Level_1.md`](06_Data_Flow_Diagrams/DFD_Level_1.md) | Context diagram (Level 0) & decomposed data flows/stores (Level 1) | MVP + Planned |
| 07 | `07_State_Machine` | [`Meeting_Lifecycle_State_Machine.md`](07_State_Machine/Meeting_Lifecycle_State_Machine.md) | Meeting-level states, events, guards, and vocabulary conflict notes | MVP |
| 08 | `08_User_Journey` | [`AiraMeet_User_Journey.md`](08_User_Journey/AiraMeet_User_Journey.md) | End-to-end 13-stage user journey across MVP and planned AI features | MVP + Planned |
| 09 | `09_Additional_Architecture_Diagrams` | [`System_Architecture.md`](09_Additional_Architecture_Diagrams/System_Architecture.md), [`Component_Diagram.md`](09_Additional_Architecture_Diagrams/Component_Diagram.md), [`Deployment_Diagram.md`](09_Additional_Architecture_Diagrams/Deployment_Diagram.md), [`ERD_Specification.md`](09_Additional_Architecture_Diagrams/ERD_Specification.md), [`Knowledge_Graph.md`](09_Additional_Architecture_Diagrams/Knowledge_Graph.md), [`AI_Processing_Pipeline.md`](09_Additional_Architecture_Diagrams/AI_Processing_Pipeline.md) | Architecture, component, deployment, ERD, knowledge graph, and AI pipeline models | MVP + Planned |
| 10 | `10_Final_Review` | [`Chapter_3_Index.md`](10_Final_Review/Chapter_3_Index.md)<br>[`Diagram_Consistency_Checklist.md`](10_Final_Review/Diagram_Consistency_Checklist.md) | Drawing sequence, report placement, and cross-diagram consistency checks | Quality Gate |

---

## Status Legend

| Label | Meaning |
|---|---|
| **MVP** | Confirmed in repository as Phase 1 scope |
| **Planned post-MVP** | Phase 2 or documented as future extension (draw with dashed/annotated outline) |
| **Proposed** | Documented in repository API or design notes, but persistence/scope needs confirmation |
| **TBD** | Source repository does not settle the exact implementation or UI detail |
