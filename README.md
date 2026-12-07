# Rock-Paper-Scissors-Lizard-Spock

A two-player, networked Rock-Paper-Scissors-Lizard-Spock (RPSLS) game written in C for POSIX systems. A multithreaded TCP game server keeps the authoritative game state, and an interactive command-line client lets each player join by DNS name, pick moves and follow the score in real time. The system is deployed on a Cisco Modeling Labs (CML) topology: one router, three subnets, DHCP and DNS served by the router, and Alpine Linux hosts.

First player to **3 round wins** takes the match. Draws are thrown out.

| Move | Beats |
|---|---|
| Rock | Scissors, Lizard |
| Paper | Rock, Spock |
| Scissors | Paper, Lizard |
| Lizard | Paper, Spock |
| Spock | Rock, Scissors |

---

## Requirements

| Requirement | Details |
|---|---|
| Operating system | Linux / POSIX. Built and tested on **Alpine Linux** (musl libc) in CML and WSL. |
| Compiler and build tools | `gcc` and `make`. On Alpine: `apk add build-base` |
| Source download | `git` (or `wget` for a tarball) |
| Network | TCP connectivity from clients to the server port (default examples use **8080**) |
| DNS (optional) | A record for the server hostname, e.g. `server.schindler.edu → 192.168.20.100`. Clients can also connect by IP. |

The build uses `-std=gnu11 -Wall -Wextra -O2 -pthread` and compiles with no warnings.

---

## Network topology (CML)

```
                         ext-conn-0 (internet, setup only)
                               |
                             Gi0/0
 NS-Client1 --eth0-- Gi0/1 [ NS-R1 ] Gi0/3 --eth0-- NS-Server
 (Subnet A)                    Gi0/2                (Subnet C)
                               |
                          NS-Client2
                          (Subnet B)
```

| Node | Interface / subnet | Address | Role |
|---|---|---|---|
| **NS-R1** (Cisco IOSv) | Gi0/1, Gi0/2, Gi0/3 | `192.168.10.1`, Subnet B gateway, `192.168.20.1` | Default gateway for all three subnets, DHCP server for Subnets A and B, DNS server for `server.schindler.edu` |
| **NS-Client1** (Alpine) | Subnet A `192.168.10.0/24` | DHCP lease | Player 1 or Player 2 |
| **NS-Client2** (Alpine) | Subnet B | DHCP lease | Player 1 or Player 2 |
| **NS-Server** (Alpine) | Subnet C `192.168.20.0/24` | `192.168.20.100` | Game server, authoritative game state |
| **ext-conn-0** | Gi0/0 | n/a | Internet access for cloning and installing packages only; game traffic never uses it |

The full CML lab export is in [`Sprint4/sprint_4_topology.yaml`](Sprint4/sprint_4_topology.yaml).

---

## Setup

Run on **every** node that will act as the server or a client.

```sh
# 1. Install the toolchain (root required; use sudo or doas if not root)
sudo apk update
sudo apk add git build-base

# 2. Get the code
git clone https://github.com/NicholasSchindler/CS457_Project.git
cd CS457_Project/src

# 3. Build ./server and ./client
make
```

Already cloned? Update and rebuild with:

```sh
cd ~/CS457_Project && git pull && cd src && make
```

Other build targets:

```sh
make clean    # remove ./server, ./client and object files
```

---

## Running the game

### 1. Start the server (NS-Server)

```sh
./server -p 8080
```

Expected output:

```
[22:15:01] NET    Listening on 0.0.0.0:8080 (TCP)
[22:15:01] FSM    INIT -> WAITING_FOR_PLAYERS
```

Leave it running. The server logs every connection, received and sent message, and state-machine transition with a timestamp.

### 2. Start one client per player (NS-Client1 and NS-Client2)

```sh
./client -i server.schindler.edu -p 8080 -n Shelly
./client -i server.schindler.edu -p 8080 -n Lenny
```

If `-n` is omitted, the client prompts for a player name. The first player sees `Waiting for Player 2...`; when the second joins, both see `GAME START!` and the round 1 prompt.

### 3. Play

On your turn, enter any of the following (case-insensitive):

| Move | Number | Name | Letter |
|---|---|---|---|
| Rock | `1` | `rock` | `r` |
| Paper | `2` | `paper` | `p` |
| Scissors | `3` | `scissors` | `s` |
| Lizard | `4` | `lizard` | `l` |
| Spock | `5` | `spock` | `k` |

