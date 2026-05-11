## File map

| File or folder | What it is for |
|---|---|
| `README.md` | Short project explanation and run instructions |
| `requirements.txt` | Lists packages the game needs |
| `main.py` | Starts the game and contains the game loop |
| `character.py` | Handles player position, drawing, and movement |
| `areas/` | Contains terrain and map code |
| `ui/` | Contains drawing and screen layout code |
| `assets/` | Contains pictures used by the game |

## `main.py`

Code link:

https://github.com/theisencouple/ccgame/blob/main/main.py

This is the first file to read.

Important jobs:

- Starts Pygame
- Opens the game window
- Creates the UI
- Creates the player
- Runs the game loop
- Handles quitting the game
- Handles Page Up and Page Down scrolling
- Tells the character to handle arrow keys
- Redraws the screen

A beginner-friendly version of the main idea:

```python
start pygame
create the window
create the player

forever:
    check keyboard input
    move the player if needed
    draw the map
    draw the player information
    draw the messages
    update the screen
```

## `character.py`

Code link:

https://github.com/theisencouple/ccgame/blob/main/character.py

This file is about the player.

Important methods:

| Method | What it does |
|---|---|
| `__init__` | Creates the character |
| `get_actions` | Says what controls are available |
| `draw` | Draws the action panel and current area panel |
| `get_area` | Gets the area the player is standing on |
| `handle_key` | Moves the player when an arrow key is pressed |

## `areas/base.py`

Code link:

https://github.com/theisencouple/ccgame/blob/main/areas/base.py

This file defines the basic building blocks for the map.

Important classes:

| Class | What it means |
|---|---|
| `Coordinates` | A row and column location |
| `Area` | One tile/place on the map |
| `Section` | A whole map made of many areas |

## `areas/starting_area.py`

Code link:

https://github.com/theisencouple/ccgame/blob/main/areas/starting_area.py

This file builds the world.

It starts with all fields:

```python
grid: list[list[Area]] = [[Field() for _ in range(SIZE)] for _ in range(SIZE)]
```

Then it paints sections of the map with other area types:

```python
grid[r][c] = Forest()
grid[r][c] = Lake()
grid[r][c] = Cave()
grid[r][c] = StrawberryField()
```

Finally, it puts the village in the center:

```python
grid[15][15] = Village()
```

## `ui/ui.py`

Code link:

https://github.com/theisencouple/ccgame/blob/main/ui/ui.py

This file controls where things appear on the screen.

Important constants:

| Constant | Meaning |
|---|---|
| `W` | Window width |
| `H` | Window height |
| `TS` | Tile size on the minimap |
| `MAP_VIEW` | How many map tiles are shown |

## `ui/panel.py`

Code link:

https://github.com/theisencouple/ccgame/blob/main/ui/panel.py

This file draws boxes, titles, images, and the message log.

## `ui/base.py`

Code link:

https://github.com/theisencouple/ccgame/blob/main/ui/base.py

This file has helper functions that make Pygame easier to use.

Examples:

```python
def clear(self) -> None:
    self.screen.fill(colors.BG)
```

This clears the screen.

```python
def flip(self) -> None:
    pygame.display.flip()
```

This updates the game window so the player can see the newest drawing.