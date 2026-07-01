# Project Documentation

**Project Architecture Overview**

The project is a Tic Tac Toe game built using the FastAPI framework, which provides a simple and efficient way to create APIs and establish WebSocket connections. The game is designed for real-time interactions between two players.

**Main Components**

1. **Game Class**: A `Game` class is defined to manage the state of a Tic Tac Toe game, including the game board, players, current turn, and winner.
2. **FastAPI Application**: A FastAPI application is set up with several endpoints to handle HTTP and WebSocket requests.
3. **Endpoints**:
	* **`/create-game`**: An HTTP GET endpoint that creates a new game and returns its ID.
	* **`/ws/{game_id}/{symbol}`**: A WebSocket endpoint that handles real-time connections for players.

**Main Entry Points**

The main entry point of the project is the `main.py` file, which sets up the FastAPI application and defines the game logic. The entry points for the game are:

1. **`/create-game`**: Clients can send a GET request to this endpoint to create a new game and receive the game ID.
2. **`/ws/{game_id}/{symbol}`**: Clients can establish a WebSocket connection to this endpoint to join a game and interact with other players in real-time.

**Dependencies**

The project depends on the following libraries:

1. **`fastapi`**: For building the API and establishing WebSocket connections.
2. **`uuid`**: For generating unique IDs for games.
3. **`fastapi.middleware.cors`**: For configuring Cross-Origin Resource Sharing (CORS) middleware to allow requests from different origins.

**Functionality**

The project provides the following functionality:

1. Creates a new game with a unique ID when a client sends a GET request to the `/create-game` endpoint.
2. Establishes a WebSocket connection for players to join a game and interact with each other in real-time.
3. Sends the initial game state to both players when two players are connected to the same game.
4. Updates the game state, checks for a winner, and sends the updated game state to both players when a player makes a move.
5. Removes a player from the game when a player disconnects.