Enter `q` (or press **Ctrl+C**) to quit. Quitting sends a `DISCONNECT` message and the opponent **wins by forfeit**.

---

## Command-line flags

### `server`

```
Usage: ./server -p <port>
```

| Flag | Required | Description |
|---|---|---|
| `-p <port>` | Yes | TCP port to listen on, **1024–65535**. The server binds to `0.0.0.0` (all interfaces). |
| `-h` | No | Show help and exit. |

### `client`

```
Usage: ./client -i <server_hostname_or_ip> -p <port> [-n <alias>]
```

| Flag | Required | Description |
|---|---|---|
| `-i <host>` | Yes | Server DNS hostname or IPv4 address, e.g. `server.schindler.edu` or `192.168.20.100`. Resolved with `getaddrinfo()`. |
| `-p <port>` | Yes | Server TCP port, **1024–65535**. |
| `-n <alias>` | No | Player name, 1–32 characters. Prompted for if omitted. Use the **same** name to reconnect. |
| `-h` | No | Show help and exit. |

### Validation and exit codes

| Situation | Behavior | Exit code |
|---|---|---|
| `-h` | Prints usage | `0` |
| Missing required flag, flag without a value, unknown flag, extra argument | Prints an `[ERROR]` line and usage | `1` |
| Port not an integer from 1024 to 65535 | `[ERROR] Invalid port '<value>': must be an integer from 1024 to 65535.` | `1` |
| DNS lookup fails (client) | `[ERROR] Unable to resolve DNS hostname '<host>' (...)` plus a hint to check the router's DNS configuration | `1` |
| Connection refused or unreachable (client) | `[ERROR] Unable to connect to <host> (<ip>) port <port>: ...` | `1` |
| Match finishes or player quits | Normal exit | `0` |
| Connection to the server lost mid-game (client) | Error message plus the exact command to resume | `1` |

---

## Disconnect and reconnect recovery

If a client drops **without** quitting — terminal window closed, process killed, or a network outage — the server does **not** end the match:

1. The player is marked `TEMPORARILY_DISCONNECTED`. The board, scores and round are kept, and a **60-second** grace timer starts.
2. The opponent sees `[NOTICE] <name> disconnected. Waiting up to 60 s for them to reconnect...` and may still lock in a move.
3. The dropped player re-runs the client with the **same name** within 60 seconds:
   ```sh
   ./client -i server.schindler.edu -p 8080 -n Lenny
   ```
4. Both clients receive `STATE_RESUME`. The returning player sees `SESSION RESUMED!` with the same round and score, and play continues.
5. If the player doesn't return in time, the opponent wins by forfeit.

| How a client stops | Result |
|---|---|
| Closing the window, network drop, **Ctrl+\\**, `pkill -9 client` | Match held for 60 s; can reconnect |
| `q` or **Ctrl+C** | Deliberate quit; opponent wins immediately by forfeit |

Players are matched by name, so the two players in a match must use different names.

---

## Protocol summary

- **Transport:** TCP (`AF_INET`, `SOCK_STREAM`)
- **Encoding:** UTF-8 JSON, one object per message
- **Framing:** each message ends with `\n`. The receiver splits the byte stream on newlines and never assumes one `recv()` equals one message. Messages longer than 1024 bytes are rejected.

| Message | Direction | Purpose |
|---|---|---|
| `CONNECT` | Client → Server | Join with an alias, or reconnect to a held seat |
| `LOBBY_WAIT` | Server → Client | First player is waiting for an opponent |
| `GAME_START` | Server → Clients | Assigns roles (`P1` / `P2`) and names the opponent |
| `MOVE` | Client → Server | Player's selection for the round |
| `STATE_UPDATE` | Server → Client(s) | `WAITING_FOR_OPPONENT`, `ROUND_RESULT` or `OPPONENT_DISCONNECTED` |
| `STATE_RESUME` | Server → Clients | Game snapshot sent to both players after a reconnect |
| `ERROR` | Server → Client | Rejects a bad message without changing game state |
| `DISCONNECT` | Client → Server | Deliberate quit |
| `GAME_OVER` | Server → Clients | Winner, reason (`WIN` or `FORFEIT`) and final score |

Example exchange:

```
→ {"msg_type":"CONNECT","alias":"Shelly","timestamp":1796610018}
← {"msg_type":"LOBBY_WAIT","timestamp":1796610018}
← {"msg_type":"GAME_START","player_role":"P1","opponent_alias":"Lenny","timestamp":1796610025}
→ {"msg_type":"MOVE","selection":"SPOCK","timestamp":1796610060}
← {"msg_type":"STATE_UPDATE","status":"ROUND_RESULT","your_selection":"SPOCK","opponent_selection":"ROCK","round_winner":"YOU","score":{"wins":1,"losses":0,"draws":4},"timestamp":1796610060}
```

