__A utility class for making bridges.__

### Constructor
##### new Hex(start, end) -> Hex
- ___start___: The first hex of the bridge.
- ___end___: The second hex of the bridge.

### Public Properties
- ___start___: The first hex of the bridge.
- ___end___: The second hex of the bridge.

### Public Methods
##### positions(grid) -> [Hex, Hex]
- ___grid___: The grid to pull the positions from.

### Public Static Methods
##### is(h1, h2) -> Boolean
Returns whether the given hexs form a bridge.
- ___start___: The first hex of the bridge.
- ___end___: The second hex of the bridge.

### Example
```javascript
let myBridge = new Bridge(
  grid.get(0, 0),
  grid.get(1, 1)
)
console.log(myBridge.positions())
```