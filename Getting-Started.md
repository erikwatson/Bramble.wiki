## Installing Bramble

TODO 


## Setting up a new Bramble Project

```html
<!-- index.html -->
<html>
  <head></head>
  <body>
    <div id="container" />
    <script src="./bramble.min.js"></script>
    <script src="./game.js"></script>
  </body>
</html>
```

```js
// game.js
const container = document.querySelector('#container')
const game = Bramble.game.create()

game.setSize(1280, 720)
game.attachTo(container)

game.setUpdate(dt => {})
game.setRender(gfx => {})

game.start()
```