```mermaid

---
Title: Card
---
classDiagram
 
 class Card {
    int actions,
    int buys,
    int money,
    int victoryPoints,
    Player owner,
    + Card card(actions, buys, money)
    + getVictoryPoints(): int
    + setOwner(Player owner)
    + PlayCard()
    - HandleIncrements()
    - overrideable HandlePlayerActions()
    - HandleDiscard()
 }

 <<abstract>> Card
```