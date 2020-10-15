# Configuration Usage
###### Here you can find examples of formating stuff in configuration.
<details>
 <summary> Navigation</summary>

**|** [`KillStreak`](#killstreak)
</details>

----
### KillStreak:
```yaml
killstreaks:
 # In this example, player will receive the killstreak if he has killed between 0 and 4 players.
 # No messages will be broadcasted.
 example-1a:
  start: 0 # Minimum kills of player to see this killstreak. (Must be 0 for the first one)
  end: 4 # Maximum kills of player to see this killstreak. (Should be lower than next killstreak's minimum)
  broadcast: false # Decides if messages in "broadcast-message" will be broadcasted.
  broadcast-message: # List of messages to be broadcasted.
   - "Message 1"
   - "Noone will ever see this! Haha!"
  title: ... # PLJRApi's Configuration
  sounds: ... # PLJRApi's Configuration
 
 # In this example, player will receive the killstreak if he has killed between 0 and 4 players.
 # Messages "Message 1" and "Noone will ever see this! Haha!" will be broadcasted to all players.
 # However, be sure to never use the same "start" and "end" in two killstreaks, as that will create unwanted issues.
 example-1b:
  start: 0
  end: 4
  broadcast: true
  broadcast-message:
   - "Message 1"
   - "Noone will ever see this! Haha!"
  title: ...
  sounds: ...
 
 # In this example, player will receive the killstreak if he had killed his 5th player.
 example-2:
  start: 5
  end: 5
  broadcast: true
  # For example purposes, let's assume the player's name is "9hx" and the player he has killed is "Bob"
  # In that case, broadcasted messages would look like this:
  # - "§c§lKillStreak!"
  # - "§e9hx §fkilled §eBob§f!"
  # - "§fNew player's killstreak is §e5§f!"
  broadcast-message:
   - "&c&lKillStreak!"
   - "&e%killer &fkilled &e%victim&f!"
   - "&fNew player's killstreak is &e%killstreak&f!"
  title: ...
  sounds: ...

 # In this example, player will receive the killstreak if he killed more than 5 players practically infinitely.
 example-3:
  start: 6
  end: 9999
  broadcast: false
  broadcast-message: {}
  title: ...
  sounds: ...