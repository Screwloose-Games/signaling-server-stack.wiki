# Signaling Server REST API Documentation

## **Authentication**

### **POST /api/auth/login**
Authenticate a user and retrieve a token for subsequent requests.

#### Request
```json
{
  "username": "player123",
  "password": "password"
}
```

#### Response
```json
{
  "token": "jwt_token_here"
}
```

#### Example cURL
```bash
curl -X POST http://localhost:3000/api/v1/auth/login \
     -H "Content-Type: application/json" \
     -d '{"username": "player123", "password": "password"}'
```

#### Notes
- Use the returned token in the `Authorization` header for all subsequent API calls.

---

## **Lobbies**

### **POST /api/lobbies**
Create a new lobby for a specific game.

#### Request
```json
{
  "game_id": "game123",
  "lobby_name": "Fun Lobby",
  "max_players": 4
}
```

#### Response
```json
{
  "lobby_id": "lobby123",
  "host_id": "player123",
  "lobby_name": "Fun Lobby",
  "current_players_count": 0,
  "max_players": 4
}
```

#### Example cURL
```bash
curl -X POST http://localhost:3000/api/v1/lobbies \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer your_access_token_here" \
     -d '{"game_id": "game123", "lobby_name": "Fun Lobby", "max_players": 4}'
```

---

### **GET /api/lobbies**
Retrieve a list of public lobbies for a specific game.

#### Query Parameters
- `game_id` (required): The ID of the game.

#### Response
```json
[
  {
    "lobby_id": "lobby123",
    "lobby_name": "Fun Lobby",
    "host_id": "player123",
    "current_players_count": 2,
    "max_players": 4
  }
]
```

#### Example cURL
```bash
curl -X GET "http://localhost:3000/api/v1/lobbies?game_id=game123" \
     -H "Authorization: Bearer your_access_token_here"
```

---

### **GET /api/lobbies/{lobby_id}**
Retrieve detailed information about a specific lobby.

#### Response
```json
{
  "lobby_id": "lobby123",
  "lobby_name": "Fun Lobby",
  "host_id": "player123",
  "current_players": ["player123", "player456"],
  "max_players": 4
}
```

#### Example cURL
```bash
curl -X GET http://localhost:3000/api/v1/lobbies/lobby123 \
     -H "Authorization: Bearer your_access_token_here"
```

---

### **POST /api/lobbies/{lobby_id}/join**
Join an existing lobby.

#### Response
```json
{
  "message": "Joined lobby successfully",
  "lobby_id": "lobby123",
  "current_players": ["player123", "player456"]
}
```

#### Example cURL
```bash
curl -X POST http://localhost:3000/api/v1/lobbies/lobby123/join \
     -H "Authorization: Bearer your_access_token_here"
```

---

### **POST /api/lobbies/{lobby_id}/leave**
Leave a lobby.

#### Response
```json
{
  "message": "Left lobby successfully",
  "lobby_id": "lobby123"
}
```

#### Example cURL
```bash
curl -X POST http://localhost:3000/api/v1/lobbies/lobby123/leave \
     -H "Authorization: Bearer your_access_token_here"
```

---

### **DELETE /api/lobbies/{lobby_id}**
Delete a lobby. Only the host can delete the lobby.

#### Response
```json
{
  "message": "Lobby deleted successfully"
}
```

#### Example cURL
```bash
curl -X DELETE http://localhost:3000/api/v1/lobbies/lobby123 \
     -H "Authorization: Bearer your_access_token_here"
```

---

## **Game Start**

### **POST /api/lobbies/{lobby_id}/start**
Start the game session for all players in the lobby. Only the host can initiate this action.

#### Response
```json
{
  "message": "Game started successfully",
  "players_in_game": ["player123", "player456"]
}
```

#### Example cURL
```bash
curl -X POST http://localhost:3000/api/v1/lobbies/lobby123/start \
     -H "Authorization: Bearer your_access_token_here"
```

---

## **Headers**

For all endpoints, include the following headers:

- **Authorization**: Bearer token from the login endpoint.
  ```
  Authorization: Bearer <jwt_token_here>
  ```
- **Content-Type**: Use `application/json` for request bodies.

---

## **Error Handling**

All error responses follow a standard format:

#### Standard Error Format
```json
{
  "error": "description of the error",
  "status_code": "<http_status_code>"
}
```

#### Examples
- **Unauthorized Access**
  ```json
  {
    "error": "Authentication required",
    "status_code": 401
  }
  ```
- **Lobby Not Found**
  ```json
  {
    "error": "Lobby not found",
    "status_code": 404
  }
  ```
- **Lobby Full**
  ```json
  {
    "error": "Lobby is full",
    "status_code": 403
  }
  ``` 