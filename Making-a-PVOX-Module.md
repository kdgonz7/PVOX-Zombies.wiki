# Making a PVOX Module

Designing and implementing a PVOX module is not hard, as it was designed to be easy for the average player to have a simple VOX system they can add their own SFX to overtime. This page goes through the overall process as well as a simple Counter Strike Source module.

## Folder Structure

Your module must have the files in the `lua/pvox_module` directory/folder. This is what is loaded on server start. So you can go to your (for rapid testing) `garrysmod/addons` directory, and add a new directory `Test Module [PVOX]` (or whatever you want to call it), in the addons folder.

Your folder structure should now look like this:

```
TestModule
TestModule/lua
TestModule/lua/pvox_module
```

### Things to Note

* All files and directories should be lowercase to maintain compatibility with other Operating Systems.

## Files

To add a file, create a new `.lua` file in the `pvox_module` directory. It can be named whatever you want, as it will still be loaded. Modules MUST be in the root of the folder, and can not be in any sub-directories. As that is undefined behaviour for PVOX.

```
TestModule
TestModule/lua
TestModule/lua/pvox_module/jims-cool-voxes.lua
```

### Things to Note

* again, files should be lowercase to maintain compatibility.

## Adding Sounds and Implementing Them

To add a sound to your module, you need to add another directory to the root of your addon folder, `sound`. This is where your sounds will go.

It is recommended to store your sounds in a separate directory from everything else, like so

```
TestModule
TestModule/sound
TestModule/sound/jims-cool-voxes                       Notice how instead of all the Wave files going into sound/ they're in our own directory?
TestModule/sound/jims-cool-voxes/playerdie1.wav        We add sounds here
TestModule/sound/jims-cool-voxes/...
TestModule/lua
TestModule/lua/pvox_module
```

Now it's time to work!

Open your `.lua` file you created earlier in the `pvox-module` directory, and analyze the following:

```lua
-- For Developers: All module files in PVOX are shared by default. This means
-- that the code found in these files is run on both the client and server. So some calls
-- you will have to separate from the server and client. PVOX will never trust the client with mission-critical
-- calls such as sound playing and sound hotloading
AddCSLuaFile()

-- we use the ImplementModule function
-- to tell PVOX we now have a module we want to add
-- this function does a lot of the heavy lifting, so all we have to do
-- is add our sounds.
PVox:ImplementModule("jims-cool-voxes", function(ply)
    return {}
end)
```

Did you view the comments? Good! This code has now created a simple module that we can add sounds and functionality to.

At it's raw stage, this module is similar to the `none` module, which is literally just silence. So let's add some sounds!

Currently there are 11 builtin actions that we have the responsibility of implementing, albeit most if not all aren't required.

* `on_ready`
* `pickup_weapon`
* `reload`
* `enemy_spotted`
* `enemy_killed`
* `confirm_kill`
* `death`
* `frag_out`
* `switchtaunt`
* `no_ammo`
* `take_damage`

While some are self explanatory, there are some that are slightly undocumented, as follows:

* `on_ready` - when the player spawns in, these sounds will play **NOTE ⚠ THESE SOUNDS WILL NOT PLAY AS THEY ARE OVERRIDDEN BY PICKUP_WEAPON**
* `confirm_kill` - when a player shoots a ragdoll (dead body), this sound will play.
* `frag_out` - when a player throws a grenade/grenade-like object.
* `no_ammo` - played when a player tries to shoot a weapon with no ammo left in their primary clip.
* `take_damage` - there is a 1 in 5 chance this sound plays, when a player takes slight damage.

```lua
-- ...

local actiontable = {
["print_name"] = "Jim's Cool VOXes",
["description"] = "Jim's very awesome VOX pack.",
["actions"] = {
  ["on_ready"] = "pickup_weapon",
  ["pickup_weapon"] = { "sound/jims-cool-voxes/pickup1.wav", "sound/jims-cool-voxes/pickup2.wav" }
}
}

PVox:ImplementModule("jims-cool-voxes", function(_)
    return actiontable
end)
```

And just like that, you have made your first PVOX module! Keep in mind, there won't be errors when running it, because actions that aren't implemented simply don't play.

You can now run the game, Go to `Options > PVOX`, and in `PVOX`, you will now see your custom module in the presets tab.

## Registering Our Model

We have our VOX pack, we just have to register our sound pack now!

Doing that is easy, we can simply use the `RegisterPlayerModel` function that PVox provides.

```lua
-- registers the PM to our vox pack
-- now, when we restart and load into the game with the playermodel,
-- our vox back will show up and play.

PVox:RegisterPlayerModel("models/player/kleiner.mdl", "jims-cool-voxes")
```

And you've made your first PVOX Module. You can experiment with running modules on different actions, see the `PVOX_Inspect` module in the source code for more detail and a direction. You can try adding multiple sound files to one action, or adding more actions. The PVOX-world is your oyster.
