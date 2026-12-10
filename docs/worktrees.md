# Worktrees in Pi Web

Pi Web can show all Git worktrees for one project in the sidebar. Use this when you want to keep separate checkouts for different branches, while keeping the project's sessions grouped together.

## When the Worktree Control Appears

The worktree switcher appears below the project picker when the selected directory is a Git repository root.

It is hidden when:

- The selected directory is not a Git repository.
- The selected directory is inside a repository, but not the repository root.
- Git cannot read the repository's worktree list.

If you are inside a repo subdirectory, open the repository root from the project picker to manage worktrees.

## Switching Worktrees

Use the worktree switcher to choose which checkout Pi Web should use for new work in that project.

Switching worktrees affects:

- New sessions started from the sidebar.
- The file Explorer.
- File mentions inserted from the Explorer.

Existing sessions stay grouped under the same project. Opening an existing session moves the effective working directory back to that session's checkout.

A new session can also pick its checkout right above the message box. While a new chat is still empty, a small bar there shows its project and, at a repository root, its worktree. Choosing another one moves the new chat there, keeping what you have typed, attached images, and the model and reasoning level you picked (a model the other project does not offer goes back to automatic). It offers the same project and worktree menus as the sidebar's Files tab, with `Use default directory` and `Open another project...` for any other folder; only the Files tab removes worktrees. A project's `+` in the sidebar starts the new chat in the worktree you are using for that project (or in the main checkout of another project); use the bar to pick a different one.

The project group's `⋯` menu also offers **Open in new tab**. It opens a new chat in the same directory the group's `+` would use, without switching the original browser tab or copying its conversation or draft. Merely opening the new tab does not create a session or send a prompt.

## Creating a Worktree

Choose `New worktree...` from the worktree menu and enter a branch name. From the bar above an empty new chat, the new chat then moves into the new worktree.

Pi Web creates the checkout at:

```text
<repo>-worktrees/<branch>
```

For example, if the main checkout is:

```text
/Users/alex/Documents/Workspace/pi-web
```

and you create branch `codex/worktree-help`, the worktree is created under:

```text
/Users/alex/Documents/Workspace/pi-web-worktrees/codex-worktree-help
```

Set `PI_WEB_WORKTREE_BASE_DIR` to put those folders elsewhere. An absolute value names a parent directory that several servers can share, and each repository still keeps its own `<repo name>-worktrees` inside it: with `PI_WEB_WORKTREE_BASE_DIR=/srv/checkouts`, the same worktree is `/srv/checkouts/pi-web-worktrees/codex-worktree-help`. A relative value names that repository's own folder, resolved against its root, so `PI_WEB_WORKTREE_BASE_DIR=.worktrees` puts it at `/Users/alex/Documents/Workspace/pi-web/.worktrees/codex-worktree-help`, inside the checkout. Restart the server after changing it; existing worktrees stay where they are.

Putting the checkouts inside the repository is the usual answer for a Pi Web in a container that mounts only the repository: the folder travels with the mount, no second mount is needed, and a *removed* worktree still names its repository, exactly as the default beside it does. The cost is that the main checkout sees the folder as untracked — `git status` lists `.worktrees/`, and `git add -A` there would record each worktree as an empty gitlink — so add the folder to `.gitignore` or `.git/info/exclude`.

Mounting a sibling named `<repo>-worktrees` stays closest to the default, and an absolute base outside the repository is the one layout where a *removed* worktree cannot be traced back by name: those sessions group as a project of their own. While a checkout stands, sessions group correctly in every layout.

If the branch already exists, Pi Web adds a worktree for that branch. If it does not exist, Pi Web creates the branch from the current `HEAD`.

## Removing a Worktree

In the Files tab's worktree menu, use the remove button next to a non-main worktree to remove that checkout.

Removing a worktree does not delete:

- The Git branch.
- Pi Web session history.
- The main checkout.

If the worktree has uncommitted or untracked files, Git refuses the removal. Pi Web then offers a force remove action. Force removal discards the uncommitted files in that checkout, so use it only when you no longer need those changes.

## Sessions and Worktrees

Pi Web groups sessions by project root, so sessions from the main checkout and linked worktrees appear together.

Each session still remembers the working directory it was created with. That means:

- A session started in a worktree continues to use that worktree path.
- A session started in the main checkout continues to use the main checkout.
- If a worktree has been removed, old sessions from it stay visible under the project so you can still find the history.

## Troubleshooting

**I do not see the worktree switcher.**
Select a Git repository root. A repo subdirectory shows a small hint instead of the switcher; a non-Git directory shows the project picker alone.

**A branch cannot be added as a worktree.**
Git allows a branch to be checked out in only one worktree at a time. Switch to the existing worktree for that branch, or remove it first.

**A removed worktree still shows up in Git.**
Git can keep prunable worktree records after a checkout disappears. Pi Web filters those out of the switcher.

**The Explorer shows a different branch than the open chat.**
The Explorer follows the selected worktree. The chat follows the opened session. Click the session again to move the sidebar back to that session's checkout.
