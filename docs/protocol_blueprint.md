## Transport & Serialization

| Property | Value |
|---|---|
| Transport | TCP |
| Serialization | JSON (Option A) |
| Character encoding | UTF-8 |
| Framing | Newline-delimited JSON, with one JSON object per line |
| Termination | '\n' at end of message. |

---

## Framing Rules

### Wire Stream Examples

Note: `⏎` is a newline character on the wire stream.

**Example stream from server to P1 after P1 initially joins**

```
{"msg_type":"LOBBY_WAIT","timestamp":1790000001}⏎{"msg_type":"GAME_START","player_role":"P1","opponent_alias":"Lenny","timestamp":1790000010}⏎{"msg_type":"STATE_UPDATE","status":"WAITING_FOR_OPPONENT","your_selection":"SPOCK","opponent_selection":null,"round_winner":null,"score":{"wins":0,"losses":0,"draws":0},"timestamp":1790000015}⏎{"msg_type":"STATE_UPDATE","status":"ROUND_RESULT","your_selection":"SPOCK","opponent_selection":"ROCK","round_winner":"YOU","score":{"wins":1,"losses":0,"draws":0},"timestamp":1790000018}⏎
```

## Message Specifications

### Common Rules

- **No client identifiers:** TCP socket is used by the server to identify which client it is receiving from.
- **Personalized server messages:** The server generates certain messages for each client (i.e., you are P1 and opponent is P2 vs your are P2 and opponent is P1)

### `CONNECT`

**Direction:** Client → Server
**Purpose:** Initial message from client to server requesting to join game.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"CONNECT"` |
| `alias` | string | yes | Display name chosen by the player; must be non-empty |
| `timestamp` | integer | yes | Unix epoch seconds |

```json
{"msg_type":"CONNECT","alias":"Shelly","timestamp":1790000000}
```

**Server response:** `LOBBY_WAIT` if this is the first player; `GAME_START` to both clients if this is the second.

**Reconnect:** if a match is in progress and `alias` matches a player who is `TEMPORARILY_DISCONNECTED`, the server re-binds this socket to that player's seat and sends `STATE_RESUME` to both clients (see *Stateful Disconnect & Reconnect Recovery*). Any other `CONNECT` during a match gets `ERROR` `NOT_IN_GAME`.

---

### `LOBBY_WAIT`

**Direction:** Server → Client
**Purpose:** Tells first player their connection was accepted and that they are waiting for another player.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"LOBBY_WAIT"` |
| `timestamp` | integer | yes | Unix epoch seconds |

```json
{"msg_type":"LOBBY_WAIT","timestamp":1790000001}
```

---

### `GAME_START`

**Direction:** Server → each Client (personalized)
**Purpose:** Assigns player role, tells opponent name, and starts game.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"GAME_START"` |
| `player_role` | string | yes | `"P1"` (first to connect) or `"P2"` (second to connect) |
| `opponent_alias` | string | yes | The other player's alias |
| `timestamp` | integer | yes | Unix epoch seconds |

```json
// to Shelly (connected first)
{"msg_type":"GAME_START","player_role":"P1","opponent_alias":"Lenny","timestamp":1790000010}
// to Lenny (connected second)
{"msg_type":"GAME_START","player_role":"P2","opponent_alias":"Shelly","timestamp":1790000010}
```

---

### `MOVE`

**Direction:** Client → Server
**Purpose:** Tells server what the player selected.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"MOVE"` |
| `selection` | string | yes | '"ROCK"', '"PAPER"', '"SCISSORS"', '"LIZARD"', or '"SPOCK"' |
| `timestamp` | integer | yes | Unix epoch seconds |

```json
{"msg_type":"MOVE","selection":"SPOCK","timestamp":1790000015}
```

**Server response:** `STATE_UPDATE` (accepted) or `ERROR` (rejected).

---

### `STATE_UPDATE`

