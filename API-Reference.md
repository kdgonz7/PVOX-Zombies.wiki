## `PVox`

The PVox class implements abstractions to allow for custom actions and sound modules to play when actions occur. This module uses GMod's built-in audio API to manage sounds and play them efficiently and safely, without being a distraction or having any stability issues.

This object as a whole is shared. Accessing this function can be both client-side and server-side. However, the sound code is server-side, as making it shared causes for *race conditions* and doubled sounds.

```lua
print(PVox) -- table: 0x.....
if ! PVox then return Derma_Message("PVOX Is not installed!", "Error", "OK")
```

### `PVox:ImplementModule(id_name: string, impl_func: PVOX_ImplFunction) -> void NOTHROW`

* **Status: ☑ Stable**
* **Realm: 🔄 Client & Server**

Adds the module returned by the implementation function to the PVox module list. This function does not return anything, and errors silently. This module should be used in shared modules, to prevent issues with the spawn menu not being able to see certain modules. See also *`PVOX_ImplFunction`*

```lua
-- excerpt from Counter Strike: Source VOX pack
PVox:ImplementModule("css-ct", function(ply)
    return {
        ["print_name"] = "Counter Strike: Source Counter-Terrorists Operator",
        ["actions"] = {
	    ["on_ready"] = {
	        "playervox/modules/css/letsgo.wav",
	        "playervox/modules/css/locknload.wav",
                "playervox/modules/css/moveout.wav",
            },
    }
end)
```

When adding modules, an actiontable is required. The actiontable may consist of:

* `key: value(str)` -> if the value is a string, it will try to link this key to another key's value. E.g. `["on_ready"] = "pickup_weapon"`
* `key: value(table)` -> if the value is a table, it will choose random sounds in that table's range.

### `PVox:RegisterPlayerModel(model_path: string, module_for: string) -> void NOTHROW`

* **Status: ☑ Stable**
* **Realm: 🔄 Client & Server**

Registers the PM `model_path` to `module_for`. If *Player Model Binds* is enabled, the player model you initially spawn with will be set with that module automatically.

```lua
PVox:RegisterPlayerModel("models/player/guerilla.mdl", "css-ct") -- on load, if the player has that model it will be loaded with module css-ct
```

### `PVox:Mount() -> void NOTHROW` ⚠*INTERNAL*

* **Status: ☑ Internal**
* **Realm: 🔄 Client & Server**

Mounts all the modules found in `lua/pvox_module` and runs their source code. This function runs on both the client and server, however, instead of relying on the function, the client registers the modules separately.

## `PVOX_ModuleBase`

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

> 📄 All modules are derived off this class. This class contains functions that come with
> every module.

The base module class. Contains functions for running actions and callouts.

### `PVOX_ModuleBase:StopEmit(ply: Player) -> void NOTHROW` ⚠*INTERNAL*

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

Turns off the player's internal emitting variable. Allows new sounds to be played regardless of if there's a sound playing or not. This function should not, and does not need to be used by modules.

### `PVOX_ModuleBase:StartEmit(ply: Player) -> void NOTHROW` ⚠*INTERNAL*

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

Starts the player's internal emitting variable.

### `PVOX_ModuleBase:IsEmitting(ply: Player) -> bool NOTHROW`

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

Is there an active sound going (is the player's emitting variable true right now?)

### `PVOX_ModuleBase:SetCachedSound(ply: Player, cachedSound: string) -> void NOTHROW` ⚠*INTERNAL*

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

Sets the player's active cached sound. This should not be used for anything. This is only designed for `Entity:StopSound(sound_path: string)`

### `PVOX_ModuleBase:GetCachedSound(ply: Player) -> string NOTHROW` ⚠*INTERNAL*

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

Returns the player's active cached sound. This should not be used for anything. This is only designed for `Entity:StopSound(sound_path: string)`

### `PVOX_ModuleBase:EmitAction(player: Player, action: string, override: bool = false, new_time: number = 0) -> void SILENT`

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

Begins playing a sound from `action` on `player`. If the player is emitting, it will not be ran unless `override` is true. This function waits for the sound timer to be up, to flag emitting as false. While waiting, `new_time` is added.

```lua
net.Receive("PVox_Inspect", function(len, ply)
    local pmod = PVox:GetModule(ply:GetNWString("vox_preset", "none"))
    pmod:EmitAction(ply, "inspect")
end)
```

### `PVOX_ModuleBase:PlaySoundSafe(player: Player, sound: string, time: number) -> void SILENT` ⚠*INTERNAL*

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

Plays `sound`, sets the player's emitting variable, and waits for `time`. This function should only be called from `EmitAction`.

### `PVOX_ModuleBase:PlayCallout(player: Player, callout: string, override: bool) -> void NOTHROW`

* **Status: ☑ Stable**
* **Realm: 🔝 Server**

Same as `EmitAction` but for the module's `callout` key. This function does not error, and uses similar code to `EmitAction.`

```lua
-- on client.lua...
button.DoClick = function()
    net.Start("PVox_Callout")
    net.WriteString(calloutButton:GetText())
    net.SendToServer()
end

-- on server.lua...
net.Receive("PVox_Callout", function(len, ply)
    local callout = net.ReadString()
    local preset = ply:GetNWString("vox_preset", "none")
    local player_Module = PVox:GetModule(preset)

    if ! player_Module then return end
    player_Module:PlayCallout(ply, callout, true)
end)
```