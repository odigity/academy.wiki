* [init](#init)
* [add](#add)
* [commit](#commit)
* [branch](#branch)
* [checkout](#checkout)
* [merge](#merge)
* [status](#status)
* [diff](#diff)
* [log](#log)

---

## init

    $ git init

Creates the initial `.git/` subdirectory.
Starts with `master` branch, with `HEAD` pointed to it.

## add

    $ git add <files|dirs>

An add performs the following:

* Adds the current version of the file to the index.
* Adds a blob object to the object DB for the current version of the file if that version isn't already stored.

Directories are processed recursively — all files in the entire subtree (and the directories that contain them) will be added.

Empty directories are not added, which is why you will sometimes see people add an empty file called `.keep` inside them if they want them to be added.

    $ git add -A|--all

Adds the current version of all files are already tracked.

## commit

    $ git commit

A commit performs the following:

* Adds a tree object to the object DB for the staged version of each directory if that version isn't already stored.
* Adds a commit object to the object DB with the commit metadata and a reference to the root tree object and previous commits (if any).
* Moves the current branch forward (points current branch to the new commit).

Git will open your default editor to enter your commit message.
After you save and exit the editor, the commit will complete.

    $ git commit -m "log message"

Specify the commit message inline instead of launching an editor.

    $ git commit -a

Will perform the equivalent of `git add -A` before performing the commit.

## branch

## checkout

## merge

## status

## diff

## log

