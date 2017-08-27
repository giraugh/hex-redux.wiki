__Returns whether two given hex's have opposite colours.__

### Arguments
##### grid.is_blue(h, o)
- ___h___: The hex to test
- ___o___: The other hex to test

### Example
```javascript
let hex1 = grid.get(0, 0)
let hex2 = grid.get(0, 1)
let areOpposite = grid.is_opposite(hex1, hex2)
console.log(areOpposite)
```