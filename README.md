🂡 Blackjack Network Game – Hackathon Assignment
📌 Overview

This project implements a network-based Blackjack game using Python 3, UDP, and TCP.

The Server acts as the dealer.

The Client acts as the player.

The server advertises itself using UDP broadcast.

The client automatically discovers a server, connects via TCP, and plays the game.

The implementation follows exactly the assignment specifications for this year (Blackjack – not SpeedTest).

🧠 Game Rules (Simplified Blackjack)

Standard 52-card deck

Card values:

2–10 → numeric value

J, Q, K → 10

Ace → 11

No betting, no splitting, no special blackjack rule

Dealer hits until sum ≥ 17

Player Hit / Stand decision is handled automatically by the client logic

🌐 Network Protocol
1️⃣ UDP – Server Offer

Server broadcasts an offer message every second

Clients listen on a fixed UDP port

The first offer received is accepted

2️⃣ TCP – Game Communication

Client connects to the server using the TCP port from the offer

Client sends the number of rounds

Server and client exchange Blackjack payload messages

After all rounds:

Client prints statistics

TCP connection closes

Client returns to listening for offers

.
├── Server.py        # Blackjack server (dealer)
├── Client.py        # Blackjack client (player)
├── utils.py         # Packet encoding/decoding helpers
├── constants.py     # Protocol constants
└── README.md        # This file


▶ How to Run
1️⃣ Start the Server
python3 Server.py


Example output:

Server started, listening on IP address 192.168.1.210


The server will now:

Broadcast offers via UDP

Accept TCP connections

Handle multiple clients concurrently

2️⃣ Start the Client
python3 Client.py


The client will:

Ask for number of rounds

Listen for UDP offers

Connect automatically to the first server found

Play all rounds

Print results and statistics

Example output:

Enter number of rounds: 3
Client started, listening for offer requests...
Received offer from PerfectBlackjackServer at 192.168.1.210
Card: 13
Card: 10
YOU WIN ✅
Card: 7
Card: 5
Card: 10
YOU LOSE ❌
Card: 6
Card: 8
Card: 3
YOU WIN ✅
Finished playing 3 rounds, win rate: 0.67

🤖 Hit / Stand Logic

No user input is required for Hit / Stand

The client code decides automatically

This matches the assignment requirement:

“The client can choose between Hit and Stand”

The choice is made by the client logic, not by the user

⚙ Technical Notes

Uses Python socket library

No busy-waiting

CPU usage remains minimal

Handles corrupted or partial TCP reads correctly

Supports running multiple clients simultaneously

Uses SO_REUSEADDR / SO_REUSEPORT where required