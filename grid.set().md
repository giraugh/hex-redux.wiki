__Accepts a hex and value. Creates a copy of the grid and changes the equivalent hex's value to be this value, then returns the new grid.__

### Arguments
##### grid.set(hex, value) -> Grid
- ___hex___: The hex to change on the new board. Value is ignored.
- ___value___: The value to change on the new board.

### Example
```javascript
let g = grid.take(grid.get(0, 0), 'red')
console.log(g.get(0, 0).value) // produces 'red'
console.log(grid.get(0, 0).value) // produces original value
```

### Note
grid.take() _WILL_ update the value on the new board if the current value is 'neutral'. If you don't want to change the value regardless then use grid.take().