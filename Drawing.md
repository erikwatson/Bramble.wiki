When you set up a new Bramble game, during setup, you will specify a Render Function.

This function takes as it's only parameter a Graphics object that you will use to perform drawing operations.

```js
game.setRender(({ gfx }}) => {
  // draw here with gfx
});
```

## Index

- [Clear](#clear)
  - [Clear the Whole Screen](#clear-the-whole-screen)
  - [Clear a Section](#clear-a-section-of-the-screen)
- [Text](#text)
- [Shapes](#shapes)
  - [Lines](#lines)
  - [Curves](#curves)
  - [Circles](#circles)
  - [Squares](#squares)
  - [Rectangles](#rectangles)
- [Images](#images)
  - [Whole Image](#display-a-whole-image)
  - [Part of Image](#display-just-a-part-of-an-image)
- [Effects](#effects)
  - [Shadow](#shadow)
  - [Dodge](#dodge)
  - [Overlay](#overlay)
  - [Transparency](#transparency)
  - [Multiply](#multiply)
  - [Screen](#screen)
  - [Blur](#blur)
  - [Colour Shift](#colour-shift)
  - [Stroke Glow](#stroke-glow)
- [Transforms](#transforms)
  - [Rotation](#rotation)
  - [Transform](#transform)
  - [Scale](#scale)


## Clear

### Clear the whole screen

```js
gfx.clear(); // to black by default
gfx.clear("red"); // to red
gfx.clear("#339966"); // to a hex colour
```

### Clear a section of the screen

```js
const rect = { x: 10, y: 10, width: 100, height: 100 };

gfx.clearRect(rect); // to black
gfx.clearRect(rect, "red"); // to red
gfx.clearRect(rect, "#339966"); // to a hex colour
```

## Shapes

### Lines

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
const from = { x: 0, y: 0 };
const to = { x: 250, y: 250 };

gfx.line(from, to); // default thin black line
gfx.line(from, to, { width: 4 }); // thicker black line
gfx.line(from, to, { colour: "red" }); // thin red line
gfx.line(from, to, { width: 4, colour: "#339966" }); // thick line, coloured to a hex value
```

### Curves

Curves take an options object. These options are all set to various defaults, but you can override them selectively by passing in a new options object.

```js
gfx.curve(
  { x: 0, y: 50 },
  { x: 100, y: 50 },
  { cp1: { x: 25, y: 0 }, cp2: { x: 75, y: 100 } },
  { width: 6, colour: "white" },
);
```

### Circles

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

### Squares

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
const position = { x: 100, y: 100 };
const size = 150;

gfx.square(position, size);
gfx.square(position, size, {
  fill: {
    colour: "red",
  },
});
gfx.square(position, size, {
  line: {
    opacity: 0.5,
    colour: "blue",
  },

  fill: { opacity: 0.5 },
});
```

### Rectangles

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
const rectangle = { x: 100, y: 100, width: 400, height: 100 };

gfx.rect(rectangle);
gfx.rect(rectangle, {
  fill: { alpha: 0 },
});
gfx.rect(rectangle, {
  line: { colour: "red" },
});
```

## Images

Images should be loaded into the project using `assets.loadImage`, store the resulting image somewhere.

### Display a whole Image

```js
const image; // I assume you've already loaded an image with the asset loader and are holding it here
const position = { x: 0, y: 0 };

gfx.image(image, position); // draw the image at it's full size
gfx.image(image, position, { width: 100, height: 100 }); // draw the image at a specific size
```

### Display just a part of an Image

```js
const image; // I assume you've already loaded an image with the asset loader and are holding it here

const position = { x: 0, y: 0 }; // where to put the output image
const size = { width: 500, height: 500 }; // the size of the output image

const subPosition = { x: 250, y: 250 }; // the position to sample the image from
const subSize = { width: 750, height: 750 }; // how much of the image to take

gfx.subImage(image, position, size, subPosition, subSize);
```

# Text

```js
gfx.text({ x: 22, y: 40 }, "Hello");
gfx.text({ x: 22, y: 40 }, "Hello", {
  colour: "red",
});
gfx.text({ x: 22, y: 40 }, "Hello", {
  size: "16pt",
  family: "serif",
  color: "black",
});
```

## Effects

### Shadow

```js
gfx.shadow(() => {
  gfx.circle({ x: 50, y: 50 }, 25);
});
```

### Dodge

```js
gfx.clear("#663399");

// darker base makes highlights pop more
gfx.square({ x: 12, y: 12 }, 50, {
  fill: { colour: "rgb(20, 20, 80)" },
  line: { width: 0 },
});

// brighter source for stronger dodge
gfx.dodge(() => {
  gfx.square({ x: 38, y: 38 }, 50, {
    fill: { colour: "rgb(150, 150, 150)" }, // bright grey
    line: { width: 0 },
  });
});
```

### Overlay

```js
gfx.rect(
  { x: 15, y: 15, width: 50, height: 50 },
  { fill: { colour: "green" } },
);

gfx.overlay(() => {
  gfx.circle({ x: 65, y: 65 }, 25, { fill: { colour: "white" } });
});
```

### Transparency

```js
gfx.transparency(() => {
  gfx.circle({ x: 65, y: 65 }, 25);
}, 0.25);
```

# Multiply

```js
gfx.multiply(() => {
  gfx.circle({ x: 50, y: 50 }, 30);
});
```

# Screen

```js
gfx.screen(() => {
  gfx.circle({ x: 50, y: 50 }, 30);
});
```

# Blur

```js
const amount = 8;
gfx.blur(() => {
  gfx.circle({ x: 50, y: 50 }, 30);
}, amount);
```

# Colour Shift

```js
gfx.colourShift(
  () => {
    gfx.circle({ x: 35, y: 35 }, 25, {
      fill: { colour: "red" },
      line: { width: 0 },
    });
  },
  { hue: 90, saturate: 0 },
);
```

# Stroke Glow

```js
gfx.strokeGlow(
  () => {
    gfx.circle({ x: 50, y: 50 }, 25, {
      fill: { colour: "white" },
      line: { colour: "cyan", width: 4 },
    });
  },
  { color: "cyan", blur: 8 },
);
```


## Transforms

### Rotation

```js
gfx.rotation(() => {
  gfx.square({ x: 65, y: 65 }, 25);
}, 0.25);
```

### Transform

```js

```

### Scale

```js

```

