Welcome to the Simple 2D wiki!

**Ideas for new features and enhancements:**

- Set music volume ([see implementation here](https://github.com/ruby2d/ruby2d/pull/123#issuecomment-429447337))
- Text width and height
- Implement `S2D_DrawSquare()` and `S2D_DrawRectangle()` for convenience
- Add WebAssembly support
- Add Metal and Vulkan rendering backend
- HiDPI support
- Add touch support for iOS devices
- Profile iOS/tvOS devices, check CPU performance
- Make the window loop smarter: The window loop currently uses a fixed time step with synchronization. Change it to a fixed update time step with variable rendering (see [Game Programming Patterns](http://gameprogrammingpatterns.com/game-loop.html#how-do-you-control-gameplay-speed) for more info).