Full specification: [`docs/protocol_blueprint.md`](docs/protocol_blueprint.md).

---

## Architecture

| Component | Model | Details |
|---|---|---|
| Server, main thread | Blocking accept loop | `socket` → `bind(0.0.0.0)` → `listen` → `accept`, one detached thread per connection |
| Server, client threads | Thread per connection | Receives, frames and validates messages; records joins and moves in the shared game record |
| Server, game thread | State machine | Sleeps on a condition variable; wakes on joins, moves, disconnects and reconnect deadlines |
| Client | Single-threaded `poll()` | Multiplexes the keyboard and the server socket |

All shared server state is guarded by **one mutex**. Each player has one move slot that may only be filled while empty, which enforces turns and rejects duplicate moves.

Server state machine:

```
INIT -> WAITING_FOR_PLAYERS -> P1_CONNECTED -> GAME_START -> WAITING_FOR_MOVES
WAITING_FOR_MOVES -> ERROR -> WAITING_FOR_MOVES             (bad message)
WAITING_FOR_MOVES -> SCORING -> NEW_ROUND -> WAITING_FOR_MOVES
SCORING -> GAME_OVER -> CLEANUP -> WAITING_FOR_PLAYERS      (3 wins)
WAITING_FOR_MOVES -> GAME_OVER                              (DISCONNECT = forfeit)
WAITING_FOR_MOVES (paused) -> WAITING_FOR_MOVES             (drop, then reconnect within 60 s)
WAITING_FOR_MOVES (paused) -> GAME_OVER                     (grace period expired = forfeit)
P1_CONNECTED -> WAITING_FOR_PLAYERS                         (P1 leaves the lobby)
```

More detail: [`docs/concurrency_design.md`](docs/concurrency_design.md), [`docs/fsm_specification.md`](docs/fsm_specification.md), [`src/README.md`](src/README.md).

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `make: not found` | Build tools not installed: `sudo apk add build-base` |
| `Unable to resolve DNS hostname` | Check DNS from the client with `nslookup server.schindler.edu`. Verify the `ip host` entry and `ip dns server` on R1, and that the DHCP pool hands out R1 as the DNS server. Or connect by IP: `-i 192.168.20.100`. |
| `Unable to connect ... Connection refused` | The server isn't running, or the port numbers don't match. |
| `NOT_IN_GAME: A game is already in progress` | A match is running. To reconnect, the name must match exactly (case-sensitive) and be within 60 s. |
| Reconnect starts a new lobby instead of resuming | The 60 s grace period expired and the match already ended. |
| `run_demo.sh: set: illegal option -` | The script has Windows (CRLF) line endings. Convert with `sed -i 's/\r$//' run_demo.sh`. |

---

## Repository layout

```
CS457_Project/
├── README.md                      Project entry point (this file)
├── sprint_0_sow.md                Statement of work and protocol specification template
├── docs/
│   ├── sprint_1_protocol.md       Message formats, validation order, connection lifecycle, reconnect recovery
│   ├── sprint_1_fsm.md            Server state machine (Mermaid flowchart)
│   ├── sprint_2_concurrency.md    Threading model, turn enforcement, score storage
│   ├── sequence_diagram.md        Round message sequence (Mermaid)
│   └── ai_prompts.md              AI prompts used during development
├── src/
│   ├── server.c                   Game server: CLI, listener, client threads, game-state thread
│   ├── client.c                   Game client: CLI, DNS resolution, poll() event loop, terminal UI
│   ├── common.c / common.h        Shared code: framing, JSON parsing and escaping, game rules, port validation
│   ├── Makefile                   Builds ./server and ./client
│   ├── run_demo.sh                Scripted localhost demo match
│   ├── README.md                  Implementation notes
│   └── logs/                      Captured demo run (server and both clients)
├── Sprint4/
│   ├── sprint_4_topology.yaml     CML lab export (1 router, 3 subnets)
│   ├── sprint_4_dns_lookup.pcap   DNS resolution capture
│   └── sprint_4_network_report.pdf
└── Sprint 5 Final/
    ├── sprint_5_degraded_network.pcap   Gameplay capture under CML link impairments
    ├── sprint_5_report.docx
    └── sprint_5_report.pdf
```
