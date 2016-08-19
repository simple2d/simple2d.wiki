# New Features

- Exit event handler
- General event callback
 - Any event, called with SDL e, tell user to use their docs
- Add a CONTRIBUTING.md
  - [Example C/C++ style guide](http://www.edparrish.net/common/cppdoc.html)
- Add set window position
- Add set cursor position
- Show/hide cursor
- Add iOS support
- Add GLSL support
- Add drag/drop over window
- Add reading from clipboard
- Add ability to show message boxes
- Add controller support
  - User Story: As a user, I want to have support for common game controllers (like the XBox 360, USB SNES), so that games I make will be more interactive and awesome.
  - Tasks:
    - Implement `on controller: "" do; end`
    - Should support buttons, left, right, up, down.

# Improvements

- Make the window loop smarter: The window loop currently uses a fixed time step with synchronization. Change it to a fixed update time step with variable rendering (see [Game Programming Patterns](http://gameprogrammingpatterns.com/game-loop.html#how-do-you-control-gameplay-speed) for more info).
