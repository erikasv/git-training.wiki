# HEAD

When you clone this repository (from GitHub) HEAD points to the top commit on master, unless you choose another branch to clone, in that case it will point to the newest commit on the chosen branch.

HEAD is literally the pointer to the commit loaded in the current workspace, it usually points to the top commit of a branch but it can refer to a specific commit.

The state when you checkout to a specific commit is called *detached HEAD*, which is like a sandbox where you can commit new changes and discard all of them by doing another checkout, unless you create a new branch from there to keep the changes.

HEAD is a reference you can use in many situations, like checkout to the immediately previous commit or reset the changes in the working space to the last commit.

# Checkout

`git checkout <target>`

It updates the workspace according to the target.

## `git checkout <path>`

It discards the local changes on \<path\>

## `git checkout <branch>`

Changes the version on the workspace and updates HEAD to the specified branch.

```
      HEAD, master
        |
        v
A - B - C
  \
  D - E
      ^
      |
    develop

$ git checkout develop

      master
        |
        v
A - B - C
  \
  D - E
      ^
      |
  HEAD, develop
```

If the given branch doesn't exist locally, `<remote>/<branch>` will be tracked.

```
      HEAD, master
        |
        v
A - B - C
  \
  D - E - F - G
              ^
              |
          origin/develop

$ git checkout develop

      master
        |
        v
A - B - C
  \
  D - E - F - G
              ^
              |
    HEAD, develop, origin/develop
```

If the branch already exists and differ from remote, you'll need to update after the checkout, see [update project](TODO_update_project).

## `git checkout <commit>`

Loads the version of the specified commit. Given the following state:

```
A - B - C - D
            ^
            |
          HEAD
```

You can checkout to commit 'B' with one of the following:
* `git checkout B`
* `git checkout HEAD^^`
* `git checkout HEAD~2`

# Branch

git branch
git checkout -b
git branch -d
git branch -m
git push <remote> :<branch>

