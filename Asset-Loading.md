Assets can be loaded in via `Bramble.assets`, each type of asset is loaded in via a dedicated function. These loading functions are essentially just Promises with some conveniences. The Image loader returns the image as a HTML Image Element, the Terrain loader builds a usable Terrain object, etc.

```js
const { assets } = require('@erikwatson/bramble')
```

## Load a Text File

### Single File 
```js
assets
  .loadText('./path/to/text.txt')
  .then(txt => console.log(txt))
  .catch(err => console.error(err))
```

### Multiple Files 
```js
const filePaths = [
  './path/to/a.txt', 
  './path/to/b.txt', 
  './path/to/c.txt'
]

assets
  .loadAllText(filePaths)
  .then(files => {
    files.forEach(txt => {
      console.log(txt)
    })
  })
  .catch(err => console.error(err))
```

## Load an Image

### Single File 
```js
assets
  .loadImage('./path/to/img.png')
  .then(img => console.log(img))
  .catch(err => console.error(err))
```

### Multiple Files 
```js
const filePaths = [
  './path/to/a.png', 
  './path/to/b.png', 
  './path/to/c.png'
]

assets
  .loadAllImages(filePaths)
  .then(files => {
    files.forEach(img => {
      console.log(img)
    })
  })
  .catch(err => console.error(err))
```

## Load Music

TODO

## Load Sound Effects 

TODO

## Load Terrain

TODO

## Load Level

TODO