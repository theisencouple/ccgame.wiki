GitHub Wikis use Markdown pages. You can create one page at a time.

## Option A: create pages in the browser

1. Go to the repository: https://github.com/theisencouple/ccgame
2. Click the **Wiki** tab.
3. Click **Create the first page**.
4. Name the first page `Home`.
5. Copy the content from the `Home` page above.
6. Click **Save Page**.
7. Add the rest of the pages:
   - `Getting Started`
   - `How the Game Works`
   - `Code Tour`
   - `Changing the Game`
   - `Python Basics for This Project`
   - `Pygame Basics for This Project`
   - `Tutorials and References`
   - `Future Ideas`

## Option B: clone the wiki

After the wiki exists, it has its own Git repository.

```bash
git clone https://github.com/theisencouple/ccgame.wiki.git
cd ccgame.wiki
```

Create files like:

```text
Home.md
Getting-Started.md
How-the-Game-Works.md
Code-Tour.md
Changing-the-Game.md
Python-Basics-for-This-Project.md
Pygame-Basics-for-This-Project.md
Tutorials-and-References.md
Future-Ideas.md
```

Then save your changes:

```bash
git add .
git commit -m "Add beginner-friendly wiki"
git push
```