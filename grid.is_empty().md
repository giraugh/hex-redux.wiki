__Returns whether a given hex is empty. Also known as grid.is_neutral__

### Arguments
##### grid.is_empty(x, y) -> Boolean
- ___x___: The x position of the hex to test
- ___y___: The y position of the hex to test.
##### grid.is_empty(h) -> Boolean
- ___h___: The hex to test

### Example
```javascript
let hex = grid.get(0, 0)
let isEmpty = grid.is_empty(hex)
console.log(isEmpty)
```