Controllers, not to be confused with gamepads, are objects in the Cluster Framework that compartmentalize the framework's functions. Most of them are persistent and created at game start, but a few are created on the spot or localized entirely for Stages.

## ctrl_game
This controller deals with the more general systems of the framework, such as `game_debug`, `game_time`, and `game_speed`. It's also responsible for storing checkpoint and room data, as well as creating other controllers.

At Room End, `game_time` and `game_speed` are reset.

At Game End, `room_grid` is cleaned up.

## ctrl_config
This controller handles most data about game configuration. It initializes and houses the `config_map`, `keyboard_map`, and `gamepad_list`.

At Game End, all of the data structures are cleaned up.

## ctrl_save
Similar to above, this controller handles everything related to save data. It initializes and houses the game's internal save data, `save_index`, maximum save count, `character_list` and individual maps for each character skills. It's also responsible for drawing the autosave indicator.

Like above, all of its data structures are cleaned up on Game End.

## ctrl_screen
This controller manages the screen size and fullscreen. Upon creation, it sets the screen to some default values (480x270) before reading game configuration. Every End Step, it checks if there's a difference between the current window size and what matches the config. It's also responsible for updating `screen_full` every time the user presses F4.

## ctrl_audio
This controller manages audio across the framework. Upon creation, it loads in several pieces of audio by their directories. After loading them in, loop points are set in units of samples.

It also has a list of currently playing SFX, `sfx_list`. Sounds are automatically added to the list by calling `audio_play_sfx` or `audio_loop_sfx`, and are removed by the controller checking `sound_isplaying`. This is used to pause all currently playing SFX and play new sounds afterwards.

As with several other controllers, cleanup is done at End Game.