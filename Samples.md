## Default (Random)

```javascript
return class RedBot extends Bot {
    main(grid) {
        // Get all hexs
        let all = grid.all()
        // Filter for those that are empty
        let empty = all.filter(grid.is_empty)
        // Use lodash to get a random one
        return _.sample(empty)
    }
}
```

## Line
Draws a line of tiles from left to right. Simple, but not guaranteed to complete a given turn. Only picks tiles in the top row.

```javascript
return class Line extends Bot {
    main(grid) {
        // Get all the tiles in the top row
        let row = grid.row(0);
        
        // Find the tiles that are empty from the top row
        let emptyTiles = row.filter(grid.is_empty);
        
        // Take the first empty tile
        return emptyTiles[0];
    }
}
```

## Sink
Picks the furthest tile connected to the starting edge.

Check out [Arrow functions](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/Arrow_functions), [Array.prototype.filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter), [Array.prototype.reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce), [Array.prototype.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), [Function.prototype.bind](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_objects/Function/bind) [_.flatten](https://lodash.com/docs/4.17.4#flatten) and [_.sample](https://lodash.com/docs/4.17.4#sample) for info on how it works.

Normal JS
```javascript
return class Sink extends Bot {

  main (grid) {
    // Get all hexs
    let all = grid.all()

    // Filter for our colour
    let ourTiles = all.filter((h) => h.value === this.colour)

    // If we don't have any then return a random one in the first column or row
    if (ourTiles.length === 0) {
        if(this.colour == 'red'){
            return _.sample(grid.column(0))
        }else{
            return _.sample(grid.row(0))
        }
    } else {
      // Get all of our tile's neighbours
      let neighbours = _.flatten(ourTiles.map(
        grid.neighbours
      ));
      
      // Filter for empty neighbours
      let emptyNeighbours = neighbours.filter(grid.is_empty)

      // Find the furthest neighbour
      let furthestNeighbour = emptyNeighbours.reduce((a, b) => {
          if(this.colour == 'red'){
            if (a.x > b.x) {
              return a
            } else {
              return b
            }
          }else{
              if (a.y > b.y) {
              return a
            } else {
              return b
            }
          }
        
      }, grid.get(0, 0))

      // Return it!
      return furthestNeighbour;
    }
  }
}
```

One statement
```javascript
return class StatBot extends Bot {
    /* 
        ------------------------------------
        StatBot by retroverse
        ------------------------------------
    
        A navigating bot with only one statement of code.
        Inspired by functional and the bot featured in
        this github issue: 
        https://github.com/retroverse/hex-redux/issues/21
    
    */
    main(grid) {
        return grid.all()
            .filter(h => h.value === this.colour)
            .length === 0 
                ? _.sample(
                    this.colour == 'red' 
                        ? grid.column(0)
                        : grid.row(0)
                    )
                : grid.all()
                    .filter(h => h.value === this.colour)
                    .map(grid.neighbours)
                    .reduce((a, b) => a.concat(b))
                    .filter(grid.is_empty)
                    .reduce(
                        this.colour === 'red'
                            ? (a, b) => a.x > b.x ? a : b
                            : (a, b) => a.y > b.y ? a : b
                    )
            
    }
}
```