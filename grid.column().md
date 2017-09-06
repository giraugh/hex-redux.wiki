__Returns an array of all hex's in a given column.__

### Arguments
##### grid.column(n) -> [Hex, Hex, ...]
- ___n___: The number of the column to get. Starts at zero.

### Example
```javascript
let firstColumn = grid.column(0)
let firstHex = firstColumn[0]
console.log(firstHex)
```