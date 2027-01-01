# Cobblemon: Raid Den Plus Events

This is where Cobblemon: Raid Den Plus gets its in-game Raid events from. If you clicked "this site" in the mod's popup, this is it.

# What Gets Downloaded

Only one file ever gets downloaded, which is [events.json](events.json). It tells the mod which event is on, when it starts and ends, how often its raids should appear, and what the message in game says.

- **Bosses:** Every event boss already comes with the mod. The file can only turn them on for a certain amount of time, it can't add anything new.
- **Checks:** If there's anything in the file that doesn't belong, the mod won't use any of it.
- **Your Info:** The mod doesn't send anything about you or your world.
- **When:** The file is downloaded when you open a world, and again every 3 hours while it's open. If you're playing on someone else's world or server, only they download it.

# Turning Events On Or Off

The mod will ask if you want events on the title screen. You won't download anything unless you opt in.

If you change your mind, set `raidEvents` to `"yes"` or `"no"` in `config/raid_den_plus.json`. You don't need to restart your game.

Dedicated servers don't get the popup, so you'll need to set it to `"yes"` yourself.

# Current Event

When an event is on, you'll see it on the home page of the [wiki](https://pikaahhh.github.io/pikas-minecraft-mods-wiki/). Events start and end based on the clock of whoever is hosting the world.
