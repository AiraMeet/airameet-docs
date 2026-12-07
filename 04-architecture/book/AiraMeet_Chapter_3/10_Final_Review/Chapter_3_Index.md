# Chapter 3 Index & Drawing Order

This package contains structured Markdown specifications corresponding to independently editable Microsoft Word deliverables. Recommended drawing sequence is shown below; assign final `Figure 3.x` numbers in report order after diagrams are inserted. Additional architecture models are recommended for the architecture chapter, except the requirements-facing ERD/DFD if departmental format places them in Chapter 3.

---

## Package Contents

| Order | Folder | Markdown Specification | Word Deliverable | Section / Title | Category / Placement |
|---|---|---|---|---|---|
| 01 | `01_Introduction` | [`3.1_Introduction.md`](../01_Introduction/3.1_Introduction.md) | `3.1_Introduction.docx` | 3.1 Introduction | Quality / index support |
| 02 | `02_System_Requirements` | [`3.2.1_Functional_Requirements.md`](../02_System_Requirements/3.2.1_Functional_Requirements.md) | `3.2.1_Functional_Requirements.docx` | 3.2.1 Functional Requirements | Requirements section |
| 03 | `02_System_Requirements` | [`3.2.2_Non_Functional_Requirements.md`](../02_System_Requirements/3.2.2_Non_Functional_Requirements.md) | `3.2.2_Non_Functional_Requirements.docx` | 3.2.2 Non-Functional Requirements | Requirements section |
| 04 | `03_Use_Case_Documentation` | [`Use_Case_Diagram_Specification.md`](../03_Use_Case_Documentation/Use_Case_Diagram_Specification.md) | `Use_Case_Diagram_Specification.docx` | Use Case Diagram Specification | Use case models |
| 05 | `03_Use_Case_Documentation` | [`Use_Case_Descriptions.md`](../03_Use_Case_Documentation/Use_Case_Descriptions.md) | `Use_Case_Descriptions.docx` | Use Case Descriptions | Use case models |
| 06 | `04_Activity_Diagrams` | [`Activity_01_Authentication.md`](../04_Activity_Diagrams/Activity_01_Authentication.md) | `Activity_01_Authentication.docx` | Activity 01 — User Registration and Authentication | Activity workflow |
| 07 | `04_Activity_Diagrams` | [`Activity_02_Meeting_Management.md`](../04_Activity_Diagrams/Activity_02_Meeting_Management.md) | `Activity_02_Meeting_Management.docx` | Activity 02 — Meeting Creation and Joining | Activity workflow |
| 08 | `04_Activity_Diagrams` | [`Activity_03_Live_Meeting.md`](../04_Activity_Diagrams/Activity_03_Live_Meeting.md) | `Activity_03_Live_Meeting.docx` | Activity 03 — Live Meeting Workflow | Activity workflow |
| 09 | `04_Activity_Diagrams` | [`Activity_04_AI_Processing.md`](../04_Activity_Diagrams/Activity_04_AI_Processing.md) | `Activity_04_AI_Processing.docx` | Activity 04 — AI Meeting Processing Workflow | Activity workflow |
| 10 | `04_Activity_Diagrams` | [`Activity_05_Task_Management.md`](../04_Activity_Diagrams/Activity_05_Task_Management.md) | `Activity_05_Task_Management.docx` | Activity 05 — Task Extraction and Management | Activity workflow (Planned) |
| 11 | `04_Activity_Diagrams` | [`Activity_06_AI_Copilot.md`](../04_Activity_Diagrams/Activity_06_AI_Copilot.md) | `Activity_06_AI_Copilot.docx` | Activity 06 — AI Meeting Copilot and Semantic Search | Activity workflow (Planned) |
| 12 | `05_Sequence_Diagrams` | [`Sequence_01_Authentication.md`](../05_Sequence_Diagrams/Sequence_01_Authentication.md) | `Sequence_01_Authentication.docx` | Sequence 01 — User Registration and Login | Sequence interaction |
| 13 | `05_Sequence_Diagrams` | [`Sequence_02_Meeting_Creation.md`](../05_Sequence_Diagrams/Sequence_02_Meeting_Creation.md) | `Sequence_02_Meeting_Creation.docx` | Sequence 02 — Create Meeting | Sequence interaction |
| 14 | `05_Sequence_Diagrams` | [`Sequence_03_Join_Meeting.md`](../05_Sequence_Diagrams/Sequence_03_Join_Meeting.md) | `Sequence_03_Join_Meeting.docx` | Sequence 03 — Join Meeting and Establish WebRTC Connection | Sequence interaction |
| 15 | `05_Sequence_Diagrams` | [`Sequence_04_Live_Communication.md`](../05_Sequence_Diagrams/Sequence_04_Live_Communication.md) | `Sequence_04_Live_Communication.docx` | Sequence 04 — Live Meeting Communication | Sequence interaction |
| 16 | `05_Sequence_Diagrams` | [`Sequence_05_Speech_To_Text.md`](../05_Sequence_Diagrams/Sequence_05_Speech_To_Text.md) | `Sequence_05_Speech_To_Text.docx` | Sequence 05 — Audio Capture and Speech-to-Text Processing | Sequence interaction |
| 17 | `05_Sequence_Diagrams` | [`Sequence_06_Speaker_Identification.md`](../05_Sequence_Diagrams/Sequence_06_Speaker_Identification.md) | `Sequence_06_Speaker_Identification.docx` | Sequence 06 — Speaker Identification | Sequence interaction |
| 18 | `05_Sequence_Diagrams` | [`Sequence_07_Decision_Task_Extraction.md`](../05_Sequence_Diagrams/Sequence_07_Decision_Task_Extraction.md) | `Sequence_07_Decision_Task_Extraction.docx` | Sequence 07 — AI Decision and Task Extraction | Sequence interaction (Planned) |
| 19 | `05_Sequence_Diagrams` | [`Sequence_08_AI_Copilot.md`](../05_Sequence_Diagrams/Sequence_08_AI_Copilot.md) | `Sequence_08_AI_Copilot.docx` | Sequence 08 — AI Meeting Copilot and Evidence-Based Answers | Sequence interaction (Planned) |
| 20 | `06_Data_Flow_Diagrams` | [`DFD_Level_0.md`](../06_Data_Flow_Diagrams/DFD_Level_0.md) | `DFD_Level_0.docx` | DFD Level 0 — Context Diagram | Data flow model |
| 21 | `06_Data_Flow_Diagrams` | [`DFD_Level_1.md`](../06_Data_Flow_Diagrams/DFD_Level_1.md) | `DFD_Level_1.docx` | DFD Level 1 — Detailed Data Flow Diagram | Data flow model |
| 22 | `07_State_Machine` | [`Meeting_Lifecycle_State_Machine.md`](../07_State_Machine/Meeting_Lifecycle_State_Machine.md) | `Meeting_Lifecycle_State_Machine.docx` | Meeting Lifecycle State Machine | Meeting lifecycle model |
| 23 | `08_User_Journey` | [`AiraMeet_User_Journey.md`](../08_User_Journey/AiraMeet_User_Journey.md) | `AiraMeet_User_Journey.docx` | AiraMeet User Journey | User journey |
| 24 | `09_Additional_Architecture_Diagrams` | [`System_Architecture.md`](../09_Additional_Architecture_Diagrams/System_Architecture.md) | `System_Architecture.docx` | System Architecture Diagram | Architecture / data chapter |
| 25 | `09_Additional_Architecture_Diagrams` | [`Component_Diagram.md`](../09_Additional_Architecture_Diagrams/Component_Diagram.md) | `Component_Diagram.docx` | Component Diagram | Architecture / data chapter |
| 26 | `09_Additional_Architecture_Diagrams` | [`Deployment_Diagram.md`](../09_Additional_Architecture_Diagrams/Deployment_Diagram.md) | `Deployment_Diagram.docx` | Deployment Diagram | Architecture / data chapter |
| 27 | `09_Additional_Architecture_Diagrams` | [`ERD_Specification.md`](../09_Additional_Architecture_Diagrams/ERD_Specification.md) | `ERD_Specification.docx` | Entity Relationship Diagram (ERD) Specification | Architecture / data chapter |
| 28 | `09_Additional_Architecture_Diagrams` | [`Knowledge_Graph.md`](../09_Additional_Architecture_Diagrams/Knowledge_Graph.md) | `Knowledge_Graph.docx` | Knowledge Graph Diagram | Architecture / data chapter (Planned) |
| 29 | `09_Additional_Architecture_Diagrams` | [`AI_Processing_Pipeline.md`](../09_Additional_Architecture_Diagrams/AI_Processing_Pipeline.md) | `AI_Processing_Pipeline.docx` | AI Processing Pipeline Diagram | Architecture / data chapter |
| 30 | `10_Final_Review` | [`Diagram_Consistency_Checklist.md`](Diagram_Consistency_Checklist.md) | `Diagram_Consistency_Checklist.docx` | Diagram Consistency Checklist | Quality / index support |

