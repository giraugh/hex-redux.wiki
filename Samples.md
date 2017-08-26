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