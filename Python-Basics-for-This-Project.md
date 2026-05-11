This page explains the Python ideas that show up in the game.

## Comments

Comments explain code. Python ignores them.

```python
# This is a comment
```

Example from the map file:

```python
# Forest in the northwest
```

## Variables

A variable stores a value.

```python
FPS = 30
```

This means the game tries to run at 30 frames per second.

## Functions

A function is a named block of code.

```python
def main():
    print("Game started")
```

The project has a `main()` function in `main.py`.

## Classes

A class is like a blueprint.

Example:

```python
class Character:
    def __init__(self):
        self.name = "Hero"
```

In this game, `Character` is the class for the player.

## Objects

An object is something made from a class.

```python
character = Character(starting_section)
```

That creates a character object.

## Lists

A list stores many things.

```python
messages = []
messages.append("You found a forest!")
```

The message panel uses a list of messages.

## A list of lists

The map is a list of lists. You can think of it like a table.

```python
grid[row][col]
```

- `row` means up and down
- `col` means left and right

## Loops

A loop repeats code.

```python
for r in range(2, 13):
    print(r)
```

The map uses loops to place forests, lakes, caves, and strawberry fields.

## If statements

An `if` statement makes a choice.

```python
if key == pygame.K_UP:
    move_up()
```

The movement code uses `if` statements to decide which direction to move.

## Imports

An import lets one file use code from another file.

```python
from character import Character
```

That lets `main.py` use the `Character` class.

## Type hints

The project uses type hints like this:

```python
def say(self, text: str) -> None:
```

That means:

- `text: str` means `text` should be a string
- `-> None` means the function does not return a value

Type hints help humans and tools understand the code.