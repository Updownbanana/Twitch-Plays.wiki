This program allows Twitch chat members to join a queue. The streamer can pull a certain number of users from the front of this queue and add them to a group, then whisper all group members at once. This could be useful for things such as multiplayer game streams where a streamer can send viewers a code to join the game, one group at a time, based on who has been waiting the longest. Further features are also planned, such as displaying group members' chat messages separately and disallowing members who have already been in the group. 

## Usage and commands

The Python client will always display the number of users that has been added to the group. To join the queue, viewers can type **!join** in chat. The following commands can then be typed in the Python client to interact with the queue and the group:

- **add [number]**: Moves the specified number of users from the front of the queue to the group. 

- **whisper "[message]"**: Whispers a message to all users in the group from the streamer's Twitch account. If the message contains spaces, it must be in quotation marks ("").

- **remove [number]**: Removes the specified number of users from the front of the group. 