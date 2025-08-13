# Taxonomy

```mermaid
graph TD
  A["Intrinsic Motivation Objectives"]

  A --> KB["Knowledge-Based <br>(Information-Seeking)"]
  A --> CB["Competence-Based <br>(Skill Acquisition)"]

  CB --> CB1["Empowerment"]
  CB --> CB4["Competence Progress"]

  KB --> KB1["Novelty-Based"]
  KB --> KB2["Surprise-Based"]
  KB --> KB3["Information Gain"]
  KB --> KB4["Learning Progress / <br> Rate-of-learning Maximisation"]

  %% Styling
  classDef root fill:#FF8001,stroke-width:2px;
  classDef family fill:#FEAE00,stroke-width:2px;
  classDef subtype fill:#FEE44D,stroke-width:1px;

  class A root;
  class KB,CB family;
  class KB1,KB2,KB3,KB4,CB1,CB2,CB3,CB4 subtype;
```
