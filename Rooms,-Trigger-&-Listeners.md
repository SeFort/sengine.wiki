### Rooms
Each trigger and listener must be linked to its own room; if there is no room, the trigger or listener will not work.

### Triggers
Triggers either send a signal to Flags or perform their action.
So, I think it's worth figuring out what each trigger does and what each of their attributes are.
- Map trigger - a trigger that reacts to a player or entity in its area of effect; all triggers work on this principle. This trigger sends a signal to the flag attached to it.
- Enemy trigger - the same as the first trigger, except it reacts to hostile mobs.
- Checkpoint trigger - I think this one is self-explanatory.
- Map Abyss - reacts to the player, teleports them to the trigger location, and deals damage.
- Damage trigger - deals damage.
- Title trigger - displays text in the title or subtitle.
- Map music trigger - plays music
- Function trigger - activates a specific function on behalf of the server or player
- Redstone receiver - essentially a trigger, sends a signal to the flag when it receives a redstone signal

### Listeners
Listen to the flag attached to them, used only in conjunction with Map triggers or Enemy triggers.
Useful when you need to trigger multiple events simultaneously.
- Title Listener
- Map Music Listener
- Function Listener
- Redstone Listener - sends a redstone signal of a certain strength
- Door Listener - replaces the selected closed state block and, if true, replaces it with an active state block
- Spawner Listener - summons enemies to its area
- Light Listener - activates a light source of a certain strength
- Explosion Listener - activates a bang. Does not explode blocks. 