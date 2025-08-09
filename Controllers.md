Controllers, not to be confused with gamepads, are objects in the Cluster Framework that compartmentalize the framework's functions. Most of them are persistent and created at game start, but a few are created on the spot or localized entirely for stages.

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

At End Game, all audio is stopped and `sfx_list` is cleaned up.

## ctrl_input
This controller manages all aspects of user input. This includes keyboard input, gamepad input, and input queues used by the CPU player.

Much of the code is focused on gamepads, whether its making various layouts more uniform or make reading their inputs akin to Game Maker's keyboard support.

Within it's Create Event is Button Initialization, which maps the button IDs of XInput, DInput, and a Nintendo Pro Controller to layout arrays. The config file is actually storing the `PAD_*` macros rather than the exact button IDs so that they work across gamepads.

Every Step, there's a lot of code to properly read the D-Pad, triggers, and analog stick of each gamepad before updating the `input_user` array.

At Room End, everything related to input queues is cleaned up.

At Game End, `gamepad_list` is cleared. This is separate from the `gamepad_list` in `ctrl_config`.

## ctrl_text
This controller manages all aspects of text. It initializes fonts used across the framework and the entire text box system.

Text is added via `text_set_body` or `text_set_object`.

At Game End, all fonts are released.

## ctrl_animation
This controller is depreciated. Ignore it alongside all of its scripts:
* `animation_get`
* `animation_set`
* `animation_init_sonic`
* `animation_init_miles`
* `animation_init_classic`

## ctrl_debug
This controller manages debug inputs and displays. Draws hitboxes for the player and props, player information, and enemy paths.

Debug mode controls:
* `INP_ALT` + `INP_SELECT` - Toggle debug mode
* F1 - Toggle player information
* F2 - Toggle `room_speed` between 60fps and 30fps
* F5 - Write save data (only if `save_index` is not -1)
* F6 - Read save data (defaults to slot 0)
* Page Up - Decrease `info_index`
* Page Down - Increase `info_index`
* Numberpad 2 - Sets player `gravity_direction` to 0
* Numberpad 4 - Sets player `gravity_direction` to 270
* Numberpad 6 - Sets player `gravity_direction` to 90
* Numberpad 8 - Sets player `gravity_direction` to 180
* 1 - Toggle shields
* 2 - Toggle invincibility
* 3 - Toggle speed shoes

## ctrl_transition
This controller is a special case as it's created when needed, rather than being a persistent object. It manages transitioning between rooms and creating the needed objects at room start.

There are 4 types of transitions: Fade, Menu, Title Card, and Retry. All of them are broken down into states, though some of them overlap like in their usage of `curtain_y`.

## ctrl_fade
Like `ctrl_transition`, this controller is created when needed. It's a simple fade object used across the framework.

# Stage Controllers
As the name implies, stage controllers are all within the scope of playable stages. As such, they are only ever created by `obj_player_spawn` or `ctrl_stage`.

## ctrl_stage
This controller manages the general aspects of gameplay, such as pausing, culling objects, and keeping track of players, rings, score, and time.

Every Step End, children of `par_culled` are deactivated before activating a region around the camera. If an `obj_player` is not in view, it also activates a region around itself.

At Game End, `player_list` is cleaned up.

## ctrl_camera
This controller manages the camera in gameplay. Upon creation, it focuses on the first player object.

## ctrl_hud
This controller manages drawing the HUD. This includes the item icons shown after receiving an item and the status element on the top right of the screen. Has support for `spr_hud_boss` that's not ever used.

At Room End, this controller is destroyed which then cleans up `item_grid`.