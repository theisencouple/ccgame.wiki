## What Pygame does here

Pygame helps the game:

- Create a window
- Listen for keyboard input
- Draw rectangles and text
- Load and resize images
- Update the screen

## Start Pygame

In `main.py`:

```python
pygame.init()
```

This starts Pygame.

## Create a window

```python
screen = pygame.display.set_mode((UI.W, UI.H))
```

This creates the game window.

`UI.W` is the width. `UI.H` is the height.

## Set the title

```python
pygame.display.set_caption("Adventure")
```

This puts a title on the window.

## Read events

```python
for event in pygame.event.get():
```

An event is something that happened, like:

- A key was pressed
- The player clicked the close button
- The mouse moved

## Quit the game

```python
if event.type == pygame.QUIT:
    pygame.quit()
    sys.exit()
```

This closes Pygame and exits the program.

## Keyboard keys

The game checks keys like this:

```python
if event.key == pygame.K_UP:
```

Pygame has names for keys:

| Pygame key | Keyboard key |
|---|---|
| `pygame.K_UP` | Up arrow |
| `pygame.K_DOWN` | Down arrow |
| `pygame.K_LEFT` | Left arrow |
| `pygame.K_RIGHT` | Right arrow |
| `pygame.K_PAGEUP` | Page Up |
| `pygame.K_PAGEDOWN` | Page Down |

## Draw rectangles

The UI uses:

```python
pygame.draw.rect(...)
```

Rectangles are used for panels and map tiles.

## Draw text

The UI uses:

```python
self.font.render(text, True, color)
```

That turns text into something Pygame can draw on the screen.

## Load images

The UI uses:

```python
pygame.image.load(path)
```

That loads an image file.

## Resize images

The UI uses:

```python
pygame.transform.scale(raw, (w, h))
```

That resizes the image to fit the panel.

## Update the screen

The UI uses:

```python
pygame.display.flip()
```

That shows the latest drawing to the player.