*Relevant files: [cutscene.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/game/cutscene.lua), [worldcutscene.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/game/world/worldcutscene.lua), [battlecutscene.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/game/battle/battlecutscene.lua), [text.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/objects/text.lua), [dialoguetext.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/objects/dialoguetext.lua)*

# Making a Cutscene

Cutscenes are ways to make scripted events play out in a controlled manner. They can be used in either battles or the overworld. Battle cutscenes go in `scripts/battle/cutscenes`, and overworld cutscenes go in `scripts/world/cutscenes`.

Cutscene files can be made one of 2 ways. The first is to return a function that takes `cutscene` as an argument. The `cutscene` variable refers to the current Cutscene instance for the function, and is what would be used to execute actions. An example of this type of cutscene would be:

```lua
return function(cutscene)
  cutscene:wait(1) -- waits 1 second
  -- cutscene ends
end
```

The second way to make a cutscene is to return a table, with indexes referring to cutscene IDs (elaborated on later), and the values each being a function similar to the one above. This is useful for defining many cutscenes within one file, so you don't have to make a new file for each one. An example of this type would be:

```lua
return {
  id_a = function(cutscene)
    cutscene:wait() -- waits 1 frame
    cutscene:endCutscene() -- ends the cutscene manually
  end,
  id_b = function(cutscene, var) -- cutscenes can have arguments passed into them
    cutscene:wait(var)
  end
}
```

Cutscenes have several variables and functions available to them, as well as special functions depending on whether the cutscene is an overworld cutscene or a battle cutscene.

### Common

`finished_callback`: A function that, if defined, will be called when the cutscene ends.  

`wait(seconds)`: If `seconds` is a number, pause the cutscene for the specified amount of seconds. If `seconds` is a function, then it will wait until the function ends, if the function supports this. Some cutscene functions will return functions to define how long they last; passing these functions into `wait()` will pause the cutscene until the function is done. If such a function returns a wait function and additional values, then `wait()` will return the additional values when it completes. For example, the overworld cutscene `choicer()` function returns a function that waits for the choice, and the value that was chosen; thus, `choice = cutscene:wait(cutscene:choicer(...))` will retrieve the value chosen once a choice is made.  
`pause()`: Pauses the cutscene indefinitely.  
`resume()`: Resumes the cutscene if it was paused.  
`after(func, replace)`: Defines a callback to be called when the cutscene ends, adding onto previously defined callbacks. If `replace` is true, however, it will remove all previously defined callbacks.  
`endCutscene()`: Ends the cutscene.  

### Overworld

`textbox`: Refers to the current Textbox instance if there is one.  
`choicebox`: Refers to the current Choicebox instance if there is one.  
`choice`: Refers to the number of the last choice made in a Choicebox.  
`camera_target`: A table of 2 values, referring to the position the camera should be panning to. Should not be set directly, see `panTo()` below.  

