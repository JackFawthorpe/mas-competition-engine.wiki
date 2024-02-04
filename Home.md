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
    PC->>TM: Response Sent (null)
else Plays card
    PC->>C: Play Card
    activate C
    C->>RFA: Request for Player Input
    activate RFA
    RFA->>C: Player Input Results
    deactivate RFA
    C->>PC: Card Played
    deactivate C
    PC->>TM: Response sent (Card)
    deactivate PC
end
```

## Buy Action Flow

```mermaid
sequenceDiagram
    participant KM as KingdomManager
    participant TM as TurnManager
    participant RFA as RequestForActionRouter
    participant PC as PlayerController
    participant CI as ControllerImplementation

    TM ->> KM: Get available purchases (cost)
    KM ->> TM: List of available purchases
    TM ->> RFA: Request for player to buy a card
    RFA ->> PC: Forward Request
    PC ->> CI: Choose Card
    CI ->> PC: Card Chosen
    PC ->> RFA: Return Card Chosen
    RFA ->> TM: Return Response
sequenceDiagram
    participant KM as KingdomManager
    participant TM as TurnManager
    participant RFA as RequestForActionRouter
    participant PC as PlayerController
    participant CI as ControllerImplementation

    TM ->> KM: Get available purchases (cost)
    KM ->> TM: List of available purchases
    TM ->> RFA: Request for player to buy a card
    RFA ->> PC: Forward Request
    PC ->> CI: Choose Card
    CI ->> PC: Card Chosen
    PC ->> RFA: Return Card Chosen
    RFA ->> TM: Return Response
```

# Class Diagrams

## Request For Action Routing

The diagram below represents how the game system is able to prompt Players for decisions.
Player Controller is an abstract class that can be extended for AI, CLI and other player interfaces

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

