```mermaid
---
title: Overview State Machine
---
flowchart TD
    A[Start of game] --> B
    B[Player turn] --> B
    B[Player turn] -- Any end condition met --> C(End of Game)
```
End conditions:
1. Provinces have run out
2. Any 3 supply piles are empty

```mermaid

---
title: Player Turn State Machine
---
flowchart TD
    A[Start of Turn] --> B
    B[Action Phase] -- Player runs out of actions or Skips --> C
    C[Buy Phase] -- Player runs out of gold, Buys  or Skips --> D
    D[Clean-up Phase] --> E[End of turn] 

    %% Action phase Elaboration
    B --> A1
    A1[Play card] --> A2
    A2[Resolve Personal effects] -- No opponent effects --> B
    A2 -- Affects opponents --> A3
    A3[Resolve opponent effect] --> B
```