`getCharacter(id, index)`: Gets a Character with the specified ID. If `index` is defined, then it will return the `index`th number of that type of character (eg. if you have 3 Ralseis in your party and you call `cutscene:getCharacter("ralsei", 2)`, it will return the second Ralsei).  
`getMarker(name)`: Gets a marker with the specified name. See [Overworld](Overworld#markers) for more details.  
`detachFollowers()`: Makes followers stop following the party leader.  
`attachFollowers(return_speed, facing)`: Makes followers start following the party leader, approaching their positions at `return_speed`, and facing in the direction specified by `facing` afterwards, if defined. Returns a function to wait until the followers reach their intended positions.  
`resetSprites()`: Resets the sprites of all party members.  
`resetSprite(chara)`: Resets the sprite of the specified character, where `chara` is either a string referring to a party member ID, or a Character instance.  
`look(chara, dir)`: Makes the character face in the direction specified.  
`walkTo(chara, x, y, speed, facing)`: Makes the character walk towards the specified coordinates. Returns a function to wait until the character reaches their intended position.  
`setSprite(chara, sprite, speed)`: Sets the character's sprite to the specified path. If `speed` is defined, play the sprite's animation (automatically looping).  
`setAnimation(chara, anim)`: Sets the character's sprite to the specified animation (see `setAnimation()` for [sprites](Asset-Management#sprites-and-the-sprite-object) for detail about the animation argument). Returns a function that waits until the animation is finished, if it doesn't loop.  
`spin(chara, speed)`: Spins the character.  
`slideTo(chara, x, y, speed)`: Moves the character to the specified coordinates without changing facing direction. Returns a function that waits until the character reaches their intended position.  
`shakeCharacter(chara, x, y)`: Shakes the character. Returns a function that waits until the character stops shaking.  
`shakeCamera(x, y)`: Shakes the camera. Returns a function that waits until the camera stops shaking.  
`detachCamera()`: Makes the camera stop following the party leader.  
`attachCamera(time)`: Makes the camera reattach to the party leader, panning to them. Returns a function that waits until the camera finishes panning.  
`attackCameraImmediate()`: Immediately attaches the camera to follow the party leader.  
`panTo(...)`: Pans the camera. The function takes multiple possible kinds of arguments:
* If the first two arguments are numbers, it will pan to the specified coordinates.  
* If the first argument is a string, it will pan to a marker with that name.  
* If the first argument is a Character instance, it will pan to that character.  

The argument after the previously used arguments refers to the time it will take for the camera to pan to its target, and the argument after that will be a function that gets called when the camera reaches its destination. Returns a function that will wait until the camera reaches its destination.  
`setSpeaker(actor)`: Sets the specified actor to be the current speaker, used for textboxes. `actor` can refer to either an actor ID, a Character instance, or an actor's data.  
`text(text, portrait, actor, options)`: Creates a textbox. Optionally, `portrait` refers to the sprite used for the textbox, `actor` refers to the actor that is speaking, and `options` is a table of extra information the textbox uses. `options` can contain the following fields:
* `top`: If true, makes the textbox spawn at the top of the screen.  
* `reactions`: A table of tables, each containing data to spawn a smaller dialogue within the current one. Each table defines the actor and face sprite used, the x and y positions of the face, and the dialogue, in that order. x and y can be strings as well, referring to existing positions; x can be `left`, `leftmid`, `mid`, `middle`, `rightmid`, or `right`, and y can be `top`, `mid`, `middle`, `bottommid`, and `bottom`. Must be used in combination with a `react` text command (see [In-text Commands](Cutscenes#in-text-commands) below for more detail.)  
* `wait`: If false, the cutscene will return a function that waits until the textbox is continued, and the Textbox instance used.  
* `x`, `y`: If there's a portrait, `x` and `y` will offset the portrait's coordinates.  
* `advance`: If false, the player will be unable to advance the textbox themself.  
* `auto`: If true, the textbox will automatically advance when it finishes.  

If `options.wait` is either not defined or true, then the cutscene will automatically pause until the text is continued.  
`choicer(choices, options)`: Creates a textbox with choices. `choices` is a table of strings, referring to each option available, and `options` is a table of extra information, able to define `top` and `wait` similar to `text()`. Returns a function that waits until a choice is made, and the numerical index of the choice that was chosen.  
`encounter(encounter, transition, enemy)`: Starts an [encounter](Encounters), and automatically pauses the cutscene until the encounter is finished. `encounter` can be either the ID of an encounter or an existing Encounter instance, `transition` is an optional boolean determining whether the game should transition into the encounter or start it immediately (defaulting to true), and `enemy` is an optional [ChaserEnemy instance](World-Objects#events) that will be moved to its starting position in the specified encounter.  

### Battle

`getCharacter(id)`: Returns either a PartyBattler or an EnemyBattler with the specified ID.  
`getEnemies(id)`: Returns a table of all EnemyBattlers that match the specified ID.  
`getUser()`: Returns the user of the current action, if one is being performed.  
`getTarget()`: Returns the target of the current action, if one is being performed.  
`resetSprites()`: Resets the sprites of all party members and enemies.  
`setSprite(chara, sprite, speed)`: Sets the character's sprite to the specified path. `chara` is either a string referring to a party member or enemy ID, or a PartyBattler or EnemyBattler instance.  
`setAnimation(chara, anim)`: Sets the battler's sprite to the specified animation (see `setAnimation()` for [sprites](Asset-Management#sprites-and-the-sprite-object) for detail about the animation argument). Returns a function that waits until the animation is finished, if it doesn't loop.  
`moveTo(chara, x, y, speed)`: Moves the battler to the specified position. Returns a function that waits until the battler reaches their intended position.  
`shakeCharacter(chara, x, y)`: Shakes the battler. Returns a function that waits until the character stops shaking.  
`shakeCamera(shake)`: Shakes the camera. Returns a function that waits until the camera stops shaking.  
`setSpeaker(actor)`: Sets the specified actor to be the current speaker, used for textboxes (not for enemy dialogue).  
`text(text, portrait, actor, options)`: Creates a textbox. Optionally, `portrait` refers to the sprite used for the textbox, `actor` refers to the actor that is speaking, and `options` is a table of extra information the textbox uses. `options` can contain the following fields:
* `faces`: A table of tables, each containing data to spawn a smaller dialogue within the current one.  
* `wait`: If false, the cutscene will pause indefinitely when the textbox spawns.  

If `options.wait` is either not defined or true, then return a function that waits until the textbox is continued.  

# Starting Cutscenes

Cutscenes are started by calling specific functions from either `Game.world` or `Game.battle`, depending on the type of cutscene. The functions that start cutscenes are:

`World:startCutscene(group, id, ...)`: Starts a cutscene. `group` refers to the file path for the cutscene file, relative to `scripts/world/cutscenes`. If that file has multiple functions within it, then `id` refers to the specific cutscene ID; otherwise, `id` is treated as part of `...`. `...` will be passed into the cutscene function as arguments.  
`World:showText(text, after)`: Starts a cutscene that spawns textboxes. `text` is either a string, or a table of strings, of the dialogue to show. `after` is a function that, if defined, will be run after the cutscene.  
`Battle:startCutscene(group, id, ...)`: Starts a cutscene relative to `scripts/battle/cutscenes`, same as `World:startCutscene()`.  
`Battle:startActCutscene(group, id, dont_finish)`: Starts a cutscene that will set the state to the next action when finished, passing in the current action user and target into the cutscene function. By default, `dont_finish` is false, which will cause the current action to finish properly when the cutscene ends as well.  

When starting a Battle cutscene, it will automatically call `Battle:setState("CUTSCENE")` upon starting, and when the cutscene ends it will set the state to the correct next state or what the state was before, via `cutscene:after()`. This causes the battle to temporarily pause the current state until the cutscene is finished. If you need to set the battle to a specific state once the cutscene is done, you'll need to call `cutscene:after()` with a function that sets the battle state, and with `replace` being true as to override the automatic state setting.

# The Text Object

TO-DO

# In-text commands

When making text in Kristal, you're able to input commands directly within the string, with the format of `[command:argument]`. These commands will affect all characters after their use. Some of these commands function anywhere, while others only function within textbox dialogue.

### Common

`color`: Changes the color of the text. Accepts 3 types of arguments:
* A string representing a color name. Valid color names are `red`, `blue`, `yellow`, `green`, `white`, `black`, `purple`, `maroon`, `pink`, and `lime`.  
* `reset`, which resets text color back to normal.  
* `#ffffff` or any hex code. The `#` is optional.  

`style`: Changes the style of the text. The available styles are:
* `none`: Text with no special effects.  
* `menu`: Text with a black shadow effect.  
* `dark`: Text with a gradient shadow effect, and a gradient for its color if color is not white. Used for all cutscene text by default.  
* `dark_menu`: Text with a dark purple shadow effect.  
* `GONER`: Text with a glowy outline.  

`shake`: Makes the text shake. The argument is the intensity of the shaking.  

### Dialogue

`speed`: Affects how fast the text progresses. The argument is a multiplier to default speed (`[speed:1]` resets the dialog's speed to normal).  
`instant`: Makes the textbox advance immediately. Takes no arguments.  
`stopinstant`: Stops the textbox from advancing immediately if `instant` was called earlier. Takes no arguments.  
`wait`: Pauses the text progressing. The argument is the number of characters to wait; in other words, it pauses for as long as it would take to type x characters at the current speed.  
`voice`: Changes the voice sound used for the text. Accepts 3 types of arguments:
* A string representing the path to a sound effect.  
* `none`, which makes the text not play any sound.  
* `reset`, which makes the text play the sound associated with its character.  

`react`: Adds a mini dialogue to the textbox. The argument is the index of which face to use when `reactions` is defined for the text.  
`noskip`: Determines whether the player is allowed to skip the text. The argument refers to whether to enable or disable the command.  
`spacing`: Determines the spacing between letters for the text. The argument is the number of pixels between characters.  