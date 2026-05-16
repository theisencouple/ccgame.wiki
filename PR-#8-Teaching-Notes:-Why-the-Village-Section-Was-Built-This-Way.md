

Pull Request: [[#8 — adding village section](https://github.com/theisencouple/ccgame/pull/8)](https://github.com/theisencouple/ccgame/pull/8)

---

## 1. The Big Idea

This PR turns the village from a single world-map tile into a place the player can actually enter and explore.

Before the PR, the village was only one tile on the main map. It had a name, a description, a color, and an image, but it behaved like any other tile.

After the PR, the village tile becomes an entrance. When the player stands on the village and presses `E`, the game switches to a new village map. When the player stands on the village gate and presses `E`, the game returns to the main world map.

The bigger design goal was this:

> Do not write code that only works for the village. Write code that can also work later for caves, houses, castles, shops, dungeons, and other places.

That is the main reason for the design choices in this PR.

---

## 2. Important Vocabulary

### Area

An `Area` is one tile.

Examples:

* field
* forest
* lake
* village
* village street
* blacksmith
* village gate

An area answers the question:

> What is this one square?

### Section

A `Section` is a whole map made out of many areas.

Examples:

* the main world map
* the village map
* a future cave map
* a future house interior map

A section answers the question:

> What grid of tiles is the player walking around in right now?

This is why moving `Section` out of `areas/base.py` and into `sections/base.py` makes sense. Areas and sections are related, but they are not the same thing.

---

## 3. Code Choice: Separate `areas/` and `sections/`

### Code used in the PR

The village map is built in `sections/village_section.py`:

```python
from .base import Section
from areas.base import Area
from areas.village_street import VillageStreet
from areas.blacksmith import Blacksmith
from areas.village_house import VillageHouse
from areas.village_gate import VillageGate

_S = VillageStreet
_H = VillageHouse

gate = VillageGate()

grid: list[list[Area]] = [
    [_H(), _H(), _S(),         _H(), _H()],
    [_S(), _S(), _S(),         _S(), _S()],
    [Blacksmith(), _S(), _S(), _H(), _H()],
    [_H(), _S(), gate,         _S(), _H()],
]

village_section = Section(grid)
```

### Why this is good

This code makes the village look like a map.

A student can look at the grid and almost see the village:

```text
house    house    street   house    house
street   street   street   street   street
smith    street   street   house    house
house    street   gate     street   house
```

That is easier to understand than hiding the map layout inside complicated movement code.

### Real-life example

Think of a school building.

* A classroom is like an `Area`.
* The whole school map is like a `Section`.

You would not call the whole school a classroom. You also would not put every classroom’s details directly into the student’s walking instructions.

The student walks around. The map defines where rooms are.

### What not to do

Bad example:

```python
# Bad idea: putting map layout directly in the player code
if player_is_in_village:
    if row == 0 and col == 0:
        area = VillageHouse()
    elif row == 0 and col == 1:
        area = VillageHouse()
    elif row == 0 and col == 2:
        area = VillageStreet()
```

### Why this is bad

The player code should not be responsible for building the village.

If the map layout is inside the player code, then the player class has too many jobs:

* moving the player
* checking key presses
* building maps
* deciding what tile is at each location

That becomes confusing and hard to change.

A good rule is:

> A class or file should have one main job.

The `Character` should handle the character. The `Section` should handle the map. The area files should describe tiles.

---

## 4. Code Choice: Use `Enterable` and `Exitable`

### Code used in the PR

In `sections/base.py`, this PR adds two small classes:

```python
class Enterable:
    """Mixin for areas that transport the player into another section."""
    travel_to: tuple[Section, Area]


class Exitable:
    """Mixin for areas that transport the player out to another section."""
    travel_to: tuple[Section, Area]
```

Then the village tile uses `Enterable`:

```python
class Village(Area, Enterable):
    def __init__(self) -> None:
        super().__init__("village", "A small village.", color=colors.VILLAGE, image=Path("assets/village.png"))
```

And the village gate uses `Exitable`:

```python
class VillageGate(Area, Exitable):
    def __init__(self) -> None:
        super().__init__("village gate", "A worn gate at the village edge.", color=colors.VILLAGE_GATE, image=Path("assets/village_gate.png"))
```

### Why this is good

The code is teaching the game a new idea:

> Some tiles can be entered. Some tiles can be exited.

The `Village` is an area, but it is also enterable.

The `VillageGate` is an area, but it is also exitable.

That is useful because the character code can ask:

```python
if isinstance(area, Enterable):
    actions.append(("e", "Enter"))
if isinstance(area, Exitable):
    actions.append(("e", "Exit"))
```

The character does not need to know the exact name of the tile. It only needs to know what the tile can do.

### Multiple-angle example: Minecraft door

In Minecraft, a door is not special because its name is exactly `oak_door`.

It is special because it has door behavior. It can open and close.

A wooden door, iron door, and trapdoor are different objects, but they all have some kind of door-like behavior.

That is similar to `Enterable` and `Exitable`.

The tile’s behavior matters more than its exact name.

### Multiple-angle example: School rooms

Imagine a school map app.

Some places are normal rooms:

* math room
* science room
* art room

Some places are exits:

* front door
* gym exit
* playground door

Instead of writing code that says:

```python
if place.name == "front door" or place.name == "gym exit" or place.name == "playground door":
    leave_building()
```

You could mark those places as `Exitable`.

Then the code can say:

```python
if isinstance(place, Exitable):
    leave_building()
```

That is easier to grow.

### What not to do

Bad example:

```python
if area.name == "village":
    self.section = village_section
    self.coordinates = Coordinates(3, 2)
elif area.name == "village gate":
    self.section = starting_section
    self.coordinates = Coordinates(15, 15)
```

### Why this is bad

This works for one village, but it does not grow well.

What happens when you add:

* a cave entrance
* a cave exit
* a blacksmith door
* a castle gate
* a dungeon staircase
* a house door

The code becomes longer and longer:

```python
if area.name == "village":
    ...
elif area.name == "village gate":
    ...
elif area.name == "cave entrance":
    ...
elif area.name == "cave exit":
    ...
elif area.name == "blacksmith door":
    ...
elif area.name == "castle gate":
    ...
```

This is bad because every new location forces you to edit the character code.

The character code should not need to know every possible map connection in the game.

A better rule is:

> The tile should know where it leads. The character should only know how to follow the connection.

---

## 5. Code Choice: Store the Destination in `travel_to`

### Code used in the PR

In `sections/starting_area.py`, the map connection is created like this:

```python
village.travel_to = (village_section, gate)
gate.travel_to = (starting_section, village)
```

This means:

```text
village tile + E  ---> village section, arrive at gate
gate tile + E     ---> starting section, arrive at village
```

Then `character.py` handles the actual travel:

```python
elif key == pygame.K_e:
    area = self.get_area()
    if isinstance(area, (Enterable, Exitable)):
        self.section, area = area.travel_to
        self.coordinates = self.section.find(area)
```

### Why this is good

The character does not know where the village is.

The character does not know where the gate is.

The character only knows this simple rule:

> If the tile has a `travel_to`, follow it.

That is powerful because the same character code can work for future places.

### Future example: cave

A future cave could use the same pattern:

```python
cave_entrance.travel_to = (cave_section, cave_exit)
cave_exit.travel_to = (starting_section, cave_entrance)
```

No new movement code is needed.

### Future example: blacksmith interior

The blacksmith could later become enterable too:

```python
blacksmith.travel_to = (blacksmith_shop_section, shop_door)
shop_door.travel_to = (village_section, blacksmith)
```

Again, no new character movement logic is needed.

### What not to do

Bad example:

```python
def enter_village(self):
    self.section = village_section
    self.coordinates = Coordinates(3, 2)

def exit_village(self):
    self.section = starting_section
    self.coordinates = Coordinates(15, 15)

def enter_cave(self):
    self.section = cave_section
    self.coordinates = Coordinates(0, 1)

def exit_cave(self):
    self.section = starting_section
    self.coordinates = Coordinates(8, 20)
```

### Why this is bad

This makes the character class a giant list of special travel methods.

Every new location adds more methods. The character becomes a map manager instead of a character.

It also repeats the same idea many times:

1. change section
2. set coordinates

Good code tries not to repeat the same pattern over and over.

---

## 6. Design Iteration: From `last_coordinates` to `travel_to = (section, area)`

Before the final version, there was another working idea: store a `last_coordinates` value on the `Section` class.

The idea was something like this:

```python
class Section:
    def __init__(self, areas):
        self.areas = areas
        self.last_coordinates = Coordinates(0, 0)
```

Then, when the player left a section, the game could remember where they had been:

```python
current_section.last_coordinates = character.coordinates
```

And when the player came back to that section, the game could place them at the saved coordinates:

```python
character.coordinates = next_section.last_coordinates
```

### Why that idea worked

This was not a bad idea. It solved a real problem:

> When I return to a map, where should the player appear?

For a simple game with only one entrance and one exit, `last_coordinates` can work.

Example:

```text
world map -> village map -> world map
```

If there is only one way in and one way out, remembering the last coordinate seems reasonable.

### Why it became less clear

The problem is that `last_coordinates` only stores one coordinate per section.

That means the section remembers one last place, but it does not clearly explain **which entrance or exit caused the travel**.

That becomes confusing when a section has more than one connection.

Example:

```text
world map -> village gate
world map -> cave entrance
world map -> castle gate
```

If the world map only has one `last_coordinates`, then the section is carrying memory about the player's past instead of the travel connection explaining the destination.

The question becomes:

> Are we going back to the last place we were, or are we going to the correct place for this doorway?

Those are not always the same thing.

### Why `travel_to = (section, area)` is clearer

The final design connects a tile directly to the place it leads:

```python
village.travel_to = (village_section, gate)
gate.travel_to = (starting_section, village)
```

This says exactly what happens:

```text
The village tile leads to the village section at the gate.
The gate tile leads to the starting section at the village tile.
```

That is clearer than saying:

```text
Go back to whatever coordinate was stored last.
```

The final design is not just storing a coordinate. It is storing the meaning of the connection.

### Why this idea came after `find()`

The important turning point was building `find()`.

Once the code could find the coordinates of a specific area object, the travel connection no longer needed to store raw numbers.

Instead of this:

```python
village.travel_to = (village_section, Coordinates(3, 2))
```

The code could do this:

```python
village.travel_to = (village_section, gate)
```

Then the character can find the gate's coordinates when travel happens:

```python
self.section, area = area.travel_to
self.coordinates = self.section.find(area)
```

That is a cleaner idea.

The travel connection points to an actual destination tile, and `find()` figures out where that tile is on the map.

### What not to do: only remember one last coordinate

This version can work, but it gets confusing as the game grows:

```python
class Section:
    def __init__(self, areas):
        self.areas = areas
        self.last_coordinates = Coordinates(0, 0)
```

```python
# leaving a section
self.section.last_coordinates = self.coordinates

# entering another section
self.section = next_section
self.coordinates = self.section.last_coordinates
```

### Why this becomes a problem

It mixes two different ideas:

1. where the player was last
2. where a specific doorway should lead

Those are not always the same.

A doorway should have a clear destination.

That is why this is better:

```python
gate.travel_to = (starting_section, village)
```

It says:

> This gate leads back to the village tile on the starting map.

That is easier to teach, easier to debug, and easier to grow.

---

## 7. Code Choice: Use `find()` Instead of Hardcoding Coordinates

### Code used in the PR

In `sections/base.py`, the `Section` class has this method:

```python
def find(self, area: Area) -> Coordinates:
    for r, row in enumerate(self.areas):
        for c, a in enumerate(row):
            if a is area:
                return Coordinates(r, c)
    raise ValueError(f"{area!r} not found in section")
```

The character uses it after traveling:

```python
self.section, area = area.travel_to
self.coordinates = self.section.find(area)
```

The game startup also uses it:

```python
character.coordinates = starting_section.find(village)
```

### Why this is good

This avoids hardcoding numbers like this:

```python
Coordinates(15, 15)
```

Hardcoded coordinates can break when the map changes.

For example, imagine the village moves from row 15, column 15 to row 16, column 10.

If you hardcoded this:

```python
character.coordinates = Coordinates(15, 15)
```

then the player starts in the wrong place.

But if you write this:

```python
character.coordinates = starting_section.find(village)
```

then the code searches the map and finds the village wherever it is.

### Multiple-angle example: assigned seat

Hardcoding coordinates is like saying:

> Mark always sits in seat B12.

Using `find()` is like saying:

> Find Mark’s current seat on the seating chart.

If the teacher moves Mark to a new seat, the second version still works.

### What not to do

Bad example:

```python
# Bad because it depends on the village always staying at this exact spot
character.coordinates = Coordinates(15, 15)
```

Bad example:

```python
# Bad because it depends on the gate always staying at this exact spot
self.coordinates = Coordinates(3, 2)
```

### Why this is bad

Those numbers do not explain themselves.

A new coder might ask:

* Why 15?
* Why 3?
* Why 2?
* What happens if the map changes?

Using `find(village)` or `find(gate)` explains the intention.

The code says what you mean, not just what number happens to work today.

---

## 7. Code Choice: Make the Action Bar Context-Sensitive

### Code used in the PR

In `character.py`, the action list starts with movement:

```python
actions = [("arrow keys", "Move")]
```

Then it checks the current area:

```python
area = self.get_area()
if isinstance(area, Enterable):
    actions.append(("e", "Enter"))
if isinstance(area, Exitable):
    actions.append(("e", "Exit"))
return actions
```

### Why this is good

The UI teaches the player.

If the player is standing on the village, they see:

```text
[arrow keys] Move
[e] Enter
```

If the player is standing on the village gate, they see:

```text
[arrow keys] Move
[e] Exit
```

If the player is standing on a normal field, they only see:

```text
[arrow keys] Move
```

This keeps the screen from showing actions that do not work.

### Multiple-angle example: video game button prompt

In many games, the screen only shows `Press E to open` when you are near a door.

It does not show `Press E to open` while you are standing in the middle of a field.

That is what this code is doing.

### What not to do

Bad example:

```python
def get_actions(self):
    return [
        ("arrow keys", "Move"),
        ("e", "Enter"),
        ("e", "Exit"),
    ]
```

### Why this is bad

This tells the player they can enter or exit everywhere.

But pressing `E` on a field does not enter anything.

The UI would be lying to the player.

Good UI should show what is actually possible right now.

---

## 8. Circular References: The Problem You Had to Think About

### What is a circular reference?

A circular reference happens when two things depend on each other in a loop.

Example:

```text
starting_area imports village_section
village_section imports starting_area
```

That creates a circle:

```text
starting_area -> village_section -> starting_area -> village_section -> ...
```

In Python, circular imports can cause confusing errors because one file may try to use another file before it has finished loading.

### Why this PR could have created a circular reference

The world map needs to know about the village section because the village tile sends the player into the village.

But the village section also needs a way to send the player back to the world map.

That means both maps are connected:

```text
world map village tile  -> village map gate
village map gate        -> world map village tile
```

The connection itself is circular, but the imports should not become a messy circle.

There is a difference between:

1. a game-world connection that goes both directions
2. Python files importing each other in a loop

The first one is okay. The second one can break your program.

### How this PR handles it

The village section creates the village map and the gate:

```python
gate = VillageGate()

village_section = Section(grid)
```

The starting area creates the world map and the village tile:

```python
village = Village()
grid[15][15] = village

starting_section = Section(grid)
```

Then `starting_area.py` connects the two after both important objects exist:

```python
village.travel_to = (village_section, gate)
gate.travel_to = (starting_section, village)
```

This is important.

The tile classes do not decide exactly where they lead. The map-building file wires the maps together.

That helps avoid putting too much knowledge in the tile files.

### What not to do: put the destination inside `Village`

Bad example:

```python
# areas/village.py
from sections.village_section import village_section, gate

class Village(Area, Enterable):
    def __init__(self):
        super().__init__("village", "A small village", color=colors.VILLAGE)
        self.travel_to = (village_section, gate)
```

### Why this is bad

At first, this seems convenient. The village knows where it leads.

But now the `areas/village.py` file imports `sections/village_section.py`.

That can become a circular import problem when `sections/starting_area.py` also imports `Village`.

The dependency chain can start to look like this:

```text
starting_area imports Village
Village imports village_section
village_section imports VillageGate
starting_area also connects to gate
```

As the game grows, these import loops become harder to understand.

### What not to do: make `village_section.py` import the starting map

Bad example:

```python
# sections/village_section.py
from sections.starting_area import starting_section, village

gate.travel_to = (starting_section, village)
```

### Why this is bad

Then `starting_area.py` and `village_section.py` may need each other.

That creates this kind of loop:

```text
starting_area imports village_section
village_section imports starting_area
```

Python may load one file only halfway, then the other file asks for something that does not exist yet.

That can lead to errors like:

```text
ImportError: cannot import name 'starting_section' from partially initialized module
```

### Better idea

Let each file build its own objects.

Then use one place to connect them.

In this PR, `starting_area.py` acts as the place that connects the starting map to the village map:

```python
village.travel_to = (village_section, gate)
gate.travel_to = (starting_section, village)
```

This keeps the connection clear and easier to debug.

### Student-friendly rule

A good way to explain this to 7th graders:

> It is okay for two rooms to have doors to each other. But it is confusing if both rooms are trying to build each other at the same time.

The world map and village map can point to each other after they are built.

But the files should not get stuck trying to import each other before they are finished loading.

---

## 9. Code Choice: Keep Tile Classes Small

### Code used in the PR

Example from `areas/village_gate.py`:

```python
class VillageGate(Area, Exitable):
    def __init__(self) -> None:
        super().__init__("village gate", "A worn gate at the village edge.", color=colors.VILLAGE_GATE, image=Path("assets/village_gate.png"))
```

Example from `areas/village.py`:

```python
class Village(Area, Enterable):
    def __init__(self) -> None:
        super().__init__("village", "A small village.", color=colors.VILLAGE, image=Path("assets/village.png"))
```

### Why this is good

Each tile class is simple.

It answers:

* What is the tile called?
* What description does it show?
* What color does it use?
* What image does it use?
* Does it have special behavior like `Enterable` or `Exitable`?

That is enough.

The tile does not need to know the whole map.

### What not to do

Bad example:

```python
class VillageGate(Area):
    def __init__(self):
        super().__init__("village gate", "A worn gate")
        self.starting_map = build_starting_map()
        self.village_map = build_village_map()
```

### Why this is bad

A gate should not build maps.

That would be like asking a door to build the whole school.

The gate should just be a gate. The section files should build maps.

---

## 10. The Iterative Process

This PR was not just one idea. It came from several steps.

### Step 1: The village was a normal tile

This was a good starting point. It gave the village a name, image, description, and color.

But it did not feel like a real place.

### Step 2: The village needed its own map

To make the village explorable, it needed a grid of its own.

That led to `sections/village_section.py`.

### Step 3: The code needed better organization

Once there was more than one map, `Section` did not belong inside `areas/base.py` anymore.

That led to `sections/base.py`.

### Step 4: Entering should be reusable

The first easy idea would be to check for the village by name.

But that would only solve one case.

So the PR uses `Enterable` and `Exitable` instead.

### Step 5: Travel should be connected with data

The map connection is stored in `travel_to`, not hardcoded into the character.

That means future maps can reuse the same movement code.

### Step 6: Coordinates should be found, not memorized

The `find()` method avoids fragile hardcoded coordinates.

If the map changes, the code can still find the correct tile.

### Step 7: The UI should help the player

The action bar now shows `Enter` or `Exit` only when those actions are possible.

---

## 11. Big Lessons for Students

### Lesson 1: Code should be easy to change later

The best code is not just code that works today.

Good code also makes tomorrow easier.

This PR makes it easier to add more places later.

### Lesson 2: Avoid special cases when a pattern will work

Bad pattern:

```python
if area.name == "village":
    enter_village()
```

Better pattern:

```python
if isinstance(area, Enterable):
    follow_the_area_connection()
```

The better pattern can work for many things.

### Lesson 3: Put code where it belongs

* Tile information belongs in `areas/`.
* Map layouts belong in `sections/`.
* Player movement belongs in `character.py`.
* Map connections belong where maps are assembled.

### Lesson 4: Watch out for circular imports

Two maps can connect to each other.

But two Python files importing each other can cause problems.

Build the objects first, then connect them in one clear place.

### Lesson 5: Make the code explain itself

This is less clear:

```python
Coordinates(15, 15)
```

This is more clear:

```python
starting_section.find(village)
```

Good code should help the next person understand your thinking.

---

## 12. Discussion Questions for the Group

1. Why is `Village` both an `Area` and `Enterable`?
2. Why is `VillageGate` both an `Area` and `Exitable`?
3. What would happen if every new location required a new `elif` in `character.py`?
4. Why is `find(village)` safer than `Coordinates(15, 15)`?
5. What is the difference between a circular map connection and a circular Python import?
6. Where would you put the code for entering a blacksmith shop?
7. What new section would you add next: cave, house, castle, or dungeon?

---

## 13. Challenge Activity

Ask students to design a new section using the same pattern.

Example: a cave section.

They should decide:

1. What tile on the world map enters the cave?
2. What tile inside the cave exits back out?
3. What new area classes are needed?
4. What should the grid look like?
5. What should the `travel_to` connections be?

Example answer:

```python
cave_entrance.travel_to = (cave_section, cave_exit)
cave_exit.travel_to = (starting_section, cave_entrance)
```

Then ask:

> Did we need to change `Character.handle_key()` to support this new cave?

The goal answer is:

> No. That is the point of the design.

---

## Final Summary

This PR adds a village section, but the real lesson is about software design.

The code avoids making the village a one-time special case. Instead, it creates a reusable pattern:

1. Areas describe individual tiles.
2. Sections describe maps.
3. `Enterable` and `Exitable` describe tile behavior.
4. `travel_to` connects one map to another.
5. `find()` avoids fragile hardcoded coordinates.
6. The action bar shows the player what they can do.
7. Circular references are handled by building maps first and connecting them in one clear place.

That makes the game easier to expand and easier for other coders to understand.