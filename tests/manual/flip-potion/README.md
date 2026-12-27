# Flip Potion strands a floating Tux Doll in the ceiling

The test room places a floating Tux Doll between two coins. The first
potion flips the room and brings all three collectibles within jumping
distance. On the affected build, the doll snaps back to its old height
inside the ice.

| Before the fix | After the fix |
| --- | --- |
| ![Doll in the ice ceiling above Tux](before.png) | ![Doll between the coins within jumping distance](after.png) |

Both screenshots show the SDL renderer at 800 × 608 after the first flip,
just before jumping.

## Reproduce

1. From the repository root, use `git switch --detach 7bd3a2854` to play
   the test room with the original game code.
2. Build and launch the room with a fresh profile.

   ```sh
   cmake -S . -B build
   cmake --build build --target supertux2
   build/supertux2 --userdir "$(mktemp -d)" --window --geometry 800x608 \
     --renderer sdl tests/manual/flip-potion/doll.stl
   ```

3. Press Space to start. Notice the doll between the two coins overhead.
4. Walk right into the red potion. Release Right as the room flips and
   wait for Tux to land.
5. Walk to the midpoint between the coins and press Space. The doll stays
   in the ceiling, out of reach.

## Check the fix

Return with `git switch fix/flip-potion-tux-doll` and repeat steps 2–5.
The doll should bob between the coins. Jumping into it should collect it.

For a second check, restart the room and walk under the doll without
jumping. Take the potion on the far right. The doll should return upright
between the coins near the top of the room.
