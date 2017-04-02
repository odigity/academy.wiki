* [The Object DB](#the-object-db)
    * [Object Types](#object-types)
* [Refs and HEAD](#refs-and-head)

---

We're going to discuss how Git stores data, and in particular, the contents of the following Git files:

```
.git/HEAD
.git/objects/e6/
.git/objects/e6/9de29bb2d1d6434b8b29ae775ad8c2e48c5391
.git/refs/heads/
.git/refs/heads/master
.git/refs/heads/foo
.git/refs/tags/
.git/refs/tags/foo_demo
```

## The Object DB

Git stores all committed data as _objects_ in an on-disk object database under `.git/objects`.
The object's name is the SHA-1 of the object's contents, and determines where the object will be written:

* the first two digits are mapped to a subdirectory
* the last thirty-eight digits are used as the filename

Thus, an object that hashes to `e69de29bb2d1d6434b8b29ae775ad8c2e48c5391` will be stored in `.git/objects/e6/9de29bb2d1d6434b8b29ae775ad8c2e48c5391`.

### Object Types

There are four types of Git objects:

* **Blob** (Binary Large OBject) — Stores the contents of a file in your project.  (Does not store filename, timestamp, or any other metadata.)
* **Tree** — The equivalent of a directory; contains a list of file names, each with some type bits and a reference to a blob or tree object.
* **Commit** — Contains:
    * author name & email
    * timestamp
    * log message
    * zero or more references to parent commit objects
    * a reference to the root tree object
* **Tag** — Contains a reference to another object + some metadata.  (Only used when creating an _annotated_ tag, not a _lightweight_ tag.)

## Refs and HEAD