---

## Recommended Drawing Order

| Step | Diagrams / Tasks | Scope |
|---|---|---|
| 1 | Use Case Diagram & Use Case Descriptions | Core role-to-goal baseline |
| 2 | Activity 01 (Authentication), Activity 02 (Meeting Management), Activity 03 (Live Meeting) | Core MVP workflows |
| 3 | Sequence 01 (Authentication), Sequence 02 (Meeting Creation), Sequence 03 (Join), Sequence 04 (Live Communication) | Core MVP interactions |
| 4 | Activity 04–06 & Sequence 05–08 (Audio/STT, Speaker Attribution, Planned Extraction & Copilot) | AI & planned interactions |
| 5 | DFD Level 0, then DFD Level 1 | Balanced data flow models |
| 6 | Meeting Lifecycle State Machine & AiraMeet User Journey | Lifecycle & end-to-end UX |
| 7 | System Architecture, Component, Deployment, ERD, Knowledge Graph, AI Pipeline | Structural & data models |
| 8 | Apply [`Diagram_Consistency_Checklist.md`](Diagram_Consistency_Checklist.md) | Final verification before report insertion |

---

## Recommended Report Placement

| Artifact Group | Recommended Placement | Notes |
|---|---|---|
| Introduction & Requirements (`3.1`, `3.2.1`, `3.2.2`) | Chapter 3 | Core requirements specification |
| Use Cases, Activities, Sequences, DFDs, State Machine, User Journey | Chapter 3 (System Analysis & Design) | Behavioral and analysis models |
| System Architecture, Component, Deployment Diagrams | Architecture / Design Chapter | Unless university template prescribes Chapter 3 |
| ERD Specification | Data Design Section | Requirements-facing ERD may go in Chapter 3 per department format |
| Knowledge Graph & AI Processing Pipeline | AI / Architecture Design | Mark post-MVP capabilities visibly as planned |

---

## Source Note

> [!IMPORTANT]
> The referenced proposal attachment was not available in the workspace. These specifications rely on the repository documents listed in [`3.1_Introduction.md`](../01_Introduction/3.1_Introduction.md). Reconcile content with the graduation proposal before submission.
