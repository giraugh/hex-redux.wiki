__Gets whether two hex's are neighbours__

### Arguments
##### grid.is_neighbour(x1, y1, x2, y2) -> Boolean
- ___x1___: The x position of the first hex.
- ___y1___: The y position of the first hex.
- ___x2___: The x position of the second hex.
- ___y2___: The y position of the second hex.

##### grid.is_neighbour(x1, y1, x2, y2) -> Boolean
- ___h1___: The first hex.
- ___h2___: The second hex.

### Example
```javascript
let hex1 = grid.get(0, 0)
let hex2 = grid.get(0, 1)
let areNeighbours = grid.is_neighbour(hex1, hex2)
console.log(areNeighbours)
```