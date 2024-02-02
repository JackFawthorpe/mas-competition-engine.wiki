```mermaid
---
Title: Request For Action Event Handling
---
classDiagram
   class RequestForActionBus {
    - RequestForActionBus singleton$
    - RequestForActionHandler[] listeners$
    + getInstance()$
    + AddListener(RequestForActionHandler listener)
    + RequestAction(PlayerAction action)
   }

   class RequestForActionHandler {
    + handleAction(PlayerAction Action)
   }

   <<interface>> RequestForActionHandler

   class PlayerController {
    Player player
   }

   class Player {
    int money
    int actions
    int buys
    Card[] toDraw
    Card[] hand
    Card[] discardPile
   }

    class PlayerAction {
        Object[] arguments
        PlayerActionCode code
        Player player
    }

    class PlayerActionCode {
        RequestForDiscard
        RequestForDraw
        RequestForPlayCard
        RequestForTrashCard
        ...
    }

    <<enum>> PlayerActionCode

    %% Relationships
    RequestForActionBus --> PlayerAction
    PlayerAction *-- PlayerActionCode
    PlayerAction --> Player
    PlayerController --|> RequestForActionHandler
    RequestForActionHandler ..> RequestForActionBus
    PlayerController ..* Player
    RequestForActionBus --> RequestForActionHandler
```