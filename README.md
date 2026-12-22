# GitAssist

**Live site: https://gitassist.netlify.app/**

GitAssist is a single-page web app that helps you work with Git. You describe what you want to do, and it gives you the exact Git commands for your terminal. It can also read a diff and suggest a commit message, show you how to save a diff to a file, and generate `.gitignore` files.

Nothing about Git is hardcoded in the app. Commands, options, descriptions, commit types, commit guidance, and `.gitignore` templates are all fetched from GitHub when the page loads.

## Quick start

**Option 1: use the live site.** Open https://gitassist.netlify.app/ in any modern browser.

**Option 2: run it locally.**

1. Unzip `GitAssist.zip`.
2. Open `GitAssist/index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
3. Wait for the status line at the top to show something like `N git commands loaded live from github.com/git/git`.

No installation, build step, or server is needed. You only need an internet connection, because the app reads everything from GitHub.

## Features

### Command builder

1. Type what you want to do in the box, for example `undo my last commit but keep the changes`. The app suggests matching commands, ranked by how well their manual matches your words.
2. Or filter the full list of Git commands and pick one.
3. Fill in the options that the command's manual describes. Flags without a value appear as checkboxes. Flags that take a value, such as `-m <message>`, appear as text fields.
4. Add any extra arguments, such as file paths or branch names, in the "Extra arguments" box. Quotes work as you would type them in a terminal.
5. Copy the command for your terminal. Tick **Show every terminal** to see the command for all of them.

The guidance panel shows the command's summary, its synopsis, the first paragraphs of its manual, and a link to the full manual on GitHub.

### Terminal support

The app writes commands for:

- Bash
- Zsh (default on macOS)
- sh / dash
- fish
- PowerShell (Windows PowerShell and PowerShell 7)
- Command Prompt (cmd.exe)

The app picks a default based on your operating system. You can change it in the **Terminal** menu. The **Project folder** field adds a `cd` line to the commands.

### Get the full diff as a file

In the **Commit message from diff** tab, the "Get the full diff as a file" section covers:

- Staged changes (what `git commit` would save)
- Unstaged changes
- All changes on your branch compared with a base branch or commit
- The last commit

For each choice, it gives the save command for your terminal, a command to check the first lines of the file, and a short excerpt from the git diff manual.

### Commit message from a diff

Paste a diff, or upload a `.diff` or `.patch` file. GitAssist:

- lists the changed files with their status and line counts
- suggests a subject line, a commit type, and a body
- builds the commit command for your terminal

You can edit the subject, type, and body, and the commands update as you type. The commit type list and the commit guidance come from GitHub, and you can check the source links in the app.

### .gitignore templates

The **.gitignore templates** tab lists every template in `github/gitignore`. Choose one to see its contents and a command that creates `.gitignore` in your project folder.

## Where the data comes from

| What | Source on GitHub |
| --- | --- |
| Git command list, options, descriptions, examples | `Documentation/git-*.adoc` in [git/git](https://github.com/git/git) |
| Commit message guidance | `Documentation/SubmittingPatches` in git/git |
| Commit types (`feat`, `fix`, and so on) | `contributing-docs/commit-message-guidelines.md` in [angular/angular](https://github.com/angular/angular) |
| `.gitignore` templates | [github/gitignore](https://github.com/github/gitignore) |
| Default branch for each repository | GitHub REST API (`/repos/{owner}/{repo}`) |

The app asks GitHub for each repository's default branch, so it does not assume `main` or `master`.

## Using a GitHub token (optional)

Unauthenticated requests to the GitHub API are limited to 60 per hour. Each load uses only a few API calls, so this is rarely an issue. If you see a rate-limit message:

1. Create a personal access token on GitHub. A token with no special scopes is enough, because the app only reads public repositories.
2. Paste it into the **GitHub token** field at the top of the page.
3. Click **Reload from GitHub**.

The token stays in the page's memory only. It is not saved to disk and is not sent anywhere except to `api.github.com`.

## Troubleshooting

**The command list is empty or the status shows an error.**
Check your internet connection and whether GitHub is reachable in your browser. If the message mentions a rate limit, add a token as described above. Then click **Reload from GitHub**.

**The commit type list says "not loaded" or is empty.**
Angular changes its guidelines file occasionally. If the list is empty, you can still write the type yourself in the Subject line.

**A command in the list is missing.**
The app shows only commands whose manuals it could read. Reloading usually fixes temporary network failures.

**The commit message is not generated after uploading a diff.**
The app reads UTF-8 and UTF-16 files, with or without a byte-order mark. Windows PowerShell's `>` operator writes UTF-16 by default, so the diff from the save command still works. If you see "No changed files were found", the file is probably not a `git diff` output. The message shows the first line the app read, which helps identify the problem. Re-create the file with the save command for your terminal and upload it again.

## Limitations

- The app needs internet access every time it loads. It does not cache anything for offline use.
- Shell quoting rules and command structure, such as redirects and heredocs, are part of the app's code, because they describe how each shell works rather than Git content.
- The commit-message suggestions come from file paths and the words in added lines. Treat them as a starting point and check the result before committing.
- Options that Git documents with unusual syntax may appear as plain checkboxes. Use the **Extra arguments** box for anything the form does not cover.
- The app does not run Git commands for you. It writes them, and you run them in your own terminal.

## Project layout

```
GitAssist/
├── index.html   the whole app (HTML, CSS, and JavaScript in one file)
└── README.md    this file
```

## Privacy

GitAssist runs entirely in your browser. It sends requests only to `api.github.com` and `raw.githubusercontent.com`. Your diffs, project folder names, and commit messages stay in your browser and are not uploaded anywhere.
