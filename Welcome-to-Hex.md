Hex is a game where players take it in turns to take tiles from a grid of hexagons. The aim of the game is to connect two opposite sides of the grid.

- Player 1, or Red, has to connect the left and right sides
- Player 2, or Blue, has to connect the top and bottom sides

The twist is, you have to program a bot in Javascript to play the game for you!

## Getting Started
It's recommended that you have had some experience with Javascript before attempting Hex, as this isn't a tutorial on how to use it. However, if you are unfamiliar with JS, there are some good tutorials at [W3 Schools](https://www.w3schools.com/js/).

Hex-Redux heavily utilizes the functional programming paradigm. It is not necessary to understand functional programming to write your own bots, but will be useful if you wish to write your bot as cleanly as possible. There are some [great youtube videos](https://www.youtube.com/watch?v=BMUiFMZr7vk) by [__funfunfunction__](https://www.youtube.com/channel/UCO1cgjhGzsSYb1rsB4bFe4Q) on functional programming that are a great place to start.

Here is the default bot in Hex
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

This is a random bot, and chooses a random empty tile. There is quite a lot happening here, and we'll go though the entire thing in detail.

The first line is a **class declaration**.
```javascript
return class RedBot extends Bot {
...
}
```
"Redbot" is the name of the bot. The bot must extend the Bot class and have the return keyword in front of it. You can change "RedBot" to whatever name you wish, and the title will change accordingly.

Next we have the **main function**.
```javascript
main(grid) {
...
}
```
This function gets called every time it is the bot's turn. It is passed the `grid` object which contains the state of the grid, and is expected to return the hex that the bot wants to take. We'll talk more on the `grid` object later.

Inside the main function. We have the logic of the bot.
```javascript
// Get all hexs
let all = grid.all()

// Filter for those that are empty
let empty = all.filter(grid.is_empty)

// Use lodash to get a random one
return _.sample(empty)
```

This is where you would put the logic that you want to run that controls your bot. The code here is fairly self explanatory. [lodash](https://lodash.com/) is a useful utility library that makes functional programming easier. It's not essential but can make your code neater. `_.sample` gets a [random element](https://lodash.com/docs/4.17.4#sample) from an array.

There are other bots on the [samples](https://github.com/retroverse/hex-redux/wiki/Samples) page that you can take a look at.

## Grid object
The grid object is your representation of the board. It has several methods you can use.

- `grid.get(x, y)` Returns the hex object at position (x,y)
- `grid.all()` Returns all hexes on the board
- `grid.is_empty(x, y)`
- `grid.is_blue(x, y)`
- `grid.is_red(x, y)`
- `grid.is_opposite(h, o)` Returns if the hex objects h and o are of opposite colours
- `grid.neighbours(h)` Returns the neighbours of a hex object
- `grid.is_neighbour(x1, y1, x2, y2)` Returns whether two hex's are neighbours
- `grid.row(y)` Returns the row of hexes with given y value
- `grid.column(x)` Returns the column of hexes with the given x value

`grid.is_empty`, `grid.is_blue` and `grid.is_red` can all be given hex objects instead of co-ordinates and behave appropriately.

If you want to take the tile at (4,2). Put this in your main function.
```javascript
return grid.get(4,2)
```

## Class variables and construtors
The bot class persists between turns. This means you can add class variables for any important information you want to store for reference on another turn.

Prepending `this` to the variable will make it a class variable.
```javascript
this.variable = val
```
Instead of `this`, you can prepend `$` instead. This is equivalent and is a shorthand.
```javascript
$variable = val
```

To run code before your bot starts, for instance, initializing any class variables, you can add a constructor.
```javascript
return class RedBot extends Bot {
    constructor(){
        super();
        // Run setup code here
    }
    main(grid) {
        // Bot Logic
    }
}
```
