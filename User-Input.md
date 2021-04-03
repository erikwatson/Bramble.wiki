Bramble provides access to User Input through the created Game instance.

Instead of handling events, you have access function that returns the current state of each input device. You should call this function for each of the input types you care about at the beginning of your update function, store the result and make use of it from there. 

**All** Buttons share the same type and have access to the same properties, be they on a Mouse, a Keyboard or a Gamepad.

Additionally though, specific input devices will have unique properties - a Mouse will have a position for example. 

```js
const { game } = require('@erikwatson/bramble')
```

## Mouse
* position - { x, y }
* left - Button
* right - Button
* wheel - Button + { moved, direction }

```js
let mouse

game.setUpdate(dt => {
  mouse = game.getMouseState()

  if (mouse.left.justPressed) { ... }
  if (mouse.left.justReleased) { ... }
  if (mouse.position.x <= 100) { ... }
  if (mouse.position.y >= 100) { ... }
  if (mouse.wheel.moved) { ... }
})
```

## Keyboard
The keyboard has a Button state for each of the keys of a Keyboard. I won't list them all here. 

Each key is given a name which is used to access that keys Button state. You can find a list of all the available **names** [here](https://github.com/erikwatson/Bramble/blob/master/src/input/keys.ts). 

```js
let keyboard

game.setUpdate(dt => {
  keyboard = game.getKeyboardState()
  
  if (keyboard.A.pressed) { ... }
  if (keyboard.A.released) { ... }

  if (keyboard.A.justPressed) { ... }
  if (keyboard.A.justReleased) { ... }
})
```

## Gamepad

TODO 