**Direction:** Server → Client(s) (personalized)
**Purpose:** 
- **`WAITING_FOR_OPPONENT`:** sent to the first player a 'MOVE' message is received from.
- **`ROUND_RESULT`:** sent to both players once both have moved, provides state at end of round.
- **`OPPONENT_DISCONNECTED`:** sent to the remaining player when the opponent's connection drops mid-game. The match is paused and held for `grace_seconds`.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"STATE_UPDATE"` |
| `status` | string | yes | `"WAITING_FOR_OPPONENT"`, `"ROUND_RESULT"` or `"OPPONENT_DISCONNECTED"` |
| `your_selection` | string or null | yes | The recipient's `Selection` this round; `null` only for `OPPONENT_DISCONNECTED` when the recipient has not moved yet |
| `opponent_selection` | string or null | yes | The opponent's `Selection`; `null` when `status` is `WAITING_FOR_OPPONENT` |
| `round_winner` | string or null | yes | `"YOU"`, `"OPPONENT"` or `"DRAW"`; `null` when `status` is `WAITING_FOR_OPPONENT` |
| `score` | `Score` | yes | Recipient-relative score |
| `grace_seconds` | integer | `OPPONENT_DISCONNECTED` only | Seconds the server holds the dropped player's seat |
| `message` | string | `OPPONENT_DISCONNECTED` only | Human-readable notice for display |
| `timestamp` | integer | yes | Unix epoch seconds |

```json
// Lenny's connection dropped after Shelly locked in ROCK (sent to Shelly)
{"msg_type":"STATE_UPDATE","status":"OPPONENT_DISCONNECTED","your_selection":"ROCK","opponent_selection":null,"round_winner":null,"score":{"wins":1,"losses":0,"draws":0},"grace_seconds":60,"message":"Player Lenny disconnected. Waiting for reconnect...","timestamp":1790000020}

// Shelly picked first; Lenny has not moved yet (sent to Shelly only)
{"msg_type":"STATE_UPDATE","status":"WAITING_FOR_OPPONENT","your_selection":"SPOCK","opponent_selection":null,"round_winner":null,"score":{"wins":1,"losses":0,"draws":2},"timestamp":1790000015}

// Lenny picked ROCK; round resolved (sent to Shelly)
{"msg_type":"STATE_UPDATE","status":"ROUND_RESULT","your_selection":"SPOCK","opponent_selection":"ROCK","round_winner":"YOU","score":{"wins":2,"losses":0,"draws":2},"timestamp":1790000018}

// Same round (sent to Lenny)
{"msg_type":"STATE_UPDATE","status":"ROUND_RESULT","your_selection":"ROCK","opponent_selection":"SPOCK","round_winner":"OPPONENT","score":{"wins":0,"losses":2,"draws":2},"timestamp":1790000018}

// A tied round (both picked PAPER, sent to Shelly)
{"msg_type":"STATE_UPDATE","status":"ROUND_RESULT","your_selection":"PAPER","opponent_selection":"PAPER","round_winner":"DRAW","score":{"wins":2,"losses":0,"draws":3},"timestamp":1790000025}
```

---

### `STATE_RESUME`

**Direction:** Server → each connected Client (personalized)
**Purpose:** Sent to both players when a `TEMPORARILY_DISCONNECTED` player reconnects. Carries everything a fresh client process needs to rebuild its view of the match.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"STATE_RESUME"` |
| `player_role` | string | yes | Recipient's role, `"P1"` or `"P2"` (unchanged from `GAME_START`) |
| `opponent_alias` | string | yes | The other player's alias |
| `round` | integer | yes | Current 1-based round number |
| `your_selection` | string or null | yes | Move the recipient already locked in this round, or `null` if they still owe one |
| `opponent_moved` | boolean | yes | Whether the opponent already locked in a move this round (the move itself stays hidden) |
| `opponent_status` | string | yes | `"CONNECTED"` or `"TEMPORARILY_DISCONNECTED"` (both players dropped and only one has returned) |
| `score` | `Score` | yes | Recipient-relative score |
| `timestamp` | integer | yes | Unix epoch seconds |

```json
// To Lenny, who re-ran the client mid-round 2
{"msg_type":"STATE_RESUME","player_role":"P2","opponent_alias":"Shelly","round":2,"your_selection":null,"opponent_moved":true,"opponent_status":"CONNECTED","score":{"wins":0,"losses":1,"draws":0},"timestamp":1790000023}
// To Shelly, at the same time
{"msg_type":"STATE_RESUME","player_role":"P1","opponent_alias":"Lenny","round":2,"your_selection":"ROCK","opponent_moved":false,"opponent_status":"CONNECTED","score":{"wins":1,"losses":0,"draws":0},"timestamp":1790000023}
```

---

### `ERROR`

**Direction:** Server → Client (only the client that sent a bad message)
**Purpose:** Rejects client message. Does not change game state, so client can send a corrected message.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"ERROR"` |
| `error_code` | string | yes | One of the codes below |
| `error_message` | string | yes | Human-readable explanation for display |
| `timestamp` | integer | yes | Unix epoch seconds |

