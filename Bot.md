__The class that all hex bots extend.__

### Constructor
`new Bot(colour) => Bot`
- ___colour___: The colour of the bots team.

### Public Properties
- ___colour___: The colour of the bots team.

### Public Methods
`init() => null`

`main(grid) => Hex`
- ___grid___: The grid to pass to the bot.

### Example
```javascript
class MyBot extends Bot {
 init () {
  // Initialize the bot
 }

 main (grid) {
  // Do logic and return a Hex
 }
}
```