# grid.get()
__Gets a hex from the grid.__

### Arguments
- ___x___: The x position of the hex to get.
- ___y___: The y position of the hex to get.
- ___isSilent___: Whether out-of-bounds errors should be silenced.

### Example
```javascript
let hex = grid.get(0, 0)
console.log(hex.value)
```