| `error_code` | Meaning | Example cause |
|---|---|---|
| `MALFORMED` | The message failed parsing or schema validation | Invalid JSON; invalid UTF-8; missing `msg_type` or a required field; wrong field type; unknown or server-only `msg_type` |
| `INVALID_MOVE` | The `MOVE` is well-formed but its value is not legal | `"selection":"STAR WARS"` |
| `DUPLICATE_MOVE` | The player already submitted a move this round (out-of-turn) | Second `MOVE` before the opponent has moved |
| `NOT_IN_GAME` | The message is not valid in the current game state (out-of-turn) | `MOVE` sent while in the lobby or after `GAME_OVER` |

```json
{"msg_type":"ERROR","error_code":"MALFORMED","error_message":"Missing required field: selection","timestamp":1790000014}
{"msg_type":"ERROR","error_code":"INVALID_MOVE","error_message":"Selection must be one of ROCK, PAPER, SCISSORS, LIZARD, SPOCK","timestamp":1790000014}
{"msg_type":"ERROR","error_code":"DUPLICATE_MOVE","error_message":"You already selected a move this round","timestamp":1790000016}
{"msg_type":"ERROR","error_code":"NOT_IN_GAME","error_message":"The game has not started yet","timestamp":1790000005}
```

---

### `DISCONNECT`

**Direction:** Client → Server
**Purpose:** Player deliberately sends a message to quit.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"DISCONNECT"` |
| `timestamp` | integer | yes | Unix epoch seconds |

```json
{"msg_type":"DISCONNECT","timestamp":1790000030}
```

---

### `GAME_OVER`

**Direction:** Server → each remaining Client (personalized)
**Purpose:** Communicates to client the final game state.

| Field | Type | Required | Description |
|---|---|---|---|
| `msg_type` | string | yes | `"GAME_OVER"` |
| `winner` | string | yes | `"YOU"` or `"OPPONENT"` |
| `reason` | string | yes | `"WIN"` (a player reached 3 round wins) or `"FORFEIT"` (the opponent disconnected mid-game) |
| `score` | `Score` | yes | Recipient-relative final score |
| `timestamp` | integer | yes | Unix epoch seconds |

```json
// Match won normally (sent to the winner)
{"msg_type":"GAME_OVER","winner":"YOU","reason":"WIN","score":{"wins":3,"losses":1,"draws":2},"timestamp":1790000040}

// Same match (sent to the loser)
{"msg_type":"GAME_OVER","winner":"OPPONENT","reason":"WIN","score":{"wins":1,"losses":3,"draws":2},"timestamp":1790000040}

