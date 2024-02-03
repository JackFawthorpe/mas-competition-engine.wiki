# Flow of Game

The following are sequence diagrams to outline the involvement of each component within the game

## Action Phase of Turn
```mermaid
sequenceDiagram
participant TM as TurnManager
participant PC as PlayerController
participant P as Player
participant C as Card
participant RFA as RequestForActionRouter

TM->>PC: Play Action Request Card
activate PC
PC->>P: Get Hand
activate P
P->>PC: Cards
deactivate P
alt Skips Play
    PC->>TM: Response Sent (False)
else Plays card
    PC->>C: Play Card
    activate C
    C->>RFA: Request for Player Input
    activate RFA
    RFA->>C: Player Input Results
    deactivate RFA
    C->>PC: Card Played
    deactivate C
    PC->>TM: Response sent (True)
    deactivate PC
end
```

# Class Diagrams

## Request For Action Routing
```mermaid
classDiagram
    class RequestForActionRouter {
        addHandler(PlayerController controller, Player player)
        requestAction(PlayerActionRequest request) : PlayerActionResponse
    }

    class PlayerActionRequest {
        PlayerActionRequestCode code
        execute()
    }
    
    class PlayerController {
        Player player
        handleAction(PlayerActionRequest action) : PlayerActionResponse
    }

    class Player {

    }

    class PlayerActionRequestCode {

    }

    class PlayerActionResponse {

    }

    %% Typings
    <<abstract>> PlayerActionRequest
    <<enum>> PlayerActionRequestCode
    <<markerInterface>> PlayerActionResponse

    %% Relationships
    RequestForActionRouter ..> PlayerActionRequest
    RequestForActionRouter ..> PlayerController
    RequestForActionRouter ..> Player
    RequestForActionRouter ..> PlayerActionResponse
    Player ..* PlayerController
    PlayerActionRequest ..> PlayerActionRequestCode
    PlayerController ..> PlayerActionRequestCode
    PlayerController ..> PlayerActionResponse
```

