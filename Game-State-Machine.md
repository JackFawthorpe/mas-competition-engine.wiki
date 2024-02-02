```mermaid
---
title: Game State Machine
---
flowchart TD
    A[Start of game] --> B
    B[Player turn] --> B
    B[Player turn] -- Any end condition met --> C(End of Game)
```