Data is simply saved to and loaded from the Web Browsers Local Storage. 

## Save Data

```js
const key = 'high-score'
const value = 56

storage.save(key, value)
```

## Load Data 

```js
const highScore = storage.load('high-score')
```

## Delete Data 

```js
storage.delete('high-score')
```

## Clear Saves

```js
storage.clear()
```