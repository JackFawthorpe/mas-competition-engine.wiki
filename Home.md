# Flow of Game

The following are sequence diagrams to outline the involvement of each component within the game

## Action Phase of Turn
```mermaid
sequenceDiagram
participant TM as TurnManager
participant RFA as RequestForActionRouter
participant PC as PlayerController
participant P as Player
participant CI as ControllerImplementation
participant C as Card

TM->>RFA: Queue PlayActionRequest
RFA->>PC: PlayActionRequest
PC->>P: Get Action Cards
P ->>PC: Action Cards
PC->>CI: Pick Action Card
CI->>PC: Picks Action or Card or null
alt Skips Play
    PC->>TM: Response Sent (null)
else Plays card
    PC->>C: Play Card
    C->>PC: Card Played
    PC->>RFA: Response Sent (Card Played)
    RFA->>TM: Response Sent (Card Played)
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
    alt Skips buy
        PC ->> RFA: Response
        RFA ->> TM: Response
    else Buys Card
        PC ->> RFA: Return Card Chosen
        RFA ->> TM: Return Response
        TM ->> KM: Remove Card From Kingdom
    end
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

