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
Draws a line of tiles from left to right. Simple, but not safe. Only picks tiles in the top row.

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

## StatBot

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
                    .map(grid.neighbours.bind(grid))
                    .reduce((a, b) => a.concat(b))
                    .filter(grid.is_empty)
                    .reduce(
                        this.colour === 'red'
                            ? (a, b) => a.x > b.x ? a : b
                            : (a, b) => a.y > b.y ? a : b
                    )
            
    }
}
``