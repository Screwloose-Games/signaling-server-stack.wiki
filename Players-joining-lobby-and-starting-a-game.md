```mermaid
sequenceDiagram
    participant FirstPlayer as First Player
    participant SecondPlayer as Second Player
    participant Server as Signaling Server

    FirstPlayer->>Server: GET /api/lobbies?game_id=game123
    Server-->>FirstPlayer: [] (No lobbies available)

    FirstPlayer->>Server: POST /api/lobbies
    Note right of Server: Lobby created and player auto-joined
    Server-->>FirstPlayer: { "lobby_id": "lobby123", ... }

    SecondPlayer->>Server: GET /api/lobbies?game_id=game123
    Server-->>SecondPlayer: [{ "lobby_id": "lobby123", ... }]

    SecondPlayer->>Server: POST /api/lobbies/lobby123/join
    Server-->>SecondPlayer: { "message": "Joined lobby successfully", ... }
    Note right of Server: SecondPlayer joins the lobby

    FirstPlayer->>Server: POST /api/lobbies/lobby123/start
    Server-->>FirstPlayer: { "message": "Game started successfully", ... }
    Note right of Server: All players in lobby transitioned to game session
```