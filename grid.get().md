__Gets a hex from the grid.__

### Return Type
Hex

### Arguments
##### grid.get(x, y)
- ___x___: The x position of the hex to get.
- ___y___: The y position of the hex to get.
- ___isSilent___: Whether out-of-bounds errors should be silenced.

##### grid.get(h)
- ___h___: The hex to get. (just returns this argument)

### Example
```javascript
let hex = grid.get(0, 0)
console.log(hex.value)
```