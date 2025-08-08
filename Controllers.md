Controllers, not to be confused with gamepads, are objects in the Cluster Framework that compartmentalize the framework's functions. Most of them are persistent and created at game start, but a few are created on the spot or localized entirely for Stages.

## Game
`ctrl_game` is focuses on the more general aspects of the framework. This includes dealing with `game_debug`, `game_time`, `game_speed`, checkpoint information and room data. It also deals with the creation of the other persistent controllers.

## Config
`ctrl_config` focuses the data related to game configuration. This includes setting `config_directory`, initializing `config_map`, setting up keyboard and gamepad controls, and reading the config file.

## Save
Similar to `ctrl_config`, `ctrl_save` focuses on the data related to save data. This includes setting `save_directory`, `save_encryption`, `save_index`, `save_count`, as well as initializing the game's current save memory, drawing the autosave indicator. It also increments the save's play time.

## Screen
`ctrl_screen` focuses on the data related to the window size. It sets the default width and height of the window, before reading from the game's config memory. Every End Step, it checks if there's a difference between the current screen dimensions compared to the settings. Also makes sure that the fullscreen setting is accurate.

## Audio
`ctrl_audio` focuses on the framework's audio. It loads every audio directory and sets the loop point for the audio that has them. It also manages audio priority, the currently playing sound list, and fading out.