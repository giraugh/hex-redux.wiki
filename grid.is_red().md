__Returns whether a given hex is red.__

### Arguments
##### grid.is_red(x, y) -> Boolean
- ___x___: The x position of the hex to test
- ___y___: The y position of the hex to test.
##### grid.is_red(h) -> Boolean
- ___h___: The hex to test

### Example
```javascript
let hex = grid.get(0, 0)
let isRed = grid.is_red(hex)
console.log(isRed)
```