_This doc explores the concepts and and on-disk representation of a Git repository and operations on it._

Git is a revision control system usually used for source code, though storing binary assets is acceptable and common (preferably small ones).

Git has a radically different architecture than RCSes that came before it, so be careful when trying to apply your understanding of another system (like CVS, Subversion, or MS SourceSafe) to learning Git.
Even some commands that seem similar probably don't behave the way you expect.

It is Git's innovative architecture that makes possible Git's two "killer" features:

* **Cheap Branches** — In most previous RCSes, creating a branch was an expensive and slow operation, which discourage casual branching.  In Git, creating a branch is almost zero effort, which has significantly informed the kinds of workflows that Git users have evolved and adopted.
* **Fully Peer-to-Peer** — Most previous RCSes relied on a central repository to provide access control and control commit acceptance / rejection.  Git is completely peer-to-peer, which means no repository is more special than any other — all can operate independently, and all can communicate with each other to share data.

## Domain Model

### Commits

Git thinks about its data more like a stream of snapshots.
A Git repository stores a representation of many snapshots of a tree of files (usually a tree of source code) which we will call the "project".

Every time you perform a _commit_, you creating a new snapshot of your project as it exists at that point.
Each snapshot has a timestamp, commit message, and a pointer to the previous snapshot in the stream.
This builds a chain of snapshots all the way back to your initial commit.

    C1  <-  C2  <-  C3  (you are here)

You can view the history of commits, compare any two (or more) commits, jump back to a previous snapshot, etc.

### Branches

A _branch_ is simply a lightweight movable pointer to a commit.
While commits are identified by a checksum (aka _hash_) called a _SHA-1_, branches are usually given nice, meaningful names like "edge" and "feature7".
(SHA-1s look like this: `8bb42b072078fe86a1b7568393bcd47929d3a784`)

**master**

Every new repository starts with a default branch called "master".
There is nothing special or magical about this branch other than the fact that it's created for you, and that nearly every repository you encounter will have it.

**HEAD / Current Branch**

Your git repository keeps track of your _current branch_.
(In a newly-created repository, that will obviously be "master".)
There is a special pointer called _HEAD_ that always points to the current branch.

At any time, you can switch to another branch by _checking out_ that branch.
When you do, HEAD will be re-pointed at the new branch.

    C1  <-  C2  <-  C3  <-  master  <-  HEAD

**Committing on a Branch**

Every time you perform a commit, the current branch pointer will be advanced (re-pointed) to that new commit.

    C1  <-  C2  <-  C3      =>    C1  <-  C2  <-  C3  <-  C4
                     ^                                     ^
                  master                                master

**Creating Branches**



