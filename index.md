# Auspicious Lua API Documentation

> **Engine:** sol2 (LuaJIT)
> **Script Location:** `Counter-Strike Global Offensive/auspicious/scripts/`
> **Config Location:** `Counter-Strike Global Offensive/auspicious/scripts/cfg/`

---

## Table of Contents

- [Quick Start](#quick-start)
- [Global Functions](#global-functions)
- [Enumerations](#enumerations)
- [Namespaces](#namespaces)
  - [client](#client)
  - [globals](#globals)
  - [common](#common)
  - [cvar](#cvar)
  - [files](#files)
  - [json](#json)
  - [render](#render)
  - [utils](#utils)
  - [network](#network)
  - [ui](#ui)
  - [entity](#entity)
  - [rage](#rage)
  - [materials](#materials)
  - [panorama](#panorama)
  - [mem](#mem)
  - [keybinds](#keybinds)
- [Types](#types)
  - [vector](#vector)
  - [qangle](#qangle)
  - [color](#color)
- [Structs](#structs)
  - [UserCmd](#usercmd)
  - [AntiAimContext](#antiaimcontext)
  - [AimShot](#aimshot)
  - [VoiceMessage](#voicemessage)
  - [LagRecord](#lagrecord)
  - [Animstate](#animstate)
  - [AnimationLayer](#animationlayer)
  - [PlayerInfo](#playerinfo)
  - [trace](#trace)
  - [FireBulletData](#firebulletdata)
  - [Image](#image)
  - [NetChannel](#netchannel)
  - [ConVar](#convar-type)
  - [Material](#material-type)
  - [Widget](#widget)
  - [MenuGroup](#menugroup)

---

## Quick Start

### Setting Up

1. Navigate to your `Counter-Strike Global Offensive/auspicious/scripts/` folder.
2. Create a new `.lua` file (e.g., `my_script.lua`).
3. In-game, open the **Config** tab and click **Refresh** to update the script list.
4. Select your script and click **Load**.

### Available Libraries

| Library  | Description                        |
|----------|------------------------------------|
| `ffi`    | Foreign Function Interface (LuaJIT)|
| `math`   | Standard math operations           |
| `bit`    | Bitwise operations                 |
| `os`     | Operating system facilities        |
| `string` | String manipulation                |
| `table`  | Table manipulation                 |
| `debug`  | Debug facilities                   |
| `jit`    | LuaJIT control                     |
| `bit32`  | 32-bit bitwise operations          |

### Important Notes

- All loaded scripts are **reloaded** when you click Refresh.
- Scripts can create UI elements in any part of the menu.
- Most errors are displayed in the game console, but some errors (especially with `ffi` and raw memory) can crash the game.
- Most usertypes implement `__tostring`, so `print(obj)` works on most objects.

---

## Global Functions

### print

Prints a message to the game console with the `[Auspicious]` tag.

```lua
print(msg)
```

| Argument | Type     | Description              |
|----------|----------|--------------------------|
| `msg`    | `any`    | The message to print. Automatically converted via `tostring`. |

---

### print_raw

Prints a colored message to the game console **without** the `[Auspicious]` tag.

You can change text color inline using the `\a` escape followed by a 6-character HEX color code. Special values: `\aACCENT` for the cheat's accent color, `\a_MAIN_` for the default console color.

```lua
print_raw(msg [, color])
```

| Argument | Type     | Description                          |
|----------|----------|--------------------------------------|
| `msg`    | `string` | The message to print.                |
| `color`  | `color?` | Optional. Default text color.        |

---

### error

Prints an error message to the game console.

```lua
error(msg)
```

| Argument | Type     | Description            |
|----------|----------|------------------------|
| `msg`    | `string` | The error message.     |

---

### safe_call

Calls a function and prints an error message to the console if it throws.

```lua
safe_call(func)
```

| Argument | Type       | Description                  |
|----------|------------|------------------------------|
| `func`   | `function` | The function to call safely. |

---

### to_ticks

Converts a time value (in seconds) to a tick count.

```lua
local ticks = to_ticks(time)
```

| Argument | Type     | Description          |
|----------|----------|----------------------|
| `time`   | `number` | Time in seconds.     |

**Returns:** `number`   The equivalent tick count.

---

### to_time

Converts a tick count to a time value (in seconds).

```lua
local time = to_time(ticks)
```

| Argument | Type     | Description      |
|----------|----------|------------------|
| `ticks`  | `number` | Tick count.      |

**Returns:** `number`   The equivalent time in seconds.

---

## Enumerations

### Damage Groups

Used by the [`aim_shot`](#aim_shot) and [`aim_ack`](#aim_ack) callbacks.

```lua
local e_damagegroup = {
    head    = 0,
    chest   = 1,
    stomach = 2,
    arm     = 3,
    leg     = 4
}
```

---

### Widget Types

Returned by [`widget:type()`](#widget).

```lua
local e_widget_type = {
    checkbox    = 0,
    slider_int  = 1,
    slider_float = 2,
    keybind     = 3,
    label       = 4,
    color_picker = 5,
    combo       = 6,
    multi_combo = 7,
    button      = 8,
    input       = 9,
    any         = 10
}
```

---

### Animation Layers

Indexes for use with `player:get_animlayers()`.

```lua
local e_animlayer = {
    aim_matrix              = 0,
    weapon_action           = 1,
    weapon_action_recrouch  = 2,
    adjust                  = 3,
    movement_jump_or_fall   = 4,
    movement_land_or_climb  = 5,
    movement_move           = 6,
    movement_strafechange   = 7,
    whole_body              = 8,
    flashed                 = 9,
    flinch                  = 10,
    alive_loop              = 11,
    lean                    = 12
}
```

---

### Pose Parameters

Indexes for use with `player.m_flPoseParameter`.

```lua
local e_pose_param = {
    strafe_yaw            = 0,
    stand                 = 1,
    lean_yaw              = 2,
    speed                 = 3,
    ladder_yaw            = 4,
    ladder_speed          = 5,
    jump_fall             = 6,
    move_yaw              = 7,
    move_blend_crouch     = 8,
    move_blend_walk       = 9,
    move_blend_run        = 10,
    body_yaw              = 11,
    body_pitch            = 12,
    aim_blend_stand_idle  = 13,
    aim_blend_stand_walk  = 14,
    aim_blend_stand_run   = 15,
    aim_blend_crouch_idle = 16,
    aim_blend_crouch_walk = 17,
    death_yaw             = 18
}
```

---

### Frame Stages

Passed as an argument to the [`frame_stage`](#frame_stage) callback.

```lua
local e_frame_stage = {
    FRAME_START                          = 0,
    FRAME_NET_UPDATE_START               = 1,
    FRAME_NET_UPDATE_POSTDATAUPDATE_START = 3,
    FRAME_NET_UPDATE_POSTDATAUPDATE_END  = 4,
    FRAME_NET_UPDATE_END                 = 5,
    FRAME_RENDER_START                   = 6,
    FRAME_RENDER_END                     = 7
}
```

---

### Draw Types (Vertex Primitives)

Used with [`render.vertex`](#vertex-rendering).

```lua
local e_draw_type = {
    pointlist     = 1,
    linelist      = 2,
    linestrip     = 3,
    trianglelist  = 4,
    trianglestrip = 5,
    trianglefan   = 6
}
```

---

## Namespaces

---

## client

Provides callback registration and script lifecycle control.

### client.add_callback

Registers a callback function for a named event.

```lua
client.add_callback(event_name, callback)
```

| Argument      | Type       | Description                             |
|---------------|------------|-----------------------------------------|
| `event_name`  | `string`   | The event to listen for. See [Events](#events). |
| `callback`    | `function` | The function to call when the event fires. |

---

### client.reload_script

Reloads the currently running script.

```lua
client.reload_script()
```

---

### client.unload_script

Unloads the currently running script.

```lua
client.unload_script()
```

---

### Events

#### render

Fired every frame. Most [`render`](#render) namespace functions may only be called inside this callback.

```lua
client.add_callback("render", function()
    render.text(1, vector(100, 100), color(255, 255, 255), "d", "Hello World")
end)
```

---

#### createmove

Fired once per tick. A [`UserCmd`](#usercmd) is passed as the first argument. This is called **before** cheat functions process the tick.

**Guarantees:** `globals.is_in_game == true`, `globals.is_connected == true`, `entity.get_local_player() ~= nil`.

```lua
client.add_callback("createmove", function(cmd)
    cmd.override_defensive = true -- force defensive every tick
end)
```

---

#### antiaim

Fired after [`createmove`](#createmove). An [`AntiAimContext`](#antiaimcontext) is passed as the first argument. The defensive exploit state is known at this point.

**Guarantees:** `entity.get_local_player() ~= nil`.

```lua
client.add_callback("antiaim", function(ctx)
    ctx:yaw(180)
    ctx:desync_side(-1)
end)
```

---

#### level_init

Fired after the client has fully connected to the server (`SIGNONSTATE_FULL`).

```lua
client.add_callback("level_init", function()
    print("Connected to server!")
end)
```

---

#### aim_shot

Fired when the aimbot fires a shot. An [`AimShot`](#aimshot) struct is passed. Some fields are only populated after acknowledgment (see [`aim_ack`](#aim_ack)).

---

#### aim_ack

Fired when an aimbot shot is acknowledged by the server. An [`AimShot`](#aimshot) struct is passed with all fields populated.

---

#### frame_stage

Fired on every frame stage change. The frame stage number is passed as an argument. See [Frame Stages](#frame-stages).

```lua
client.add_callback("frame_stage", function(stage)
    if stage == 6 then -- FRAME_RENDER_START
        -- ...
    end
end)
```

---

#### game_events

Fired on game events. A game event object is passed as the argument. See the [AlliedMods wiki](https://wiki.alliedmods.net/Counter-Strike:_Global_Offensive_Events) for a full list of events.

| Method / Field | Type              | Description                               |
|----------------|-------------------|-------------------------------------------|
| `get_name()`   | `function?string` | Returns the event name.                   |
| `event[key]`   | `any`             | Access any event field by name via `__index`. |

```lua
client.add_callback("game_events", function(event)
    if event:get_name() == "player_death" then
        print("Player killed: userid " .. event.userid)
    end
end)
```

---

#### voice_message

Fired when a voice message is received. A [`VoiceMessage`](#voicemessage) struct is passed.

---

#### pre_anim_update

Fired **before** the local player's animation update. You can modify the animstate here. The local `player` entity is passed as an argument.

**Guarantees:** Local player and animstate are not `nil`.

```lua
client.add_callback("pre_anim_update", function(local_player)
    local animstate = local_player:get_animstate()
    if bit.band(local_player.m_fFlags, 0x1) ~= 0 then
        animstate.duration_in_air = 2 -- static legs in air
    end
end)
```

---

#### post_anim_update

Fired **after** the local player's animation update and **before** bone setup. You can modify pose parameters and animation layers here.

**Guarantees:** Local player is not `nil`.

```lua
client.add_callback("post_anim_update", function(local_player)
    local animlayers = local_player:get_animlayers()
    animlayers[6].weight = 0 -- remove move animation (e_animlayer.movement_move)
    local_player.m_flPoseParameter[0] = 0 -- backward legs (e_pose_param.strafe_yaw)
end)
```

---

#### draw_chams

Fired when chams are being drawn. You can render custom (even layered) chams here.

| Return Value | Behavior                                         |
|--------------|--------------------------------------------------|
| `nil`        | Allow the cheat to render its default chams.     |
| `1`          | Block the game from rendering the original model.|
| `0`          | Render the original model as-is.                 |

---

#### console_input

Fired when the user types a command in the console. The command string is passed as the argument.

```lua
client.add_callback("console_input", function(cmd)
    if cmd == "hello" then
        print("World!")
    end
end)
```

---

#### local_alpha

Fired to control local player alpha. Arguments depend on the cheat implementation.

---

#### unload

Fired just before the script is unloaded. Use this to save data and clean up.

```lua
client.add_callback("unload", function()
    print("Script unloaded, saving data...")
end)
```

---

## globals

All properties in the `globals` table are **read-only**.

| Property                   | Type      | Description                                                                 |
|----------------------------|-----------|-----------------------------------------------------------------------------|
| `curtime`                  | `number`  | Server time in seconds. In lobby, time since game start/disconnect.         |
| `realtime`                 | `number`  | Time since the game executable started, in seconds.                         |
| `frametime`                | `number`  | Duration of the last game frame, in seconds.                                |
| `framecount`               | `number`  | Total number of rendered frames.                                            |
| `tickcount`                | `number`  | Number of simulation ticks elapsed.                                         |
| `tickinterval`             | `number`  | Duration of one tick in seconds. `tickrate = 1 / globals.tickinterval`.     |
| `max_players`              | `number`  | Maximum number of players allowed on the server.                            |
| `is_connected`             | `boolean` | `true` if the client is connected. Does not guarantee in-game status.       |
| `is_in_game`               | `boolean` | `true` if the player is connected and actively in a game.                   |
| `choked_commands`          | `number`  | Number of choked (unsent) commands.                                         |
| `commandack`               | `number`  | Current command acknowledged by the server.                                 |
| `commandack_prev`          | `number`  | Previous command acknowledged by the server.                                |
| `last_outgoing_command`    | `number`  | Sequence number of the last command sent by the client.                     |
| `server_tick`              | `number`  | Last tick received from the server.                                         |
| `client_tick`              | `number`  | Current client tick.                                                        |
| `delta_tick`               | `number`  | Last received snapshot tick from the server.                                |
| `clock_offset`             | `number`  | Current clock drift offset.                                                 |
| `fake_duck`                | `boolean` | `true` if the cheat is currently fake-ducking.                              |
| `slowwalking`              | `boolean` | `true` if the cheat is currently slow-walking.                              |
| `is_peeking`               | `boolean` | `true` if the local player is currently peeking.                            |
| `revolver_ready`           | `boolean` | `true` if the revolver is ready to fire.                                    |
| `corrected_tickbase`       | `number`  | The corrected tickbase value after exploit adjustments.                     |
| `tickbase_shift`           | `number`  | Number of ticks the tickbase has been shifted.                              |
| `breaking_lag_compensation`| `boolean` | `true` if the local player is breaking lag compensation.                    |
| `send_packet`              | `boolean` | `true` if this tick's packet will be sent to the server.                    |
| `in_create_move`           | `boolean` | `true` if currently inside the CreateMove hook.                             |
| `velocity_modifier`        | `number`  | Current velocity modifier (e.g., after being tagged by a weapon).           |

---

## common

General utility functions.

### common.get_map_name

Returns the full map path/name.

```lua
local name = common.get_map_name()
```

**Returns:** `string`

---

### common.get_map_shortname

Returns the short map name (e.g., `de_dust2`).

```lua
local name = common.get_map_shortname()
```

**Returns:** `string`

---

### common.get_local_time

Returns the system local time as a table.

```lua
local t = common.get_local_time()
print(t.hour .. ":" .. t.minute)
```

**Returns:** `table` with fields:

| Field          | Type     |
|----------------|----------|
| `year`         | `number` |
| `month`        | `number` |
| `day`          | `number` |
| `day_of_week`  | `number` |
| `hour`         | `number` |
| `minute`       | `number` |
| `second`       | `number` |
| `millisecond`  | `number` |

---

### common.get_unix_time

Returns the current Unix timestamp.

```lua
local ts = common.get_unix_time()
```

**Returns:** `number`

---

### common.is_recording_voice

Returns `true` if the local player is currently speaking in voice chat.

```lua
local speaking = common.is_recording_voice()
```

**Returns:** `boolean`

---

## cvar

Access and modify console variables (ConVars).

### Finding a ConVar

```lua
-- All three forms are equivalent:
local cv = cvar.sv_cheats
local cv = cvar["sv_cheats"]
local cv = cvar:find("sv_cheats")
```

> **Performance Tip:** Cache the ConVar reference outside of callbacks. Do not call `cvar.find` every tick.

**Returns:** [`ConVar`](#convar-type) or `nil` if not found.

See [ConVar type](#convar-type) for available methods and properties.

---

## files

File I/O operations.

### files.read

Reads the entire contents of a file.

```lua
local content = files.read(path)
```

| Argument | Type     | Description        |
|----------|----------|--------------------|
| `path`   | `string` | Path to the file.  |

**Returns:** `string`   File contents, or `""` if the file does not exist.

---

### files.write

Writes data to a file (binary mode). Creates the file if it doesn't exist; overwrites if it does.

```lua
files.write(path, data)
```

| Argument | Type     | Description             |
|----------|----------|-------------------------|
| `path`   | `string` | Path to the file.       |
| `data`   | `string` | Data to write.          |

---

### files.create_folder

Creates a directory if it doesn't already exist.

```lua
files.create_folder(path)
```

| Argument | Type     | Description                |
|----------|----------|----------------------------|
| `path`   | `string` | Path of the directory.     |

---

### files.exists

Returns `true` if the path exists on disk.

```lua
local found = files.exists(path)
```

| Argument | Type     | Description        |
|----------|----------|--------------------|
| `path`   | `string` | Path to check.     |

**Returns:** `boolean`

---

## json

JSON serialization and deserialization.

### json.stringify

Converts a Lua table into a JSON string.

```lua
local str = json.stringify(data)
```

| Argument | Type    | Description          |
|----------|---------|----------------------|
| `data`   | `table` | The table to encode. |

**Returns:** `string`

---

### json.parse

Parses a JSON string into a Lua table.

```lua
local tbl = json.parse(data)
```

| Argument | Type     | Description             |
|----------|----------|-------------------------|
| `data`   | `string` | The JSON string to parse. |

**Returns:** `table`

---

## render

Drawing functions. Most of these may **only** be called inside the [`render`](#render-1) callback.

### render.screen_size

Returns the screen resolution.

```lua
local size = render.screen_size()
-- size.x = width, size.y = height
```

**Returns:** `vector`

---

### render.camera_angles

Gets or sets the camera view angles.

```lua
local angles = render.camera_angles()         -- get
render.camera_angles(qangle(0, 90, 0))        -- set
```

| Argument  | Type      | Description                        |
|-----------|-----------|------------------------------------|
| `angles`  | `qangle?` | Optional. If provided, sets angles.|

**Returns:** `qangle`   The current (or previous) camera angles.

---

### render.camera_position

Returns the current camera position in world space.

```lua
local pos = render.camera_position()
```

**Returns:** `vector`

---

### render.world_to_screen

Transforms a 3D world coordinate to a 2D screen coordinate.

```lua
local screen = render.world_to_screen(world_pos)
```

| Argument    | Type     | Description                  |
|-------------|----------|------------------------------|
| `world_pos` | `vector` | The 3D world position.       |

**Returns:** `vector`   2D screen position (x, y), or `nil` if off-screen.

---

### render.add_font

Loads a font from a memory buffer so it can be used with [`render.load_font`](#renderload_font) even if not installed on the system.

```lua
render.add_font(buffer)
```

| Argument | Type     | Description                     |
|----------|----------|---------------------------------|
| `buffer` | `string` | Raw font file contents in memory.|

---

### render.load_font

Creates a font object for use with [`render.text`](#rendertext) and [`render.measure_text`](#rendermeasure_text). Only needs to be called once; cache the result.

```lua
local my_font = render.load_font(name, size, flags)
```

| Argument | Type     | Description                                                    |
|----------|----------|----------------------------------------------------------------|
| `name`   | `string` | Font family name (e.g., `"Verdana"`).                          |
| `size`   | `number` | Font size in points.                                           |
| `flags`  | `string?`| Optional. `"a"` for anti-aliasing, `"b"` for bold, `"ab"` for both. |

**Returns:** `Font`

---

### render.load_image

Loads an image texture from a raw memory buffer.

```lua
local img = render.load_image(buffer, size)
```

| Argument | Type     | Description                            |
|----------|----------|----------------------------------------|
| `buffer` | `string` | Raw image file contents.               |
| `size`   | `vector` | Image dimensions in pixels (x=width, y=height). |

**Returns:** [`Image`](#image)

---

### render.get_weapon_icon

Returns the weapon icon for a given item definition index.

```lua
local icon = render.get_weapon_icon(weapon_index)
```

| Argument       | Type     | Description                  |
|----------------|----------|------------------------------|
| `weapon_index` | `number` | Weapon item definition index.|

**Returns:** [`Image`](#image)

---

### render.measure_text

Calculates the pixel dimensions of rendered text.

```lua
local size = render.measure_text(font, text)
-- size.x = width, size.y = height
```

| Argument | Type          | Description                                                                                   |
|----------|---------------|-----------------------------------------------------------------------------------------------|
| `font`   | `Font\|number`| A `Font` object, or a built-in ID: `1`=Verdana, `2`=Small Font, `3`=Verdana Bold, `4`=Calibri Bold. |
| `text`   | `string`      | The text to measure.                                                                          |

**Returns:** `vector`

---

### render.text

Draws text on screen.

```lua
render.text(font, position, color, flags, text)
```

| Argument   | Type          | Description                                                                                   |
|------------|---------------|-----------------------------------------------------------------------------------------------|
| `font`     | `Font\|number`| A `Font` object, or a built-in ID: `1`=Verdana, `2`=Small, `3`=Verdana Bold, `4`=Calibri Bold.|
| `position` | `vector`      | Screen position (x, y).                                                                       |
| `color`    | `color`       | Text color.                                                                                   |
| `flags`    | `string`      | Render flags: `"c"` = centered, `"o"` = outlined, `"d"` = drop shadow. Combine freely.       |
| `text`     | `string`      | The text to draw.                                                                             |

---

### render.line

Draws a line between two points.

```lua
render.line(start, end_pos, col)
```

| Argument   | Type     | Description        |
|------------|----------|--------------------|
| `start`    | `vector` | Start point (x,y). |
| `end_pos`  | `vector` | End point (x,y).   |
| `col`      | `color`  | Line color.        |

---

### render.poly

Draws a filled polygon.

```lua
render.poly(col, point1, point2, point3, ...)
```

| Argument  | Type     | Description                           |
|-----------|----------|---------------------------------------|
| `col`     | `color`  | Fill color.                           |
| `points`  | `vector` | Variadic list of vertex positions.    |

---

### render.poly_line

Draws a polygon outline.

```lua
render.poly_line(col, point1, point2, point3, ...)
```

| Argument  | Type     | Description                           |
|-----------|----------|---------------------------------------|
| `col`     | `color`  | Line color.                           |
| `points`  | `vector` | Variadic list of vertex positions.    |

---

### render.rect

Draws a filled rectangle.

```lua
render.rect(pos1, pos2, col [, rounding])
```

| Argument   | Type      | Description                     |
|------------|-----------|---------------------------------|
| `pos1`     | `vector`  | Top-left corner.                |
| `pos2`     | `vector`  | Bottom-right corner.            |
| `col`      | `color`   | Fill color.                     |
| `rounding` | `number?` | Optional corner rounding radius.|

---

### render.rect_outline

Draws a rectangle outline.

```lua
render.rect_outline(pos1, pos2, col [, rounding])
```

| Argument   | Type      | Description                     |
|------------|-----------|---------------------------------|
| `pos1`     | `vector`  | Top-left corner.                |
| `pos2`     | `vector`  | Bottom-right corner.            |
| `col`      | `color`   | Outline color.                  |
| `rounding` | `number?` | Optional corner rounding radius.|

---

### render.gradient

Draws a rectangle with per-corner color gradient.

```lua
render.gradient(pos1, pos2, top_left, top_right, bottom_left, bottom_right)
```

| Argument       | Type     | Description               |
|----------------|----------|---------------------------|
| `pos1`         | `vector` | Top-left corner.          |
| `pos2`         | `vector` | Bottom-right corner.      |
| `top_left`     | `color`  | Color at top-left.        |
| `top_right`    | `color`  | Color at top-right.       |
| `bottom_left`  | `color`  | Color at bottom-left.     |
| `bottom_right` | `color`  | Color at bottom-right.    |

---

### render.circle

Draws a filled circle.

```lua
render.circle(center, col, radius)
```

| Argument | Type     | Description      |
|----------|----------|------------------|
| `center` | `vector` | Center position. |
| `col`    | `color`  | Fill color.      |
| `radius` | `number` | Circle radius.   |

---

### render.circle_outline

Draws a circle outline.

```lua
render.circle_outline(center, col, radius [, start_deg, pct, thickness])
```

| Argument    | Type      | Description                                    |
|-------------|-----------|------------------------------------------------|
| `center`    | `vector`  | Center position.                               |
| `col`       | `color`   | Outline color.                                 |
| `radius`    | `number`  | Circle radius.                                 |
| `start_deg` | `number?` | Optional. Starting angle in degrees.           |
| `pct`       | `number?` | Optional. Fraction of circle to draw (0 1).    |
| `thickness` | `number?` | Optional. Line thickness.                      |

---

### render.circle_gradient

Draws a gradient circle (radial gradient from inner to outer color).

```lua
render.circle_gradient(center, col_outer, col_inner, radius)
```

| Argument    | Type     | Description          |
|-------------|----------|----------------------|
| `center`    | `vector` | Center position.     |
| `col_outer` | `color`  | Outer edge color.    |
| `col_inner` | `color`  | Center color.        |
| `radius`    | `number` | Circle radius.       |

---

### render.circle_3d

Draws a filled circle in 3D world space.

```lua
render.circle_3d(center, col, radius)
```

| Argument | Type     | Description              |
|----------|----------|--------------------------|
| `center` | `vector` | 3D world center position.|
| `col`    | `color`  | Fill color.              |
| `radius` | `number` | Circle radius.           |

---

### render.circle_3d_outline

Draws a circle outline in 3D world space.

```lua
render.circle_3d_outline(center, col, radius)
```

| Argument | Type     | Description              |
|----------|----------|--------------------------|
| `center` | `vector` | 3D world center position.|
| `col`    | `color`  | Outline color.           |
| `radius` | `number` | Circle radius.           |

---

### render.texture

Draws an image texture on screen.

```lua
render.texture(image, pos [, col])
```

| Argument | Type     | Description                               |
|----------|----------|-------------------------------------------|
| `image`  | `Image`  | The image to draw.                        |
| `pos`    | `vector` | Top-left position.                        |
| `col`    | `color?` | Optional. Color modulation (default white).|

---

### render.vertex {#vertex-rendering}

Low-level vertex rendering. Supports custom gradients and primitive types.

```lua
render.vertex(draw_type, vert1, vert2, vert3, ...)
```

| Argument    | Type     | Description                                                    |
|-------------|----------|----------------------------------------------------------------|
| `draw_type` | `number` | Primitive type. See [Draw Types](#draw-types-vertex-primitives).|
| `verts`     | `vertex` | Variadic list of `vertex(position, color)` pairs.              |

**Example:**

```lua
client.add_callback("render", function()
    render.vertex(4, -- trianglelist
        vertex(vector(150, 100), color(255, 0, 0)),
        vertex(vector(100, 150), color(0, 255, 0)),
        vertex(vector(200, 150), color(0, 0, 255))
    )
end)
```

---

### render.push_clip_rect

Sets a rectangular clipping region. All subsequent render calls are clipped to this region.

```lua
render.push_clip_rect(start, end_pos)
```

| Argument  | Type     | Description       |
|-----------|----------|-------------------|
| `start`   | `vector` | Top-left corner.  |
| `end_pos` | `vector` | Bottom-right corner.|

---

### render.pop_clip_rect

Removes the most recently pushed clipping region.

```lua
render.pop_clip_rect()
```

---

## utils

General-purpose utility functions.

### utils.console_exec

Executes a console command.

```lua
utils.console_exec(cmd)
```

| Argument | Type     | Description             |
|----------|----------|-------------------------|
| `cmd`    | `string` | The command to execute. |

---

### utils.random_seed

Sets the random seed for subsequent `random_int` / `random_float` calls.

```lua
utils.random_seed(seed)
```

| Argument | Type     | Description   |
|----------|----------|---------------|
| `seed`   | `number` | Random seed.  |

---

### utils.random_int

Returns a random integer in the range `[min, max]`.

```lua
local val = utils.random_int(min, max)
```

| Argument | Type     | Description     |
|----------|----------|-----------------|
| `min`    | `number` | Minimum value.  |
| `max`    | `number` | Maximum value.  |

**Returns:** `number`

---

### utils.random_float

Returns a random float in the range `[min, max]`.

```lua
local val = utils.random_float(min, max)
```

| Argument | Type     | Description     |
|----------|----------|-----------------|
| `min`    | `number` | Minimum value.  |
| `max`    | `number` | Maximum value.  |

**Returns:** `number`

---

### utils.create_interface

Finds a game interface by module and full interface name (including version).

```lua
local ptr = utils.create_interface(module, interface)
```

| Argument    | Type     | Description                                  |
|-------------|----------|----------------------------------------------|
| `module`    | `string` | DLL module name (e.g., `"client.dll"`).      |
| `interface` | `string` | Full interface name with version (e.g., `"VClient018"`). |

**Returns:** `uintptr_t` or `nil`

---

### utils.pattern_scan

Scans for an IDA-style byte pattern in a loaded module.

```lua
local ptr = utils.pattern_scan(module, pattern)
```

| Argument  | Type     | Description                                    |
|-----------|----------|------------------------------------------------|
| `module`  | `string` | DLL module name (e.g., `"client.dll"`).        |
| `pattern` | `string` | IDA-style pattern (e.g., `"55 8B EC ? ? 8B"`). |

**Returns:** `uintptr_t` or `nil`

---

### utils.trace_line

Performs a ray trace (line) through the world.

```lua
local tr = utils.trace_line(start, end_pos, mask, filter)
```

| Argument  | Type                  | Description                                         |
|-----------|-----------------------|-----------------------------------------------------|
| `start`   | `vector`              | Ray start position.                                 |
| `end_pos` | `vector`              | Ray end position.                                   |
| `mask`    | `number`              | Trace mask (e.g., `0x4600400B` for `MASK_SHOT`).    |
| `filter`  | `entity \| function`  | Entity to skip, or a filter function `(entity) ? bool`. |

**Returns:** [`trace`](#trace)

---

### utils.trace_hull

Performs a hull (box) trace through the world.

```lua
local tr = utils.trace_hull(start, end_pos, mins, maxs, mask, filter)
```

| Argument  | Type                  | Description                                         |
|-----------|-----------------------|-----------------------------------------------------|
| `start`   | `vector`              | Ray start position.                                 |
| `end_pos` | `vector`              | Ray end position.                                   |
| `mins`    | `vector`              | Hull minimum extents.                               |
| `maxs`    | `vector`              | Hull maximum extents.                               |
| `mask`    | `number`              | Trace mask.                                         |
| `filter`  | `entity \| function`  | Entity to skip, or a filter function `(entity) ? bool`. |

**Returns:** [`trace`](#trace)

---

### utils.trace_bullet

Simulates a bullet penetration trace between two points.

```lua
local data = utils.trace_bullet(attacker, start, end_pos [, target])
```

| Argument   | Type      | Description                         |
|------------|-----------|-------------------------------------|
| `attacker` | `player`  | The attacking player entity.        |
| `start`    | `vector`  | Bullet start position.              |
| `end_pos`  | `vector`  | Bullet end position.                |
| `target`   | `player?` | Optional. Target player for damage calculation. |

**Returns:** [`FireBulletData`](#firebulletdata)

---

### utils.get_model_index

Returns the model index for a given model path.

```lua
local idx = utils.get_model_index(model_path)
```

| Argument     | Type     | Description           |
|--------------|----------|-----------------------|
| `model_path` | `string` | Path to the model.    |

**Returns:** `number`

---

### utils.precache_model

Precaches a model so it can be used in-game.

```lua
local success = utils.precache_model(model_path)
```

| Argument     | Type     | Description           |
|--------------|----------|-----------------------|
| `model_path` | `string` | Path to the model.    |

**Returns:** `boolean`   `true` if successfully precached.

---

### utils.get_net_channel

Returns the current network channel info object.

```lua
local nci = utils.get_net_channel()
```

**Returns:** [`NetChannel`](#netchannel) or `nil`

---

### utils.set_clantag

Sets the local player's clan tag.

```lua
utils.set_clantag(tag)
```

| Argument | Type     | Description      |
|----------|----------|------------------|
| `tag`    | `string` | The clan tag.    |

---

### utils.is_key_pressed

Returns `true` if the specified virtual key is currently held down.

```lua
local pressed = utils.is_key_pressed(key)
```

| Argument | Type     | Description                                                                                                  |
|----------|----------|--------------------------------------------------------------------------------------------------------------|
| `key`    | `number` | Virtual key code. See [Microsoft VK docs](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes). |

**Returns:** `boolean`

---

### utils.get_mouse_position

Returns the current mouse cursor position relative to the game window.

```lua
local pos = utils.get_mouse_position()
```

**Returns:** `vector` (x, y)

---

### utils.send_voice_message

Sends a custom voice data packet.

> **Warning:** Sending messages while using voice chat will cause voice lag. Check `common.is_recording_voice()` first.

```lua
local msg = voice_data()
msg.xuid_high = 0x1337
utils.send_voice_message(msg)
```

| Argument | Type         | Description           |
|----------|--------------|-----------------------|
| `msg`    | `voice_data` | The voice data to send. Maximum buffer size is 20 bytes. |

**`voice_data` fields:**

| Field                        | Type     | Description                    |
|------------------------------|----------|--------------------------------|
| `xuid_low`                   | `number` | Lower 32 bits of XUID.        |
| `xuid_high`                  | `number` | Upper 32 bits of XUID.        |
| `sequence_bytes`             | `number` | Sequence bytes.                |
| `section_number`             | `number` | Section number.                |
| `uncompressed_sample_offset` | `number` | Uncompressed sample offset.    |

---

## network

HTTP networking functions.

### network.get

Performs an HTTP GET request.

```lua
local response = network.get(url [, headers, callback])
```

| Argument   | Type        | Description                                                                   |
|------------|-------------|-------------------------------------------------------------------------------|
| `url`      | `string`    | The URL to request.                                                           |
| `headers`  | `table?`    | Optional. Table of `{ ["Header-Name"] = "value" }` pairs.                     |
| `callback` | `function?` | Optional. If provided, the request is asynchronous and the callback receives the response. |

**Returns:** `string`   The response body (synchronous mode).

---

## ui

Menu UI creation and manipulation.

### ui.find

Finds an existing menu groupbox or widget by its path.

**Finding a groupbox:**

```lua
local group = ui.find(tab, group_name)
```

| Argument     | Type     | Description        |
|--------------|----------|--------------------|
| `tab`        | `string` | Tab name.          |
| `group_name` | `string` | Groupbox name.     |

**Returns:** [`MenuGroup`](#menugroup) or `nil`

**Finding a widget:**

```lua
local widget = ui.find(tab, group_name, widget_name [, widget_type])
```

| Argument      | Type      | Description                                          |
|---------------|-----------|------------------------------------------------------|
| `tab`         | `string`  | Tab name.                                            |
| `group_name`  | `string`  | Groupbox name.                                       |
| `widget_name` | `string`  | Widget name.                                         |
| `widget_type` | `number?` | Optional. Filter by [Widget Type](#widget-types). Default: `any`. |

**Returns:** [`Widget`](#widget) or `nil`

---

### ui.find_subtab

Finds a groupbox or widget within a subtab.

**Finding a groupbox in a subtab:**

```lua
local group = ui.find_subtab(tab, subtab, group_name)
```

| Argument     | Type     | Description        |
|--------------|----------|--------------------|
| `tab`        | `string` | Tab name.          |
| `subtab`     | `string` | Subtab name.       |
| `group_name` | `string` | Groupbox name.     |

**Returns:** [`MenuGroup`](#menugroup) or `nil`

**Finding a widget in a subtab:**

```lua
local widget = ui.find_subtab(tab, subtab, group_name, widget_name [, widget_type])
```

| Argument      | Type      | Description                                          |
|---------------|-----------|------------------------------------------------------|
| `tab`         | `string`  | Tab name.                                            |
| `subtab`      | `string`  | Subtab name.                                         |
| `group_name`  | `string`  | Groupbox name.                                       |
| `widget_name` | `string`  | Widget name.                                         |
| `widget_type` | `number?` | Optional. Filter by [Widget Type](#widget-types). Default: `any`. |

**Returns:** [`Widget`](#widget) or `nil`

---

### ui.tab

Creates a new sidebar tab in the menu.

```lua
ui.tab(name [, icon])
```

| Argument | Type     | Description                                          |
|----------|----------|------------------------------------------------------|
| `name`   | `string` | Tab name.                                            |
| `icon`   | `Image?` | Optional. Tab icon loaded via `render.load_image()`. |

---

### ui.subtab

Creates a new subtab within an existing tab.

```lua
ui.subtab(tab, subtab_name)
```

| Argument      | Type     | Description       |
|---------------|----------|-------------------|
| `tab`         | `string` | Parent tab name.  |
| `subtab_name` | `string` | Subtab name.      |

---

### ui.groupbox

Creates a new groupbox in a tab.

```lua
local group = ui.groupbox(tab, name)
```

| Argument | Type     | Description       |
|----------|----------|-------------------|
| `tab`    | `string` | Tab name.         |
| `name`   | `string` | Groupbox name.    |

**Returns:** [`MenuGroup`](#menugroup)

---

### ui.groupbox_subtab

Creates a new groupbox in a subtab.

```lua
local group = ui.groupbox_subtab(tab, subtab, name)
```

| Argument | Type     | Description       |
|----------|----------|-------------------|
| `tab`    | `string` | Tab name.         |
| `subtab` | `string` | Subtab name.      |
| `name`   | `string` | Groupbox name.    |

**Returns:** [`MenuGroup`](#menugroup)

---

### ui.is_open

Returns `true` if the menu is currently open.

```lua
local open = ui.is_open()
```

**Returns:** `boolean`

---

### ui.get_binds

Returns a list of all currently active keybinds.

```lua
local binds = ui.get_binds()
```

**Returns:** `table[]`   Each entry has:

| Field  | Type     | Description         |
|--------|----------|---------------------|
| `id`   | `string` | Keybind identifier. |
| `name` | `string` | Display name.       |
| `key`  | `number` | Virtual key code.   |
| `mode` | `number` | Keybind mode.       |

---

## entity

Entity access and manipulation.

### entity.get

Gets an entity by index or user ID.

```lua
local ent = entity.get(index [, is_userid])
```

| Argument    | Type       | Description                                |
|-------------|------------|--------------------------------------------|
| `index`     | `number`   | Entity index or player user ID.            |
| `is_userid` | `boolean?` | Optional. Set `true` if `index` is a user ID. |

**Returns:** `entity`, `player`, or `weapon` depending on entity type. `nil` if not found.

---

### entity.get_local_player

Returns the local player entity.

```lua
local me = entity.get_local_player()
```

**Returns:** `player` or `nil`

---

### entity.get_player_resource

Returns the player resource entity (used to access scoreboard data via netvars).

```lua
local res = entity.get_player_resource()
```

**Returns:** `entity`

---

### entity.from_handle

Gets an entity from an entity handle (e.g., from a netvar like `m_hActiveWeapon`).

```lua
local ent = entity.from_handle(handle)
```

| Argument | Type     | Description      |
|----------|----------|------------------|
| `handle` | `number` | Entity handle.   |

**Returns:** `entity`, `player`, or `weapon`. `nil` if invalid.

---

### Entity Methods

All entity types support these methods:

| Method / Property              | Return Type | Description                                    |
|-------------------------------|-------------|------------------------------------------------|
| `ent:ptr()`                   | `uintptr_t` | FFI pointer to the entity.                     |
| `ent:ent_index()`             | `number`    | Entity index.                                  |
| `ent:is_player()`             | `boolean`   | Whether this entity is a player.               |
| `ent:is_weapon()`             | `boolean`   | Whether this entity is a weapon.               |
| `ent:get_abs_origin()`        | `vector`    | Absolute origin position.                      |
| `ent:get_abs_angles()`        | `qangle`    | Absolute angles.                               |
| `ent:obb_maxs()`              | `vector`    | Collision max bounds (relative to origin).      |
| `ent:obb_mins()`              | `vector`    | Collision min bounds (relative to origin).      |
| `ent:collision_origin()`      | `vector`    | Collision origin.                              |
| `ent:get_classid()`           | `number`    | Network class ID.                              |
| `ent:get_classname()`         | `string`    | Network class name.                            |
| `ent:set_model_index(idx)`    | `void`      | Sets the model index.                          |
| `ent.m_iHealth`               | `any`       | Read a netvar by name.                         |
| `ent["m_flSimulationTime"]`   | `any`       | Read a netvar by name (bracket syntax).        |
| `ent.m_iHealth = 100`         | `void`      | Write a netvar by name.                        |

---

### Player Methods

Players inherit all entity methods and add:

| Method / Property                   | Return Type      | Description                                  |
|------------------------------------|------------------|----------------------------------------------|
| `pl:get_name()`                    | `string`         | Player name.                                 |
| `pl:get_active_weapon()`           | `weapon`         | Currently held weapon.                       |
| `pl:is_alive()`                    | `boolean`        | Whether the player is alive.                 |
| `pl:is_enemy()`                    | `boolean`        | Whether the player is an enemy.              |
| `pl:is_bot()`                      | `boolean`        | Whether the player is a bot.                 |
| `pl:is_dormant()`                  | `boolean`        | Whether the player is dormant.               |
| `pl:get_player_info()`             | [`PlayerInfo`](#playerinfo) | Full player info struct.          |
| `pl:get_eye_position()`            | `vector`         | Eye (camera) position.                       |
| `pl:get_bone_position(bone)`       | `vector`         | Position of a specific bone.                 |
| `pl:get_hitbox_position(hitbox)`   | `vector`         | Center of a specific hitbox.                 |
| `pl:get_animstate()`               | [`Animstate`](#animstate) | Player animation state.              |
| `pl:get_animlayers()`              | [`AnimationLayer[]`](#animationlayer) | Animation layers array. |
| `pl:get_simulation_time()`         | `number[]`       | `{new_simtime, old_simtime}`.                |
| `pl:get_dormant_last_update()`     | `number`         | Last time dormant data was updated.          |
| `pl:get_esp_alpha()`               | `number`         | ESP alpha value [0, 1].                      |
| `pl:get_bounding_box()`            | `vector, vector` | Returns min and max screen bounding box.     |
| `pl:set_icon(level)`               | `void`           | Sets the player's scoreboard icon level.     |

**Icon Example:**

```lua
local function load_icon(id, url)
    local fname = string.format("csgo/materials/panorama/images/icons/xp/level%d.png", id)
    if not files.exists(fname) then
        files.write(fname, network.get(url))
    end
end

load_icon(2000, "https://i.imgur.com/ZME4Qtf.png")

client.add_callback("createmove", function(cmd)
    entity.get_local_player():set_icon(2000)
end)
```

---

### Weapon Methods

Weapons inherit all entity methods and add:

| Method                          | Return Type | Description                                            |
|--------------------------------|-------------|--------------------------------------------------------|
| `weap:weapon_index()`          | `number`    | Item definition index.                                 |
| `weap:get_inaccuracy()`        | `number`    | Current weapon inaccuracy.                             |
| `weap:get_spread()`            | `number`    | Current weapon spread.                                 |
| `weap:shooting_weapon()`       | `boolean`   | `true` if weapon is not a grenade, knife, or bomb.     |
| `weap:is_grenade()`            | `boolean`   | `true` if the weapon is a grenade.                     |
| `weap:is_knife()`              | `boolean`   | `true` if the weapon is a knife.                       |
| `weap:can_shoot([revolver])`   | `boolean`   | `true` if the weapon can fire. If `revolver` is `true`, checks R8 readiness. |
| `weap:get_icon()`              | `Image`     | Weapon icon image.                                     |
| `weap:get_weapon_info()`       | `table`     | Weapon data table.                                     |

---

## rage

Aimbot and exploit-related functions.

| Function                                  | Return Type | Description                                                       |
|------------------------------------------|-------------|-------------------------------------------------------------------|
| `rage.get_antiaim_target()`              | `player`    | Returns the nearest anti-aim target player.                       |
| `rage.get_exploit_charge()`              | `number`    | Exploit charge level as a fraction [0, 1].                        |
| `rage.is_defensive_active()`             | `boolean`   | `true` if defensive exploit is active (current tick is invalidated). |
| `rage.get_defensive_ticks()`             | `number`    | Number of ticks defensive has been active.                        |
| `rage.force_charge()`                    | `void`      | Immediately charges the exploit if possible.                      |
| `rage.is_shifting()`                     | `boolean`   | `true` if teleporting this tick. Only valid in `createmove`.      |
| `rage.override_tickbase_shift(shift)`    | `void`      | Overrides tickbase shift amount. Requires fully charged exploit.  |
| `rage.get_antiaim_yaw()`                | `number`    | Current anti-aim base yaw angle.                                  |
| `rage.is_peeking()`                     | `boolean`   | `true` if the local player is currently peeking.                  |
| `rage.override_doubletap_speed(ticks)`   | `void`      | Overrides the double-tap speed in ticks.                          |
| `rage.get_exploit_type()`               | `number`    | Current exploit type as integer.                                  |
| `rage.get_max_tickbase_shift()`          | `number`    | Maximum allowed tickbase shift.                                   |
| `rage.is_charged()`                     | `boolean`   | `true` if the exploit is fully charged.                           |
| `rage.last_teleport_time()`             | `number`    | Time of the last teleport.                                        |

---

## materials

Material creation and chams rendering.

### materials.create

Creates a new material from shader parameters.

```lua
local mat = materials.create(name, shader_type, params)
```

| Argument      | Type     | Description                                          |
|---------------|----------|------------------------------------------------------|
| `name`        | `string` | Unique material name.                                |
| `shader_type` | `string` | Shader type (e.g., `"VertexLitGeneric"`).            |
| `params`      | `table`  | Shader parameters. Keys are parameter names (without `$` prefix). |

**Example:**

```lua
local metallic = materials.create("metallic_chams", "VertexLitGeneric", {
    basetexture = "vgui/white_additive",
    envmap = "env_cubemap",
    envmapcontrast = "1",
    nofog = "1",
    model = "1",
    selfillum = "1",
    halflambert = "1",
    flat = "1"
})
```

**Returns:** [`Material`](#material-type)

---

### materials.find

Finds an existing material by name.

```lua
local mat = materials.find(name)
```

| Argument | Type     | Description    |
|----------|----------|----------------|
| `name`   | `string` | Material name. |

**Returns:** [`Material`](#material-type)

---

### materials.draw_chams

Renders the current model with a custom material. **Must** be called inside the [`draw_chams`](#draw_chams) callback.

```lua
materials.draw_chams(material)
```

| Argument   | Type       | Description               |
|------------|------------|---------------------------|
| `material` | `Material` | The material to apply.    |

---

## panorama

Panorama UI scripting interface.

### panorama.open

Opens a Panorama panel by name and returns a handle to it.

```lua
local panel = panorama.open([panel_name])
```

| Argument     | Type      | Description                                 |
|--------------|-----------|---------------------------------------------|
| `panel_name` | `string?` | Optional. Panel name (default: `"CSGOHud"`). |

**Returns:** `ui_panel` or `nil`

---

### panorama.load_string

Executes a JavaScript string in the context of a Panorama panel.

```lua
local success = panorama.load_string(js_code [, context_panel])
```

| Argument        | Type      | Description                                     |
|-----------------|-----------|-------------------------------------------------|
| `js_code`       | `string`  | JavaScript code to execute.                     |
| `context_panel` | `string?` | Optional. Context panel name (default: `"CSGOHud"`). |

**Returns:** `boolean`

---

### panorama.run_script

Executes a JavaScript string in Panorama.

```lua
panorama.run_script(code)
```

| Argument | Type     | Description                    |
|----------|----------|--------------------------------|
| `code`   | `string` | JavaScript code to execute.    |

---

### ui_panel Methods

| Method                                    | Return Type  | Description                                  |
|------------------------------------------|--------------|----------------------------------------------|
| `panel:get_id()`                         | `string`     | Panel ID.                                    |
| `panel:is_visible()`                     | `boolean`    | Whether the panel is visible.                |
| `panel:set_visible(state)`               | `void`       | Sets panel visibility.                       |
| `panel:find_child(id)`                   | `ui_panel`   | Find child panel by ID.                      |
| `panel:find_child_in_layout_file(id)`    | `ui_panel`   | Find child in layout file.                   |
| `panel:get_child_count()`               | `number`     | Number of child panels.                      |
| `panel:get_child(index)`                | `ui_panel`   | Get child by index.                          |
| `panel:get_first_child()`               | `ui_panel`   | First child panel.                           |
| `panel:get_last_child()`                | `ui_panel`   | Last child panel.                            |
| `panel:get_parent()`                    | `ui_panel`   | Parent panel.                                |
| `panel:has_class(name)`                 | `boolean`    | Check if panel has a CSS class.              |
| `panel:add_class(name)`                 | `void`       | Add a CSS class.                             |
| `panel:remove_class(name)`              | `void`       | Remove a CSS class.                          |
| `panel:toggle_class(name)`              | `void`       | Toggle a CSS class.                          |
| `panel:set_has_class(name, state)`      | `void`       | Set CSS class presence.                      |
| `panel:load_layout_from_string(xml)`    | `void`       | Load layout from XML string.                 |
| `panel:create_children(xml)`            | `void`       | Create child panels from XML.                |
| `panel:remove_and_delete_children()`    | `void`       | Remove and delete all children.              |
| `panel:set_enabled(state)`              | `void`       | Enable or disable the panel.                 |
| `panel:is_enabled()`                    | `boolean`    | Whether the panel is enabled.                |
| `panel:set_accepts_input(state)`        | `void`       | Whether the panel accepts input.             |
| `panel:accepts_input()`                 | `boolean`    | Whether the panel currently accepts input.   |

---

## mem

Low-level memory allocation using the game's memory allocator.

| Function                    | Return Type  | Description                               |
|----------------------------|--------------|-------------------------------------------|
| `mem.alloc(size)`          | `uintptr_t`  | Allocates `size` bytes.                   |
| `mem.realloc(ptr, size)`   | `uintptr_t`  | Reallocates memory at `ptr` to `size`.    |
| `mem.free(ptr)`            | `void`       | Frees memory at `ptr`.                    |

---

## keybinds

Programmatic keybind management.

### keybinds.create

Creates a new keybind.

```lua
keybinds.create(id, display_name, key, mode [, show_in_list])
```

| Argument       | Type       | Description                          |
|----------------|------------|--------------------------------------|
| `id`           | `string`   | Unique keybind identifier.           |
| `display_name` | `string`   | Name shown in the keybind list.      |
| `key`          | `number`   | Virtual key code.                    |
| `mode`         | `number`   | Keybind mode (0=always, 1=hold, 2=toggle). |
| `show_in_list` | `boolean?` | Optional. Show in keybind list (default: `true`). |

---

### keybinds.remove

Removes a keybind by its ID.

```lua
keybinds.remove(id)
```

| Argument | Type     | Description              |
|----------|----------|--------------------------|
| `id`     | `string` | Keybind identifier.      |

---

### keybinds.is_active

Returns `true` if the keybind is currently active.

```lua
local active = keybinds.is_active(id)
```

| Argument | Type     | Description              |
|----------|----------|--------------------------|
| `id`     | `string` | Keybind identifier.      |

**Returns:** `boolean`

---

### keybinds.find

Finds a keybind by its ID and returns its data.

```lua
local kb = keybinds.find(id)
```

| Argument | Type     | Description              |
|----------|----------|--------------------------|
| `id`     | `string` | Keybind identifier.      |

**Returns:** `table` with fields `key`, `mode`, `show_in_list`, `active`   or `nil` if not found.

---

## Types

### vector

A 2D/3D vector.

**Constructors:**

```lua
local v = vector()              -- (0, 0, 0)
local v = vector(100, 200)      -- (100, 200, 0)
local v = vector(100, 200, 300) -- (100, 200, 300)
```

**Operators:** `+`, `-`, `*`, `/`, `==`, `#` (length), `tostring`

**Fields:**

| Field | Type     | Description   |
|-------|----------|---------------|
| `x`   | `number` | X component.  |
| `y`   | `number` | Y component.  |
| `z`   | `number` | Z component.  |

**Methods:**

| Method                              | Return Type | Description                                           |
|------------------------------------|-------------|-------------------------------------------------------|
| `v:length()`                       | `number`    | 3D vector length.                                     |
| `v:length_sqr()`                   | `number`    | Squared length (faster than `length()`).              |
| `v:length2d_sqr()`                 | `number`    | Squared 2D length (ignores Z).                        |
| `v:closest_ray_point(start, end)`  | `vector`    | Closest point on ray to this vector.                  |
| `v:dist_to_ray(start, end)`        | `number`    | Distance from this point to an infinite ray.          |
| `v:dot(other)`                     | `number`    | Dot product with another vector.                      |
| `v:cross(other)`                   | `vector`    | Cross product with another vector.                    |
| `v:dist(other)`                    | `number`    | Distance to another point.                            |
| `v:lerp(other, weight)`            | `vector`    | Linear interpolation toward `other` by `weight`.      |
| `v:to_screen()`                    | `vector`    | Converts 3D world position to 2D screen coordinates.  |
| `v:angles([qangle])`               | `vector\|qangle` | Converts to/from angles. No arg = VectorAngles; with arg = AngleVectors. |

---

### qangle

An Euler angle (pitch, yaw, roll).

**Constructors:**

```lua
local a = qangle()             -- (0, 0, 0)
local a = qangle(89, 45)      -- (89, 45, 0)
local a = qangle(89, 45, 10)  -- (89, 45, 10)
```

**Fields:**

| Field   | Type     | Description  |
|---------|----------|--------------|
| `pitch` | `number` | Pitch angle. |
| `yaw`   | `number` | Yaw angle.   |
| `roll`  | `number` | Roll angle.  |

---

### color

An RGBA color.

**Constructors:**

```lua
local c = color()                     -- (0, 0, 0, 0)
local c = color(255)                  -- (255, 0, 0, 0) or grayscale depending on overload
local c = color(255, 128)             -- r=255, g=128
local c = color(255, 128, 64)         -- r=255, g=128, b=64
local c = color(255, 128, 64, 200)    -- r=255, g=128, b=64, a=200
```

**Fields:**

| Field | Type     | Description       |
|-------|----------|-------------------|
| `r`   | `number` | Red (0 255).      |
| `g`   | `number` | Green (0 255).    |
| `b`   | `number` | Blue (0 255).     |
| `a`   | `number` | Alpha (0 255).    |

**Methods:**

| Method                        | Return Type | Description                                  |
|------------------------------|-------------|----------------------------------------------|
| `c:as_int32()`               | `number`    | Color as a 32-bit integer.                   |
| `c:as_fraction()`            | `table`     | Color as float fractions [0, 1].             |
| `c:alpha_modulate(alpha)`    | `color`     | Returns a copy with modified alpha (0 255).  |
| `c:alpha_modulatef(alpha)`   | `color`     | Returns a copy with modified alpha (0 1).    |
| `c:lerp(other, weight)`      | `color`     | Linear interpolation toward `other`.         |
| `c:clone()`                  | `color`     | Returns a copy of this color.                |

---

## Structs

### UserCmd

Passed to the [`createmove`](#createmove) callback.

| Field                 | Type       | Description                                                                       |
|-----------------------|------------|-----------------------------------------------------------------------------------|
| `command_number`      | `number`   | Serial number of the move command. **Read-only.**                                 |
| `tickcount`           | `number`   | Simulation tick number.                                                           |
| `move`                | `vector`   | Move direction. Each axis is clamped to [-450, 450].                              |
| `viewangles`          | `qangle`   | View angles.                                                                      |
| `buttons`             | `number`   | Button bitmask. Use the `bit` library to read individual buttons.                 |
| `random_seed`         | `number`   | Random seed for this command.                                                     |
| `allow_defensive`     | `boolean`  | Allow defensive exploit this tick. Default: `true`.                               |
| `override_defensive`  | `any`      | Set to `true` to force defensive. Leave `nil` to not override.                    |
| `set_move(yaw [, speed])` | `function` | Sets move direction. `yaw` is absolute. `speed` defaults to current velocity. |

---

### AntiAimContext

Passed to the [`antiaim`](#antiaim) callback.

| Method                    | Description                                                          |
|---------------------------|----------------------------------------------------------------------|
| `ctx:pitch(value)`        | Override pitch angle.                                                |
| `ctx:yaw(value)`          | Override base yaw angle.                                             |
| `ctx:yaw_offset(value)`   | Override yaw offset around base yaw.                                 |
| `ctx:fakelag(ticks)`      | Override fakelag ticks. May be clamped if exploit is active.         |
| `ctx:desync(enabled)`     | Enable or disable desync for this tick.                              |
| `ctx:desync_angle(limit)` | Override desync angle limit.                                         |
| `ctx:desync_side(side)`   | Override desync side (`-1` or `1`).                                  |

---

### AimShot

Passed to [`aim_shot`](#aim_shot) and [`aim_ack`](#aim_ack) callbacks.

| Field                 | Type          | Availability    | Description                                                 |
|-----------------------|---------------|-----------------|-------------------------------------------------------------|
| `client_shoot_pos`    | `vector`      | Both            | Predicted shoot position.                                   |
| `target_pos`          | `vector`      | Both            | Aim target position.                                        |
| `client_angle`        | `qangle`      | Both            | Aim angle.                                                  |
| `command_number`      | `number`      | Both            | Command number when fired.                                  |
| `wanted_damage`       | `number`      | Both            | Calculated expected damage.                                 |
| `wanted_damagegroup`  | `number`      | Both            | Targeted damage group.                                      |
| `hitchance`           | `number`      | Both            | Hit probability based on weapon inaccuracy.                 |
| `backtrack`           | `number`      | Both            | Ticks the player was backtracked.                           |
| `record`              | `LagRecord`   | Both            | The lag record the shot targeted.                           |
| `shoot_pos`           | `vector`      | `aim_ack` only  | Actual shoot position.                                      |
| `end_pos`             | `vector`      | `aim_ack` only  | Position where the bullet stopped.                          |
| `angle`               | `qangle`      | `aim_ack` only  | Angle between `shoot_pos` and `end_pos`.                    |
| `impacts`             | `vector[]`    | `aim_ack` only  | Server-side bullet impact positions.                        |
| `damage`              | `number`      | `aim_ack` only  | Actual damage dealt. `0` if missed.                         |
| `damagegroup`         | `number`      | `aim_ack` only  | Actual damage group hit. `-1` if missed.                    |
| `hit_point`           | `vector`      | `aim_ack` only  | Nearest point to the target position (usually impact point).|
| `acked`               | `boolean`     | `aim_ack` only  | Always `true` in `aim_ack`.                                 |
| `miss_reason`         | `string`      | `aim_ack` only  | Why the shot missed. Possible values: `"death"`, `"player death"`, `"correction"`, `"spread"`, `"occlusion"`, `"prediction error"`, `"lagcomp failure"`, `"unknown"`, `"unregistered shot"`, `"damage rejection"`. |

---

### VoiceMessage

Passed to the [`voice_message`](#voice_message) callback.

| Field / Method                  | Type              | Description                         |
|---------------------------------|-------------------|-------------------------------------|
| `client`                        | `player`          | Entity that sent the voice packet.  |
| `audible_mask`                  | `number`          | Audible mask.                       |
| `xuid`                          | `number`          | 64-bit XUID.                        |
| `xuid_low`                      | `number`          | Lower 32 bits of XUID.             |
| `xuid_high`                     | `number`          | Upper 32 bits of XUID.             |
| `format`                        | `number`          | Audio format.                       |
| `sequence_bytes`                | `number`          | Sequence bytes.                     |
| `section_number`                | `number`          | Section number.                     |
| `uncompressed_sample_offset`    | `number`          | Uncompressed sample offset.         |
| `get_voice_data()`              | `function?string` | Returns the voice data buffer.      |

---

### LagRecord

Available through [`AimShot`](#aimshot). All fields are **read-only**.

| Field                      | Type      | Description                                      |
|----------------------------|-----------|--------------------------------------------------|
| `player`                   | `player`  | The player this record belongs to.               |
| `origin`                   | `vector`  | Player origin at this tick.                      |
| `velocity`                 | `vector`  | Player velocity at this tick.                    |
| `mins`                     | `vector`  | Collision hull minimums.                         |
| `maxs`                     | `vector`  | Collision hull maximums.                         |
| `abs_angles`               | `qangle`  | Absolute angles.                                 |
| `view_angles`              | `qangle`  | Eye angles.                                      |
| `simulation_time`          | `number`  | Simulation time.                                 |
| `duck_amount`              | `number`  | Duck amount [0, 1].                              |
| `duck_speed`               | `number`  | Duck speed.                                      |
| `choked_ticks`             | `number`  | Number of choked ticks.                          |
| `shifting_tickbase`        | `boolean` | Whether tickbase was being shifted.              |
| `breaking_lag_compensation`| `boolean` | Whether lag compensation was being broken.       |

---

### Animstate

Accessed via `player:get_animstate()`. All fields are read/write.

| Field                            | Type      | Description                       |
|----------------------------------|-----------|-----------------------------------|
| `entity`                         | `player`  | Owner player.                     |
| `active_weapon`                  | `weapon`  | Current weapon.                   |
| `last_active_weapon`             | `weapon`  | Previous weapon.                  |
| `last_update_time`               | `number`  | Last update time.                 |
| `last_update_frame`              | `number`  | Last update frame.                |
| `last_update_increment`          | `number`  | Last update increment.            |
| `eye_yaw`                        | `number`  | Eye yaw angle.                    |
| `eye_pitch`                      | `number`  | Eye pitch angle.                  |
| `foot_yaw`                       | `number`  | Foot yaw angle.                   |
| `last_foot_yaw`                  | `number`  | Previous foot yaw.                |
| `move_yaw`                       | `number`  | Move yaw.                         |
| `move_yaw_ideal`                 | `number`  | Ideal move yaw.                   |
| `move_yaw_current_to_ideal`      | `number`  | Delta from current to ideal.      |
| `primary_cycle`                  | `number`  | Primary animation cycle.          |
| `move_weight`                    | `number`  | Movement weight.                  |
| `move_weight_smoothed`           | `number`  | Smoothed movement weight.         |
| `duck_amount`                    | `number`  | Duck amount.                      |
| `duck_additional`                | `number`  | Additional duck amount.           |
| `recrouch_weight`                | `number`  | Recrouch weight.                  |
| `origin`                         | `vector`  | Animation origin.                 |
| `last_origin`                    | `vector`  | Previous origin.                  |
| `velocity`                       | `vector`  | Velocity.                         |
| `velocity_normalized`            | `vector`  | Normalized velocity.              |
| `velocity_normalized_non_zero`   | `vector`  | Non-zero normalized velocity.     |
| `velocity_length_2d`             | `number`  | 2D velocity magnitude.            |
| `velocity_z`                     | `number`  | Vertical velocity.                |
| `speed_normalized`               | `number`  | Normalized run speed.             |
| `running_speed`                  | `number`  | Normalized walk speed.            |
| `ducking_speed`                  | `number`  | Normalized crouch speed.          |
| `duration_moving`                | `number`  | Time spent moving.                |
| `duration_still`                 | `number`  | Time spent still.                 |
| `on_ground`                      | `boolean` | Whether on ground.                |
| `landing`                        | `boolean` | Whether currently landing.        |
| `duration_in_air`                | `number`  | Time spent in air.                |
| `left_ground_height`             | `number`  | Height when left ground.          |
| `hit_ground_weight`              | `number`  | Ground hit weight.                |
| `walk_to_run_transition`         | `number`  | Walk-to-run blend.                |
| `in_air_smooth_value`            | `number`  | In-air smoothing.                 |
| `min_aim_yaw`                    | `number`  | Minimum aim yaw.                  |
| `max_aim_yaw`                    | `number`  | Maximum aim yaw.                  |
| `min_pitch`                      | `number`  | Minimum pitch.                    |
| `max_pitch`                      | `number`  | Maximum pitch.                    |
| `animset_version`                | `number`  | Animation set version.            |

---

### AnimationLayer

Accessed via `player:get_animlayers()`. Indexed by [animation layer enum](#animation-layers).

| Field              | Type      | Description                |
|--------------------|-----------|----------------------------|
| `client_blend`     | `boolean` | Client blend flag.         |
| `layer_fade_out`   | `number`  | Layer blend in/fade out.   |
| `dispatched_studio_hdr` | `pointer` | Studio header pointer. |
| `dispatched_src`   | `number`  | Dispatch sequence source.  |
| `dispatched_dest`  | `number`  | Dispatch sequence dest.    |
| `order`            | `number`  | Layer order.               |
| `sequence`         | `number`  | Animation sequence.        |
| `prev_cycle`       | `number`  | Previous cycle.            |
| `weight`           | `number`  | Layer weight.              |
| `weight_delta_rate`| `number`  | Weight change rate.        |
| `playback_rate`    | `number`  | Playback rate.             |
| `cycle`            | `number`  | Current cycle.             |
| `owner`            | `player`  | Layer owner.               |

---

### PlayerInfo

Returned by `player:get_player_info()`.

| Field        | Type      | Description                          |
|--------------|-----------|--------------------------------------|
| `steamID64`  | `number`  | Unique 64-bit Steam ID.             |
| `xuid_low`   | `number`  | Lower 32 bits of Steam ID.          |
| `xuid_high`  | `number`  | Upper 32 bits of Steam ID.          |
| `name`       | `string`  | Player display name.                 |
| `userid`     | `number`  | Unique server-side user ID.          |
| `szSteamID`  | `string`  | Steam ID in `STEAM_X:Y:Z` format.   |
| `steamID`    | `number`  | 32-bit Steam ID.                     |
| `bot`        | `boolean` | `true` if the player is a bot.       |

---

### trace

Returned by [`utils.trace_line`](#utilstrace_line) and [`utils.trace_hull`](#utilstrace_hull).

| Field        | Type      | Description                                         |
|--------------|-----------|-----------------------------------------------------|
| `startpos`   | `vector`  | Ray start position.                                 |
| `endpos`     | `vector`  | Ray end position (where it stopped).                |
| `fraction`   | `number`  | Ratio of initial to actual ray length. `1.0` = no hit. |
| `allsolid`   | `boolean` | `true` if the entire ray is inside a solid.         |
| `startsolid` | `boolean` | `true` if the ray started inside a solid.           |
| `hit_entity` | `entity`  | The entity that was hit, or `nil`.                  |
| `hitgroup`   | `number`  | Hitgroup index. `-1` if no player was hit.          |

---

### FireBulletData

Returned by [`utils.trace_bullet`](#utilstrace_bullet).

| Field    | Type     | Description                                      |
|----------|----------|--------------------------------------------------|
| `trace`  | `trace`  | Final trace before the bullet hit.               |
| `damage` | `number` | Damage dealt. `-1` if the bullet didn't connect. |

---

### Image

Returned by [`render.load_image`](#renderload_image) and [`render.get_weapon_icon`](#renderget_weapon_icon).

| Field    | Type     | Description              |
|----------|----------|--------------------------|
| `width`  | `number` | Image width in pixels.   |
| `height` | `number` | Image height in pixels.  |

---

### NetChannel

Returned by [`utils.get_net_channel`](#utilsget_net_channel).

> **Flow constants:** `0` = outgoing, `1` = incoming.

| Method                              | Return Type | Description                        |
|-------------------------------------|-------------|------------------------------------|
| `nci:get_name()`                    | `string`    | Channel name.                      |
| `nci:get_address()`                 | `string`    | Remote address.                    |
| `nci:get_time()`                    | `number`    | Current net time.                  |
| `nci:get_time_connected()`          | `number`    | Time connected.                    |
| `nci:get_timeout_seconds()`         | `number`    | Timeout threshold.                 |
| `nci:get_time_since_last_received()`| `number`    | Time since last received packet.   |
| `nci:get_latency(flow)`             | `number`    | Current latency.                   |
| `nci:get_avg_latency(flow)`         | `number`    | Average latency.                   |
| `nci:get_loss(flow)`                | `number`    | Average packet loss.               |
| `nci:get_choke(flow)`               | `number`    | Average packet choke.              |
| `nci:get_packets(flow)`             | `number`    | Average packets per second.        |
| `nci:get_data(flow)`                | `number`    | Average data per second.           |
| `nci:get_sequence(flow)`            | `number`    | Current sequence number.           |
| `nci:is_loopback()`                 | `boolean`   | Whether this is a loopback.        |
| `nci:is_timing_out()`               | `boolean`   | Whether the connection is timing out. |
| `nci:is_playback()`                 | `boolean`   | Whether this is a demo playback.   |
| `nci:is_valid_packet(nr)`           | `boolean`   | Whether packet `nr` is valid.      |
| `nci:get_packet_time(nr)`           | `number`    | Time of packet `nr`.               |

---

### ConVar Type {#convar-type}

Returned by [`cvar.find`](#cvarfind) or `cvar["name"]`.

**Methods:**

| Method / Property     | Return Type | Description                                       |
|-----------------------|-------------|---------------------------------------------------|
| `cv:get_name()`       | `string`    | ConVar name.                                      |
| `cv:int([value])`     | `number`    | Get or set as integer.                            |
| `cv:float([value])`   | `number`    | Get or set as float.                              |
| `cv:string([value])`  | `string`    | Get or set as string.                             |
| `cv:add_flag(flag)`   | `void`      | Add a flag.                                       |
| `cv:remove_flag(flag)`| `void`      | Remove a flag.                                    |

**Read-only Properties:**

| Property      | Type      | Description            |
|---------------|-----------|------------------------|
| `description` | `string`  | Help string.           |
| `flags`       | `number`  | Current flags.         |
| `parent`      | `ConVar`  | Parent ConVar.         |
| `default`     | `string`  | Default value string.  |
| `has_min`     | `boolean` | Whether min is set.    |
| `has_max`     | `boolean` | Whether max is set.    |
| `min`         | `number`  | Minimum value.         |
| `max`         | `number`  | Maximum value.         |

---

### Material Type {#material-type}

Returned by [`materials.create`](#materialscreate) and [`materials.find`](#materialsfind).

| Method / Property                     | Return Type | Description                                             |
|--------------------------------------|-------------|---------------------------------------------------------|
| `mat:get_name()`                     | `string`    | Material name.                                          |
| `mat:color_modulate([color])`        | `color`     | Get or set color modulation.                            |
| `mat:alpha_modulate([alpha])`        | `number`    | Get or set alpha modulation.                            |
| `mat:var_flag(flag [, value])`       | `boolean`   | Get or set a material var flag.                         |
| `mat:increment_ref_count()`          | `void`      | Increment the material's reference count.               |
| `mat:decrement_ref_count()`          | `void`      | Decrement the material's reference count.               |

---

### Widget

Returned by [`ui.find`](#uifind) and groupbox widget creation methods.

| Method                              | Return Type | Description                                                       |
|------------------------------------|-------------|-------------------------------------------------------------------|
| `widget:get_name()`                | `string`    | Widget display name.                                              |
| `widget:get([index])`              | `any`       | Get value. For `multicombo`, pass the element index (0-based).    |
| `widget:set(value [, index])`      | `void`      | Set value. For `multicombo`, pass the element index (0-based).    |
| `widget:type()`                    | `number`    | Widget type. See [Widget Types](#widget-types).                   |
| `widget:set_callback(func)`        | `void`      | Register a callback for value changes.                            |
| `widget:visible([state])`          | `boolean`   | Get or set visibility.                                            |
| `widget:get_key()`                 | `number`    | Keybind key code (keybinds only).                                 |
| `widget:get_mode()`                | `number`    | Keybind mode (keybinds only).                                     |
| `widget:update_list(val1, ...)`    | `void`      | Update combo/multicombo elements. Pass comma-separated or `table.unpack`. |

---

### MenuGroup

Returned by [`ui.groupbox`](#uigroupbox) and [`ui.find`](#uifind) (when finding a groupbox).

| Method                                                              | Return Type | Description                                                |
|--------------------------------------------------------------------|-------------|------------------------------------------------------------|
| `group:checkbox(name [, default])`                                  | `Widget`    | Add a checkbox. `default` is `false` if omitted.           |
| `group:label(name)`                                                 | `Widget`    | Add a text label.                                          |
| `group:color_picker(name [, default_color])`                        | `Widget`    | Add a color picker, attached to a same-name widget or new label. |
| `group:keybind(name)`                                               | `Widget`    | Add a keybind, attached to a same-name widget or new label.|
| `group:slider_int(name, min, max, default [, format])`              | `Widget`    | Add an integer slider. `format` example: `"%d%%"`.         |
| `group:slider_float(name, min, max, default [, format])`            | `Widget`    | Add a float slider. `format` example: `"%.2f"`.            |
| `group:combo(name, element1, element2, ...)`                        | `Widget`    | Add a dropdown combo box.                                  |
| `group:multicombo(name, element1, element2, ...)`                   | `Widget`    | Add a multi-select combo box.                              |
| `group:button(name)`                                                | `Widget`    | Add a button.                                              |
| `group:input(name)`                                                 | `Widget`    | Add a text input box.                                      |
