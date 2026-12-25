# Files and changes

Look at the project folder from the phone, review what the agent changed, and commit and push it with git. The phone never edits a file.

## Open the folder

- In a conversation: three dots, then **Files** or **Changes**.
- On an agent's page: **Files** or **Changes** under the folder.

## Look at files

![The files page with three numbered markers](images/app-files.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Changes** | Opens the git changes |
| 2 | A folder | Tap to open |
| 3 | A file | Its size and time. Tap to read it |

You see the first 256 KB of a file. Pictures and other files that are not text cannot be shown.

### Files with secrets

Every value in an `.env` file is hidden before it leaves the PC. In other files, known kinds of keys and passwords are hidden.

![An .env file with two numbered markers](images/app-file-secrets.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Warning | Says that the values are hidden |
| 2 | Hidden values | You see the names only |

This covers known patterns. A password written in an unusual way can still show.

## Review the changes

The **Changes** page works when the folder is a git project.

![The changes page with seven numbered markers](images/app-changes.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Branch | The branch you are on, and whether it is up to date |
| 2 | Online branch | Where a push goes |
| 3 | Refresh | Reads the changes again |
| 4 | A file | Tap to see what changed |
| 5 | **Stage** | Puts this file in the next commit |
| 6 | **Stage all** | Puts all of them in |
| 7 | **Commit message** | Say what you changed |

Tap a file to see its lines:

![A changed file with four numbered markers](images/app-changes-diff.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | File | Tap again to close |
| 2 | Numbers | Lines added and removed |
| 3 | Line with - | The old text |
| 4 | Line with + | The new text |

## Commit

1. Tap **Stage** next to the files you want, or **Stage all**.
2. Write a message under **Commit message**.
3. Tap **Commit**.

![A commit being prepared, with five numbered markers](images/app-changes-commit.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Message | What this commit does |
| 2 | "files staged" | How many files go in |
| 3 | **Commit** | Saves them as one commit on the PC |
| 4 | **Pull** | Gets new commits from the online branch |
| 5 | **Push** | Sends your commits to the online branch |

**Unstage** takes a file out again.

## Push and pull

1. Tap **Push** or **Pull**.
2. Read the question and confirm.

![The question before a push, with two numbered markers](images/app-changes-push.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Push** | Sends the commits |
| 2 | **Cancel** | Goes back |

- A push is never forced. If the online branch has commits you do not have, nothing changes.
- A pull only moves forward. It never makes a merge and never overwrites your changes.
- After a pull, the app warns you when settings of an agent changed. Look at them before you start the agent again.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| "Git said" with a text about your name and email | Git on the PC does not know who you are | Run these once on the PC: `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"` |
| The push is refused | The online branch has newer commits | Tap **Pull**, then **Push** |
| The pull is refused | Your branch and the online one both have new commits, or a changed file is in the way | Solve it at the PC, or ask the agent to do it |
| The push fails with a sign-in error | Git on the PC would ask for a password, and CHERNOBYL never opens that question | Push once from a terminal on the PC, so git remembers the sign-in |
| "No change history here" | The folder is not a git project | Nothing, or run `git init` in it on the PC |
| "Only part of a project" | The folder is inside a git project, but not its top folder | Add the top folder of the project on the PC |
| "Git is missing" | Git is not installed on the PC | Install it and restart CHERNOBYL |
| "Not linked to an online branch" | The branch was never pushed | Push it once from the PC with `git push -u origin <branch>` |
| "Not a text file" | The app shows text only | Open it on the PC |
| A new file is not on the list | The page was open before the agent made it | Tap refresh |

## Next steps

- [Terminal](Terminal)
- [Sessions](Sessions)
