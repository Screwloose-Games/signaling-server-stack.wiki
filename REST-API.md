## **REST API Endpoints**

## **Authentication**
#### Endpoint: `POST /api/auth/login`
- **Description**: Authenticate a user and issue a token for subsequent requests.
- **Request**:
  ```json
  {
    "username": "player123",
    "password": "password"
  }
  ```
- **Response**:
  ```json
  {
    "token": "jwt_token_here"
  }
  ```

---

### **2. Lobby Management**
#### **Create Lobby**
- **Endpoint**: `POST /api/lobbies`
- **Description**: Create a new lobby for a game.
- **Request**:
  ```json
  {
    "game_id": "game123",
    "lobby_name": "Fun Lobby",
    "max_players": 4
  }
  ```
- **Response**:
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

#### **List Public Lobbies**
- **Endpoint**: `GET /api/lobbies?game_id={game_id}`
- **Description**: Retrieve a list of public lobbies for the specified game.
- **Response**:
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

#### **Get Lobby Details**
- **Endpoint**: `GET /api/lobbies/{lobby_id}`
- **Description**: Retrieve detailed information about a specific lobby.
- **Response**:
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

#### **Join Lobby**
- **Endpoint**: `POST /api/lobbies/{lobby_id}/join`
- **Description**: Add a player to a lobby.
- **Response**:
  ```json
  {
    "message": "Joined lobby successfully",
    "lobby_id": "lobby123",
    "current_players": ["player123", "player456"]
  }
  ```

---

#### **Leave Lobby**
- **Endpoint**: `POST /api/lobbies/{lobby_id}/leave`
- **Description**: Remove a player from a lobby.
- **Response**:
  ```json
  {
    "message": "Left lobby successfully",
    "lobby_id": "lobby123"
  }
  ```

---

#### **Delete Lobby**
- **Endpoint**: `DELETE /api/lobbies/{lobby_id}`
- **Description**: Delete a lobby. Only the host can delete the lobby.
- **Response**:
  ```json
  {
    "message": "Lobby deleted successfully"
  }
  ```

---

## **Game Start**
#### **Start Game**
- **Endpoint**: `POST /api/lobbies/{lobby_id}/start`
- **Description**: Transition all players in the lobby to the game session. Only the host can start the game.
- **Response**:
  ```json
  {
    "message": "Game started successfully",
    "players_in_game": ["player123", "player456"]
  }
  ```

---

### **Request and Response Headers**
For all endpoints:
- **Authorization**: Include the JWT token in the request header for authentication.
  - Example:
    ```
    Authorization: Bearer <jwt_token_here>
    ```
- **Content-Type**: Use `application/json` for request bodies.

---

### **Error Handling**
- **Standard Response Format**:
  ```json
  {
    "error": "description of the error",
    "status_code": 400
  }
  ```
- Examples:
  - **Unauthorized Access**:
    ```json
    {
      "error": "Authentication required",
      "status_code": 401
    }
    ```
  - **Lobby Not Found**:
    ```json
    {
      "error": "Lobby not found",
      "status_code": 404
    }
    ```
  - **Lobby Full**:
    ```json
    {
      "error": "Lobby is full",
      "status_code": 403
    }
    ```