// Opponent disconnected mid-game (sent to the remaining player only)
{"msg_type":"GAME_OVER","winner":"YOU","reason":"FORFEIT","score":{"wins":1,"losses":2,"draws":0},"timestamp":1790000033}
```

A draw outcome is not possible because the win condition is based purely on number of wins.

---

## Message Validation & Dispatch

Order of server checks on messages from clients. Error message is sent to offending client and game state does not change.

| Order | Check | Failure response |
|---|---|---|
| 1 | Line decodes as UTF-8 | `ERROR` `MALFORMED` |
| 2 | Line parses as a JSON object | `ERROR` `MALFORMED` |
| 3 | `msg_type` is present and is a client-to-server type (`CONNECT`, `MOVE`, etc.) | `ERROR` `MALFORMED` |
| 4 | All required fields for that type are present with the correct types | `ERROR` `MALFORMED` |
| 5 | The message is allowed in the current game state | `ERROR` `NOT_IN_GAME` |
| 6 | (`MOVE` only) The sender has not already moved this round | `ERROR` `DUPLICATE_MOVE` |
| 7 | (`MOVE` only) `selection` is a valid `Selection` | `ERROR` `INVALID_MOVE` |

---

## Connection Termination & Socket Lifecycle

A connection can end in three ways. The server maps all three to the same internal event, **`CLIENT_DISCONNECTED`**, which drives the state machine (see `fsm_specification.md`).

### Application Layer Graceful 'DISCONNECT'

1. The client sends `{"msg_type":"DISCONNECT","timestamp":...}⏎`.
2. The client closes the socket.
3. The server receives the `DISCONNECT`, raises `CLIENT_DISCONNECTED` for that player, and closes the appropriate socket socket.

### Graceful TCP FIN without `DISCONNECT`

If a client process exits normally during cleanup or closes its socket without sending `DISCONNECT` (i.e., ctrl + C), the operating system still sends a TCP FIN.

When the peer has closed cleanly, `recv()` does not raise an exception; it returns 0 bytes (`b""`). This is the POSIX end-of-file indicator.

Every receive loop checks for this.

Any bytes still in the receive buffer without a terminating `\n` at EOF are an incomplete message and are discarded.

### Abrupt: TCP RST, Crashes, Network Drops

If a client leaves without sending a TCP FIN, the server will detect it:

| Signal | When it occurs |
|---|---|
| `ConnectionResetError` | After the peer's host responds with TCP RST |
| `BrokenPipeError` | Send to a socket whose remote end has already closed |
| `ConnectionAbortedError` | Local OS aborts connection |
| `TimeoutError` / `socket.timeout` | The idle timeout (60 seconds) expires |

All socket traffic is wrapped with error handling so that disconnects do not crash the server.

### Server Response by State

| Server state when `CLIENT_DISCONNECTED` occurs | Server action |
|---|---|
| Lobby (one player connected) | Close player socket and return to waiting for players. No message is sent. |
| Mid-game, deliberate `DISCONNECT` | Close the leaving player's socket. Send the remaining player `GAME_OVER` with `winner: "YOU"` and `reason: "FORFEIT"`, then close socket and run cleanup. |
| Mid-game, abrupt drop (FIN without `DISCONNECT`, RST, send error, idle timeout) | Mark the player `TEMPORARILY_DISCONNECTED` and hold the game for 60 s (see below). |
| After `GAME_OVER` has been sent | Ignore, as cleanup is imminent. |

### Stateful Disconnect & Reconnect Recovery

1. **State preservation.** When a seated player's socket drops mid-game without a `DISCONNECT` (`recv()` returns 0, `ECONNRESET`, `EPIPE`, or the idle timeout), the server does not crash or delete the room. It marks the player `TEMPORARILY_DISCONNECTED`, keeps the move slots, scores and round counter, sends the opponent `STATE_UPDATE` / `OPPONENT_DISCONNECTED`, and starts a 60 s grace timer. Scoring is paused while any player is temporarily disconnected; the remaining player may still lock in a move.
2. **Reconnection handshake.** The player re-runs the client with the same alias (`./client -i <host> -p <port> -n <alias>`). Its `CONNECT` matches the held seat, the new socket is attached to it, and `STATE_RESUME` is sent to both players.
3. **Resumption.** Both clients rebuild their view from `STATE_RESUME` (round, score, who has moved) and play continues. If both moves are already in, the round is scored immediately.
4. **Grace expiry.** If the player does not return within 60 s, the server treats them as having left: the opponent receives `GAME_OVER` / `FORFEIT` and the server runs cleanup.

Players are matched by alias, so two players in the same match should use different aliases. In the lobby (before `GAME_START`) a drop still just returns the server to waiting.

### Client Handling of Server Loss

If the client's receive returns `b""`, or it catches `ConnectionResetError`, `BrokenPipeError` or `ConnectionAbortedError` on the server connection, the client prints a notice that the connection to the server was lost and exits. Mid-game it also prints the exact command to re-run (same host, port and alias) to resume within the 60 s grace period. The client does not reconnect automatically.
