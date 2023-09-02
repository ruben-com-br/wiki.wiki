Sleep, pausar a execução no JS

```JavaScript
function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}
```