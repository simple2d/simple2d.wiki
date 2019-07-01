# Up next

- Add mouse position (`e.x`, `e.y`) to README
- Implement `SDL_GetBasePath`
- Complete/merge OpenGL 3.3 batch rendering
- OpenGL ES batch rendering
- Flip images and sprites
- Add section in README about updating Simple 2D and its dependencies (e.g. `simple2d.sh` SDL versions)
- Implement `S2D_GL_DrawTexture()` and better separate S2D and GL concerns
- Implement `S2D_DrawSquare()` and `S2D_DrawRectangle()`, for convenience; possible function signatures:
  ```c
  S2D_DrawRectangle(x, y, w, h, 
                    r1, g1, b1, a1,
                    r2, g2, b2, a2,
                    r3, g3, b3, a3,
                    r4, g4, b4, a4);

  S2D_DrawSquare(x, y, s,
                 r1, g1, b1, a1,
                 r2, g2, b2, a2,
                 r3, g3, b3, a3,
                 r4, g4, b4, a4);
  ```
- Media anchor points (e.g. `img->anchor = S2D_Center`)
- Change `frames` to `ticks` (if `frames` is being used, add another variable for ticks)
- Viewport movement to support a screen shake

# Ideas

- Add Metal renderer
- Set sound volume
- Text width and height (has this already been implemented? not in README)
- Update SDL Homebrew formulas, submit PRs (Try using `brew bump-formula-pr`)
- Add WebAssembly support
- HiDPI support
- Add touch support for iOS devices
- Profile iOS/tvOS devices, check CPU performance (OpenGL ES batch rendering or Metal will probably help)
- Make the window loop smarter: The window loop currently uses a fixed time step with synchronization. Change it to a fixed update time step with variable rendering (see [Game Programming Patterns](http://gameprogrammingpatterns.com/game-loop.html#how-do-you-control-gameplay-speed) for more info).
- See if draw functions can be polymorphic via `va_args`; function signatures could be for example:
  ```c
  S2D_DrawTriangle(x1, y1,
                   x2, y2,
                   x3, y3,
                   r, g, b, a);
  S2D_DrawTriangle(x1, y1, r1, g1, b1, a1,
                   x2, y2, r2, g2, b2, a2,
                   x3, y3, r3, g3, b3, a3);

  S2D_DrawQuad(x1, y1,
               x2, y2,
               x3, y3,
               x4, y4,
               r, g, b, a);
  S2D_DrawQuad(x1, y1, r1, g1, b1, a1,
               x2, y2, r2, g2, b2, a2,
               x3, y3, r3, g3, b3, a3,
               x4, y4, r4, g4, b4, a4);
  ```

# Possible issues

- C11 error with C++
  ```
  $ simple2d build test.cpp
  error: invalid argument '-std=c11' not allowed with 'C++'
  ```
- Update simctl? [See this.](https://twitter.com/ahmed_sulajman/status/1120732355193384965)