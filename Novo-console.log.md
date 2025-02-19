```js
function c(obj) {
  if (typeof obj !== 'object'){
    console.log("c: ", obj)
    return
  } 
  for (let [nome, valor] of Object.entries(obj)) {
    console.log(`${nome}, ${JSON.stringify(valor)}`);
  }
}
```

```js
// variavel comum
c(variavel)

// variavel objeto/json
c({variavel})
```