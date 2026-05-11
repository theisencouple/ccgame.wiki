## What you need before you begin

You need:

- A computer
- Python installed
- Git installed, or the ability to download the project as a ZIP file
- A text editor, such as VS Code

You do not need to know coding yet. This guide explains each step.

## Important words

### Python

Python is the programming language used by this game. Files that end in `.py` are Python files.

Example:

```python
print("Hello!")
```

That line tells Python to print the word `Hello!`.

### Pygame

Pygame is a Python package for making games. This project uses `pygame-ce`, which is the community edition of Pygame.

The game uses Pygame to:

- Open the game window
- Draw rectangles, text, and images
- Read keyboard input
- Control the frame rate

### Terminal

The terminal is a place where you type commands. On Windows, this might be PowerShell. On Mac, it is usually Terminal.

### Virtual environment

A virtual environment is a private Python setup for one project. It keeps this game’s packages separate from other Python projects.

## Download the project

### Option A: using Git

Open a terminal and run:

```bash
git clone https://github.com/theisencouple/ccgame.git
cd ccgame
```

### Option B: downloading a ZIP

1. Go to https://github.com/theisencouple/ccgame
2. Click the green **Code** button
3. Click **Download ZIP**
4. Unzip the folder
5. Open a terminal inside the folder

## Create a virtual environment

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### Windows Command Prompt

```bat
python -m venv .venv
.venv\Scripts\activate.bat
```

### Mac or Linux

```bash
python -m venv .venv
source .venv/bin/activate
```

When it works, your terminal prompt may start with:

```text
(.venv)
```

## Install the packages

Run:

```bash
pip install -r requirements.txt
```

The `requirements.txt` file currently installs:

```text
pygame-ce>=2.0.0
```

## Run the game

Run:

```bash
python main.py
```

## Controls

| Key | What it does |
|---|---|
| Arrow Up | Move north/up |
| Arrow Down | Move south/down |
| Arrow Left | Move west/left |
| Arrow Right | Move east/right |
| Page Up | Scroll older messages |
| Page Down | Scroll newer messages |

## Common problems

### `python` is not found

Try:

```bash
py main.py
```

or reinstall Python and make sure you check the box that says **Add Python to PATH**.

### `pygame` is not found

Make sure your virtual environment is activated, then run:

```bash
pip install -r requirements.txt
```

### The game window opens and closes quickly

Run the game from the terminal instead of double-clicking the file. That way you can see the error message.