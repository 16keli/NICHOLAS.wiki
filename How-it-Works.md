# So how does it work?
Funny you ask that. I don't even know that well. Well, maybe I do.

The general program flow starts at the LaunchWrapper. At the moment, it is incomplete and only supports launching of unpackaged games, though support for packaged (.jar form) games is planned. By passing along a LaunchConfig instance, the LaunchWrapper knows what classes are associated and how to initialize them. From there, the game instance is created, followed by the Engine.

The creation of the Engine also involves reading from a Configuration file. Any necessary parameters that may have to be modified are stored within this file, though at the moment no safety measures exist for when the file is errored and needs to be restored.

From there, it is up to the user to launch what they will: the Client in Windowed or Fullscreen mode, or the dedicated Server. Control goes from the main thread to the thread(s) controlling the Client and/or Server. Those threads operate in a tick-based system to keep track of time.