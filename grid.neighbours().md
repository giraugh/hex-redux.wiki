__Returns an array of all neighbours of a given hex.__

### Arguments
##### grid.neighbours(x, y)
- ___x___: The x position of the hex to get the neighbours of.
- ___y___: The y position of the hex to get the neighbours of.
##### grid.neighbours(h)
- ___h___: The hex to get the neighbours of.

### Example
```javascript
let hex = grid.get(0, 0)
let neighbours = grid.neighbours(hex)
let firstNeighbour = neighbours[0]
console.log(firstNeighbour)
```