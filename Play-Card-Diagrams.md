```mermaid

---
Title: Card
---
classDiagram
 
 class Card {
    int actions,
    int buys,
    int money,
    Player owner,
    + Card card(actions, buys, money)
    + setOwner(Player owner)
    + PlayCard()
    - HandleIncrements()
    - overrideable HandlePlayerActions()
    - HandleDiscard()
 }

 <<abstract>> Card
```