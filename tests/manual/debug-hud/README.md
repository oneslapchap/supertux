# FPS and player position overlap

## Steps to reproduce

1. Build SuperTux at commit `372379e60` to see the bug, or build the fixed
   branch to check the result. Run these commands from the repository root.

   ```sh
   cmake -S . -B build
   cmake --build build --target supertux2
   build/supertux2 --userdir "$(mktemp -d)" --window --geometry 960x600 \
     --renderer sdl --show-fps --show-pos data/levels/world1/welcome_antarctica.stl
   ```

2. Press Space to dismiss the “Welcome to Antarctica” title card.
3. Look at the top-right corner while Tux stands at the starting point.

| Before | After |
| --- | --- |
| ![Coordinates obscure the average and maximum FPS](before.png) | ![Coordinates appear below the FPS values](after.png) |

These captures show the same 180 × 64 region of the SDL game window.
The FPS values vary between runs.

## Pass criteria

- The FPS heading, FPS values and player coordinates occupy three distinct rows.
- Replace `--show-fps` with `--no-show-fps` and rerun. The coordinates should
  return to their original position.
- Run with `--show-fps --no-show-pos`. The two FPS rows should stay in place.
- Run with `--no-show-fps --no-show-pos`. Neither overlay should appear.
