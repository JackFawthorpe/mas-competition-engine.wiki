# Flow of Game

The following are sequence diagrams to outline the involvement of each component whilst playing an action card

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

