Currently, there are 2 memory leak fixes in the mod.

1) The target and crosshair don't get released when going to the main menu, this in term actually causes the entire world to stay loaded.

2) Sponge powered creates a list that is never used once the mixins are first initialized. This list can be very very large and grows with the amount of mods loaded

Next version has 4 (2 new ones)

1) Custom Payload packet's buffer leaks all the time.

2) TextureUtil allocates memory for the buffer, although when an exception happens memory is leaked.