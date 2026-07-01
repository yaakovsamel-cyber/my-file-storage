# 🧾 Git Cheat Sheet

The handful of commands that cover almost everything. Run them from inside the
project folder (`cd ~/Desktop/my-file-storage` first).

## Looking around
| Command | What it does |
|---|---|
| `git status` | What's changed? (run this constantly — it's your friend) |
| `git log --oneline` | List of every snapshot you've saved |
| `git diff` | Show exactly what lines you changed |

## The everyday loop
| Command | What it does |
|---|---|
| `git add .` | Stage **all** changes (the `.` means "everything here") |
| `git add filename` | Stage just one file |
| `git commit -m "message"` | Save a snapshot with a short description |
| `git push` | Upload your snapshots to GitHub |
| `git pull` | Download changes made on GitHub down to your computer |

## One-time setup (per project)
| Command | What it does |
|---|---|
| `git init` | Turn a folder into a Git repo |
| `git remote add origin <url>` | Link this repo to a GitHub repo |
| `git push -u origin main` | First push (the `-u` sets the default so later you can just type `git push`) |

## Undo buttons (nothing is ever truly lost)
| Command | What it does |
|---|---|
| `git checkout -- filename` | Throw away un-saved changes to a file |
| `git restore filename` | Same thing, newer syntax |
| `git revert <commit>` | Make a *new* snapshot that undoes an old one |

## Good commit messages
Write them like you're finishing the sentence: *"This change will…"*
- ✅ `git commit -m "Add mom's lasagna recipe"`
- ✅ `git commit -m "Fix typo in welcome note"`
- ❌ `git commit -m "stuff"`
