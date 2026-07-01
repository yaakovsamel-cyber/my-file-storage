# 📁 My File Storage

A little playground for learning **Git** and **GitHub**. Think of it as a personal
"cloud folder" whose entire history is saved — every change you make is recorded,
and you can always look back (or undo).

> New to this? Read top to bottom once. Every command you need is in here.

---

## 🧠 First, the one idea that confuses everyone

- **Git** = a tool *on your computer* that takes snapshots ("commits") of your files.
- **GitHub** = a *website* that stores a copy of those snapshots online, so you have
  a backup and can access it anywhere.

You do work locally with **Git**, then "push" it up to **GitHub**. That's the whole game.

---

## 📂 What's in this project

```
my-file-storage/
├── README.md            ← you are here
├── GIT_CHEATSHEET.md    ← the ~12 commands you'll actually use
├── .gitignore           ← a list of files Git should ignore
├── LICENSE              ← permission for others to use your files
├── documents/           ← drop documents here
│   ├── welcome.md
│   └── recipes.md       ← try editing this one!
├── notes/
│   └── first-note.md
└── images/              ← drop images here (.gitkeep keeps the empty folder)
```

💡 **Learning nugget:** Git doesn't track *empty* folders. The trick is to put a
tiny placeholder file inside (conventionally named `.gitkeep`) — that's why
`images/` has one.

---

## 🚀 Getting this onto GitHub (do this once)

Your files already live in a local Git repo (I set that up). Now let's copy it to GitHub.

### Step 1 — Make a repository on GitHub.com
1. Go to **https://github.com/new**
2. **Repository name:** `my-file-storage`
3. Leave it **empty** — do **NOT** check "Add a README" (you already have one).
4. Choose **Public** (anyone can see) or **Private** (just you). Either is fine for practice.
5. Click **Create repository**.

### Step 2 — Connect your local folder to it and upload
GitHub will show you commands. Yours will look like this (replace `USERNAME` with
your GitHub username — likely **`yaakovsamel-cyber`**):

```bash
cd ~/Desktop/my-file-storage
git remote add origin https://github.com/USERNAME/my-file-storage.git
git branch -M main
git push -u origin main
```

That's it — refresh the GitHub page and your files are there. 🎉

> **Heads up on the password prompt:** GitHub no longer accepts your account password
> in the terminal. When it asks, either (a) paste a **Personal Access Token**
> (github.com → Settings → Developer settings → Personal access tokens), or
> (b) the easiest route — install the **GitHub CLI** and run `gh auth login`, which
> logs you in through your browser and remembers you. (Ask Claude to set this up.)

---

## 🔁 The everyday loop (this is 90% of Git)

After you've done the one-time setup, your daily rhythm is just three steps:

```bash
git add .                        # 1. stage your changes ("include these")
git commit -m "describe change"  # 2. save a snapshot with a message
git push                         # 3. upload the snapshot to GitHub
```

Say it as: **add → commit → push.** Repeat forever.

---

## 🧪 Things to try (experiments!)

1. **Edit a file:** open `documents/recipes.md`, add your favorite recipe, then run
   the add → commit → push loop. Watch it change on GitHub.
2. **Add a new file:** create `notes/todo.md`, write a to-do list, and push it.
3. **Add an image:** drop a photo into `images/`, then add → commit → push.
4. **See your history:** run `git log --oneline` to view every snapshot you've made.
5. **Edit on GitHub itself:** click a file on GitHub → the ✏️ pencil → make a change →
   "Commit changes". Then run `git pull` locally to bring that change down. (This is
   how you "sync" the two copies.)
6. **Break something on purpose:** delete a file, run `git status` to see Git notice,
   then `git checkout -- .` to undo it. Nothing is ever really lost.

---

## 📚 Where to learn more
- GitHub's own 15-min intro: https://docs.github.com/en/get-started/quickstart/hello-world
- Interactive Git practice: https://learngitbranching.js.org
- The cheat sheet in this repo: [`GIT_CHEATSHEET.md`](GIT_CHEATSHEET.md)

Have fun — you literally cannot break anything permanently. That's the point of Git. 🙂
