__Returns an array of all hex's in a given row.__

### Arguments
##### grid.row(n) -> [Hex, Hex, ...]
- ___n___: The number of the row to get. Starts at zero.

### Example
```javascript
let firstRow = grid.row(0)
let firstHex = firstRow[0]
console.log(firstHex)
```