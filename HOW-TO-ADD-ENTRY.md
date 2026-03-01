# How to Add a New Trip Entry

Follow these steps each time you come back from a trip and want to write it up.

---

## Step 1: Create a folder for your trip

Inside the `trips/` folder, find the folder for the current year (e.g. `2025/`).
If that year folder doesn't exist yet, create it.

Inside the year folder, create a new folder named like this:

```
YYYY-MM-Country-City
```

Examples:
- `2025-03-Japan-Tokyo`
- `2025-08-Greece-Athens`
- `2025-12-Canada-Montreal`

The year and month at the start means your trips will always sort in order automatically.

---

## Step 2: Copy the template

Go into the `_templates/` folder and copy the file `diary-entry-template.md`.

Paste it into your new trip folder and rename it to `entry.md`.

Your folder should now look like this:
```
trips/
  2025/
    2025-08-Greece-Athens/
      entry.md        ← this is your new diary!
```

---

## Step 3: Write your entry

Open `entry.md` in any text editor (TextEdit on Mac, Notepad on Windows, or any other).

Fill in the sections — replace the `[bracketed text]` with your own words.

The grey instruction boxes that look like `<!-- this -->` are just notes to yourself.
They will **not** show up when you view the file on GitHub. You can leave them in or delete them.

Delete any sections you don't want to use.

---

## Step 4: Add photos (optional)

1. Create a folder called `photos` inside your trip folder
2. Copy your photos into that folder
3. In your `entry.md`, use this format to show a photo:

```
![A description of what's in the photo](photos/your-photo-filename.jpg)
```

Example:
```
![Sunset over the Acropolis](photos/acropolis-sunset.jpg)
```

The description in the square brackets `[ ]` is what shows if the photo can't load — just describe what's in the photo.

---

## Step 5: Save to GitHub

When you're done writing (or any time you want to save your progress), open Terminal on Mac or Command Prompt on Windows and type these lines one at a time, pressing Enter after each:

```
cd ~/TravelMemories
git add .
git commit -m "Added Greece trip"
git push
```

Change `"Added Greece trip"` to describe what you did (e.g. `"Added day 3 notes for Japan"`).

Your diary is now saved online and backed up!

---

## Step 6: Update the trips table in README.md

Open `README.md` and add a new row to the trips table for your new entry.

Copy this format and fill it in:

```
| [Country - City or Region](trips/YEAR/FOLDER-NAME/entry.md) | Month Year | Country |
```

Example:
```
| [Greece - Athens](trips/2025/2025-08-Greece-Athens/entry.md) | August 2025 | Greece |
```

---

## Quick Reference Card

| What to do | How |
|---|---|
| Start a new trip | Copy template, rename to `entry.md` |
| Save progress | `git add .` → `git commit -m "message"` → `git push` |
| Add a photo | Put it in `photos/`, then link it with `![description](photos/filename.jpg)` |
| Bold text | Wrap with `**double stars**` |
| New section | Start a line with `##` |

---

Not sure what a finished entry looks like? See the [Amalfi Coast example](trips/2024/2024-06-Italy-Amalfi/entry.md).
