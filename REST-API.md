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

#### Notes
- Use the returned token in the `Authorization` header for all subsequent API calls.

---

## **Lobby Management**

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

---

### **DELETE /api/lobbies/{lobby_id}**
Delete a lobby. Only the host can delete the lobby.

#### Response
```json
{
  "message": "Lobby deleted successfully"
}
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
  "status_code": <http_status_code>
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