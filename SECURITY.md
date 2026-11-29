# Security policy

## Supported versions

Only the latest release gets fixes. Every push to `main` ships a new release, so a fix is usually out within hours of
being merged.

## What counts

chunkfetti reads files that other people give you: saved worlds and region files, mod jars, and tile trees fetched by
the viewer. A report is welcome whenever any of those can make chunkfetti do something it shouldn't:

- **Code execution or memory-safety bugs** in the builder (for example, malformed NBT or region data).
- **Path traversal:** a world, jar or tile tree writing or reading outside the folder it was pointed at.
- **Runaway use:** a small crafted input that takes all your memory, disk or CPU (a "zip bomb").
- **Viewer bugs:** a tile tree that runs script in the viewer page or reads data from another site.
- **Release problems:** a tampered release download, or a CI workflow that leaks a token.

Not a vulnerability: a large world taking a long time to build, or a crash on input that isn't a valid world (please
open an ordinary issue for those).

## Reporting a vulnerability

**Please don't open a public issue.** Instead:

1. Go to the repository's **Security** tab.
2. Click **Report a vulnerability** (GitHub private vulnerability reporting).
3. Describe the problem, the version, and the smallest input that shows it. Please don't attach real game or mod
   files. A short script that writes the bad input is ideal.

You'll get a reply within 7 days. Once there's a fix, it goes into a release, and the advisory is published with
credit to you, unless you'd rather stay anonymous.
