__Returns whether two given hex's have opposite colours. Returns false if either value is `neutral`.__

### Arguments
`grid.is_opposite(h, o) => Boolean`
- ___h___: The hex to test
- ___o___: The other hex to test

`grid.is_opposite(v1, v2) => Boolean`
- ___v1___: The value to compare
- ___v2___: The other value to compare

### Example
```javascript
let hex1 = grid.get(0, 0)
let hex2 = grid.get(0, 1)
let areOpposite = grid.is_opposite(hex1, hex2)
console.log(areOpposite)
```