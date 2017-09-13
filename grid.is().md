__Returns a function which can be used to filter for hexs with a specific value.__

### Arguments
##### grid.is(value) -> Hex -> Boolean
- ___value___: The value to filter for

### Example
```javascript
let red = grid.all()
 .filter(grid.is('red'))

console.log(red)
```