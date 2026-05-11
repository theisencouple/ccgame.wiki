This page gives beginner-friendly examples of changes you can try.

## Change the window title

Open:

https://github.com/theisencouple/ccgame/blob/main/main.py

Find:

```python
pygame.display.set_caption("Adventure")
```

Change it to:

```python
pygame.display.set_caption("My First Adventure Game")
```

Run the game again:

```bash
python main.py
```

## Change the starting position

Open `main.py`.

Find:

```python
character.coordinates = Coordinates(15, 15)
```

Try:

```python
character.coordinates = Coordinates(10, 10)
```

The first number is the row. The second number is the column.

## Change an area description

Open:

https://github.com/theisencouple/ccgame/blob/main/areas/field.py

Find:

```python
super().__init__("field", "An open field.", color=colors.FIELD, image=Path("assets/field.png"))
```

Change the description:

```python
super().__init__("field", "Tall grass waves in the wind.", color=colors.FIELD, image=Path("assets/field.png"))
```

Now the message log will use the new description when you first enter a field tile.

## Add a new terrain type

In this example, we will add a mountain.

### Step 1: create a new file

Create this file:

```text
areas/mountain.py
```

Add:

```python
from pathlib import Path
from .base import Area
from ui import colors


class Mountain(Area):
    def __init__(self) -> None:
        super().__init__(
            "mountain",
            "A rocky mountain rises above the land.",
            color=colors.MOUNTAIN,
            image=Path("assets/mountain.png"),
        )
```

### Step 2: add a color

Open:

```text
ui/colors.py
```

Add a mountain color. For example:

```python
MOUNTAIN = (120, 120, 120)
```

### Step 3: add an image

Add an image file here:

```text
assets/mountain.png
```

If you do not add the image, the game should still run, but the panel may show a blank placeholder.

### Step 4: put mountains on the map

Open:

https://github.com/theisencouple/ccgame/blob/main/areas/starting_area.py

Add an import near the top:

```python
from .mountain import Mountain
```

Then add this below the other terrain sections:

```python
# Mountain range in the northeast
for r in range(3, 8):
    for c in range(22, 28):
        grid[r][c] = Mountain()
```

Now run:

```bash
python main.py
```

## Add a new key command

Right now, the arrow keys move the player. Page Up and Page Down scroll messages.

Keyboard input is handled in `main.py` and `character.py`.

Example idea: press `H` to add a help message.

In `main.py`, inside this section:

```python
if event.type == pygame.KEYDOWN:
```

Add:

```python
if event.key == pygame.K_h:
    ui.say("Use the arrow keys to move. Explore the map!")
```

A careful version would look like:

```python
if event.type == pygame.KEYDOWN:
    if event.key == pygame.K_PAGEUP:
        ui.scroll(5)
    elif event.key == pygame.K_PAGEDOWN:
        ui.scroll(-5)
    elif event.key == pygame.K_h:
        ui.say("Use the arrow keys to move. Explore the map!")
    character.handle_key(event.key, ui)
```