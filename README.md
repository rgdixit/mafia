# Mafia

A Mafia party game for 4–6 players that runs in the browser. English and Hindi.

- **index.html** is the online version. One player creates a room and the others join with the room code or invite link, each on their own phone. The host's phone runs the game. Messages go through the free [ntfy.sh](https://ntfy.sh) relay. Roles, night moves and votes are encrypted end to end (ECDH P-256 + AES-GCM), so only the host's phone can read them.
- **local.html** is the one-phone version, where you pass the phone around.

Roles: Mafia, Doctor (optional), Detective (optional), Villagers.
