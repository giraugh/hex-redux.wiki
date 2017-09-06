__Returns whether a given hex is blue.__

### Arguments
##### grid.is_blue(x, y) -> Boolean
- ___x___: The x position of the hex to test
- ___y___: The y position of the hex to test.
##### grid.is_blue(h) -> Boolean
- ___h___: The hex to test

### Example
```javascript
let hex = grid.get(0, 0)
let isBlue = grid.is_blue(hex)
console.log(isBlue)
```