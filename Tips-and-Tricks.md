Here are a few tips and tricks for strategies and your bot.

## Changing the team.
It's easy to code your bot so it only plays correctly on red, but what if you want to make your bot play as blue? It's actually easier than you think.

All you need to do is every time you reference the board or a hex tile, swap the rows and column, the x and y, and the red and blues. For instance, change every
- `grid.is_empty(x,y)` to `grid.is_empty(y,x)` 
- `grid.is_red(x,y)` to `grid.is_blue(y,x)`
- `grid.is_blue(x,y)` to `grid.is_red(y,x)`
- `grid.get(x,y)` to `grid.get(y,x)`
- `grid.row(x)` to `grid.column(x)`

This reverses your bots interpretation of the board, and makes it play for the other team.

## Bridging
Bridging is an advanced hex strategy if you can code it.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/20/Hex_situation_bridge.svg/220px-Hex_situation_bridge.svg.png)

If red takes the tile at B or D, blue can take the other and keep the connection. A and C are therefore "safely connected" even though there are no tiles between them.

There is an implementation of bridging in [Light.hex](https://github.com/retroverse/Hex/blob/gh-pages/BOTS/Light.hex) and [Storm.hex](https://github.com/retroverse/Hex/blob/gh-pages/BOTS/Storm.hex). This bot was made for an older version of Hex, and therefore cannot be copied and pasted into hex-redux. You can try this bot at the old [Hex](ewanb.me/Hex) site.
