__Returns a function which can be used to filter for hexs without a specific value.__

### Arguments
##### grid.isnt(value) -> Hex -> Boolean
- ___value___: The value to filter against

### Example
```javascript
let notRed = grid.all()
 .filter(grid.isnt('red'))

console.log(notRed)
```