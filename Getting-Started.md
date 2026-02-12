## Installing Bramble

Install Bramble via NPM with one of these commands. 
If you're unsure, use the first one.

  * `npm install @erikwatson/bramble`
  * `yarn add @erikwatson/bramble`
  * `pnpm add @erikwatson/bramble`


## Setting up a new Bramble Project

Bramble needs to be attached to some element on the page. In this example we have made a div with an id of `container`, but you can call it anything you want as long as you update the querySelector. 

```html
<!-- index.html -->
<html>
  <head></head>
  <body>
    <div id="container"></div>
    <script src="./game.js"></script>
  </body>
</html>
```

```js
// game.js
const { game } = require('@erikwatson/bramble')

const container = document.querySelector('#container')
const game = game.create()

game.setSize(1280, 720)
game.attachTo(container)

game.setUpdate(({ dt, input, sfx, assets }) => {})
game.setRender(({ gfx, assets }) => {})

game.start()
```