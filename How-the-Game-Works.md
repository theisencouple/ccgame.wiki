## Big picture

The game has four main parts:

1. `main.py` starts the game and runs the game loop.
2. `character.py` keeps track of the player and handles movement.
3. The `areas/` folder describes the world map and terrain types.
4. The `ui/` folder draws the map, panels, messages, text, and images.

## The game loop

The most important idea in many games is the **game loop**.

A game loop keeps repeating while the game is open. Each time through the loop, the game:

1. Waits just long enough to keep a steady speed
2. Checks for events, like key presses or closing the window
3. Updates the game state
4. Draws the screen again

In this project, the game loop is in `main.py`:

https://github.com/theisencouple/ccgame/blob/main/main.py

Example from the idea of the loop:

```python
while True:
    # check keyboard and window events
    # update the game
    # draw the screen
```

The real code uses:

```python
clock.tick(FPS)
```

That keeps the game running at the chosen frame rate.

## Starting the game

`main.py` does several setup steps:

```python
pygame.init()
screen = pygame.display.set_mode((UI.W, UI.H))
pygame.display.set_caption("Adventure")
```

That means:

- Start Pygame
- Create a game window
- Set the title of the window to `Adventure`

Then the game creates the user interface and the player:

```python
ui = UI(screen)
character = Character(starting_section)
```

The player starts at row `15`, column `15`:

```python
character.coordinates = Coordinates(15, 15)
```

## The player

The player is represented by the `Character` class:

https://github.com/theisencouple/ccgame/blob/main/character.py

The character stores two important things:

```python
self.section = section
self.coordinates = Coordinates(0, 0)
```

- `section` is the world map the player is walking around in
- `coordinates` is where the player is standing

## Movement

Movement happens in `handle_key` inside `character.py`.

When the player presses an arrow key, the code asks the map for the next area:

```python
if key == pygame.K_UP:
    area, self.coordinates = self.section.get_north(self.coordinates)
elif key == pygame.K_DOWN:
    area, self.coordinates = self.section.get_south(self.coordinates)
elif key == pygame.K_LEFT:
    area, self.coordinates = self.section.get_west(self.coordinates)
elif key == pygame.K_RIGHT:
    area, self.coordinates = self.section.get_east(self.coordinates)
```

After moving, the game enters the new area:

```python
area.enter(ui)
```

That is how the message log knows to show the description when you find a place.

## The world map

The world map is created in:

https://github.com/theisencouple/ccgame/blob/main/areas/starting_area.py

The map is a 30×30 grid:

```python
SIZE = 30
grid: list[list[Area]] = [[Field() for _ in range(SIZE)] for _ in range(SIZE)]
```

That creates a list of rows. Each row contains 30 `Field()` objects.

Then the code replaces some field tiles with other types of areas.

Example: the northwest forest:

```python
for r in range(2, 13):
    for c in range(1, 9):
        grid[r][c] = Forest()
```

That says:

- Use rows 2 through 12
- Use columns 1 through 8
- Put a forest tile there

## Area types

Every place on the map is an `Area`.

The base `Area` class is here:

https://github.com/theisencouple/ccgame/blob/main/areas/base.py

An area has:

- A name
- A description
- A color for the map
- An optional image
- A `visited` flag

Example from the idea of `Area`:

```python
Area("field", "An open field.", color=colors.FIELD, image=Path("assets/field.png"))
```

Specific area files are simple. For example, the field is here:

https://github.com/theisencouple/ccgame/blob/main/areas/field.py

It creates a field area:

```python
class Field(Area):
    def __init__(self) -> None:
        super().__init__("field", "An open field.", color=colors.FIELD, image=Path("assets/field.png"))
```

## Visited places

The `Area` class has this:

```python
self.visited = False
```

The first time you enter an area, this changes to `True`:

```python
if not self.visited:
    self.visited = True
    if self.description:
        ui.say(self.description)
```

This prevents the same message from being added over and over every time you step on the same exact tile.

## The user interface

The layout is in:

https://github.com/theisencouple/ccgame/blob/main/ui/ui.py

The UI has four panels:

| Panel | Purpose |
|---|---|
| Map | Shows a small map around the player |
| Actions | Shows available controls |
| Area | Shows the current area name and picture |
| Messages | Shows discovery messages |

The panel drawing code is in:

https://github.com/theisencouple/ccgame/blob/main/ui/panel.py

The lower-level drawing helpers are in:

https://github.com/theisencouple/ccgame/blob/main/ui/base.py

## Images

Images are loaded with Pygame in `ui/base.py`:

```python
raw = pygame.image.load(path).convert()
self._image_cache[key] = pygame.transform.scale(raw, (w, h))
```

That means:

1. Load an image from a file
2. Convert it to a Pygame image
3. Resize it to fit the panel
4. Store it in a cache so the game does not reload the same image over and over