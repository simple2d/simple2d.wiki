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

# Improvements

- Make the window loop smarter: The window loop currently uses a fixed time step with synchronization. Change it to a fixed update time step with variable rendering (see [Game Programming Patterns](http://gameprogrammingpatterns.com/game-loop.html#how-do-you-control-gameplay-speed) for more info).
