When you set up a new Bramble game, during setup, you will specify a Render Function. 

This function takes as it's only parameter a Graphics object that you will use to perform drawing operations. 

```js
game.setRender(gfx => {
  // draw here with gfx
})
```

## Index 

* [Clear](#clear)
  * [Clear the Whole Screen](#clear-the-whole-screen)
  * [Clear a Section](#clear-a-section-of-the-screen)
* [Lines](#lines)
* [Circles](#circles)
* [Squares](#squares)
* [Rectangles](#rectangles)
* [Images](#images)
  * [Whole Image](#display-a-whole-image)
  * [Part of Image](#display-just-a-part-of-an-image)
* [Sprites](#sprites)
* [Terrain](#terrain)

## Clear

### Clear the whole screen 

```js
gfx.clear() // to black by default  
gfx.clear('red') // to red 
gfx.clear('#339966') // to a hex colour 
```

### Clear a section of the screen 

```js
const rect = { x: 10, y: 10, width: 100, height: 100 }

gfx.clearRect(rect) // to black 
gfx.clearRect(rect, 'red') // to red 
gfx.clearRect(rect, '#339966') // to a hex colour 
```

## Lines

Lines take an options object. These options are all set to various defaults, but you can override them selectively by passing in a new options object.

```js
// default line options 
{
  width: 1,
  colour: '#FFFFFF',
  opacity: 1
}
```

```js
const from = { x: 0, y: 0 }
const to = { x: 250, y: 250 }

gfx.line(from, to) // default thin black line 
gfx.line(from, to, { width: 4 }) // thicker black line 
gfx.line(from, to, { colour: 'red' }) // thin red line 
gfx.line(from, to, { width: 4, colour: '#339966' }) // thick line, coloured to a hex value 
```

## Circles

Circles take an options object. These options are all set to various defaults, but you can override them selectively by passing in a new options object. 

```js
// default circle options 
{
  fill: {
    colour: '#000000',
    opacity: 1
  },
  line: {
    colour: '#ffffff',
    opacity: 1,
    width: 1
  }
}
```

```js
const position = { x: 250, 250 }
const radius = 50

gfx.circle(position, radius) // default circle 
gfx.circle(position, radius, {
  fill: { colour: 'red' }
})
gfx.circle(position, radius, {
  line: { width: 10 },
  fill: { opacity: 0.5 }
})
```

## Squares

Squares take an options object. These options are all set to various defaults, but you can override them selectively by passing in a new options object. 

```js
// default square options 
{
  fill: {
    colour: '#000000',
    opacity: 1
  },
  line: {
    width: 1,
    colour: '#ffffff',
    opacity: 1
  }
}
```

```js
const position = { x: 100, y: 100 }
const size = 150

gfx.square(position, size)
gfx.square(position, size, { 
  fill: { 
    colour: 'red' 
  } 
})
gfx.square(position, size, { 
  line: { 
    opacity: 0.5, 
    colour: 'blue' 
  }, 

  fill: { opacity: 0.5 } 
})
```

## Rectangles

Rectangles take an options object. These options are all set to various defaults, but you can override them selectively by passing in a new options object. 

```js
// default rectangle options 
{
  fill: {
    colour: '#000000',
    opacity: 1
  },
  line: {
    width: 1,
    colour: '#ffffff',
    opacity: 1
  }
}
```

```js
const rectangle = { x: 100, y: 100, width: 400, height: 100 }

gfx.rect(rectangle)
gfx.rect(rectangle, {
  fill: { alpha: 0 }
})
gfx.rect(rectangle, {
  line: { colour: 'red' }
})
```

## Images

Images should be loaded into the project using `assets.loadImage`, store the resulting image somewhere. 

### Display a whole Image 

```js
const image // I assume you've already loaded an image with the asset loader and are holding it here 
const position = { x: 0, y: 0 }

gfx.image(image, position) // draw the image at it's full size 
gfx.image(image, position, { width: 100, height: 100 }) // draw the image at a specific size 
```

### Display just a part of an Image 

```js
const image // I assume you've already loaded an image with the asset loader and are holding it here 

const position = { x: 0, y: 0 } // where to put the output image 
const size = { width: 500, height: 500 } // the size of the output image

const subPosition = { x: 250, y: 250 } // the position to sample the image from
const subSize = { width: 750, height: 750 } // how much of the image to take 

gfx.subImage(image, position, size, subPosition, subSize)  
```

## Sprites

TODO 

## Terrain

TODO 