## Installing Bramble

It's not on there yet, but you will be able to install Bramble via NPM with either of these commands
  * `npm install @erikwatson/bramble`
  * `yarn add @erikwatson/bramble`


## Setting up a new Bramble Project

Your Bramble game will need to be attatched to some element on your page. In this example we make a div with an id of `container`, it'll work just fine.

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