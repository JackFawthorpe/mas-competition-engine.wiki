```mermaid

---
Title: Request For Action Event Handling
---
classDiagram

   class RequestForActionRouter {
    - RequestForActionRouter singleton$
    - Map~Player, RequestForActionHandler ~ routes
    + getInstance()$
    + AddHandler(RequestForActionHandler actionHandler, Player player)
    + RequestAction(PlayerAction action, Player player): ActionResponse
   }

   class RequestForActionHandler {
    + handleAction(PlayerAction Action): ActionResponse
   }

   <<interface>> RequestForActionHandler

   class PlayerController {
    Player player
    + handleAction(PlayerAction Action): ActionResponse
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
    }

    class PlayerActionCode {
        RequestForDiscard
        RequestForDraw
        RequestForPlayCard
        RequestForTrashCard
        ...
    }

    class ActionResponse {
        +getResponse(): Object
    }

    <<interface>> ActionResponse

    <<enum>> PlayerActionCode

    %% Relationships
    RequestForActionRouter --> PlayerAction
    PlayerAction *-- PlayerActionCode
    PlayerAction --> Player
    PlayerController --|> RequestForActionHandler
    RequestForActionHandler ..> RequestForActionRouter
    PlayerController ..* Player
    RequestForActionRouter --> RequestForActionHandler
```