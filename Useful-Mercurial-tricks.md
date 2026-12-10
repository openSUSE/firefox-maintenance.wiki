_A small collection of aliases and functions to make your life easier when working with Mercurial._

**Sadly, this is now outdated, as Mozilla moved from mercurial to git. Kept only as an archive here.**

# Importing patches

Add these to your `.bashrc:`

```bash
function patches_import {
    if [ $# -ne 1 ]; then
        echo "Usage: patches_import SPEC"
        echo "Where SPEC: Where spec-file is located"
        return 1
    fi
 
    SPEC="$1"
    if [ ! -f "$SPEC" ]; then
        echo "File \"$SPEC\" does not exist"
        return 1
    fi
 
    if [ ! -d "$PWD/.hg" ]; then
        echo "Current working directory is not a mercurial repo!"
        return 1
    fi
 
    # Import patches
    spec_patch_series "$SPEC" | cut -f2 -d\< | tac | while read p; do hg qimport "$p"; done
}
 
function patches_apply {
    # Apply patches
    while hg qpush; do hg qrefresh; done
}
```

With them, you can easily import and apply patches.

# Empty the patch queue

Add this function to your `~/.bashrc`:
```bash
function clear_mq {
    # Get name of current queue
    ACTIVE_NAME="$(hg qqueue --active)"
 
    # Create new queue
    hg qqueue -c "${ACTIVE_NAME}_tmp" || return
    hg qqueue --purge "$ACTIVE_NAME" || return
    hg qqueue --rename "$ACTIVE_NAME"
}
```

And add this alias to your `~/.hgrc`:
```
[alias]
qclear = !source ~/.bashrc && clear_mq
```

An alias that launches a shell-script does not source `.bashrc`, therefore we have to do it manually in order to have the above function available.

One can of course use the bash-function without defining the alias, but now one has the ability to do `hg qclear` to remove all imported patches and start from scratch.

**Note:** The patches have to be unapplied! So do `hg qpop -a` first!

# Activate shelve

To have something similar to git stash, activate the builtin plugin "shelve":
```
[extensions]
shelve =
```

# Only pipe output to less if its longer than one page

I got quite annoyed by Mercurials default behavior to pipe every hg status to less, even if the repo is clean and there is nothing to show.

To deactivate this, I added this to `.hgrc`:
```
[pager]
pager = LESS=FRSXQ less
quiet = True
```

Now only output (no matter if its `hg log`, or `hg status` or any other) that is longer than a page is piped to less. Otherwise its doing a cat.

# Using external diff-viewer

`hg diff` is ok for a quick glance, but in order to understand the changes, one has to see the surrounding code. For this, one can configure an external diff-viewer:
```
[extensions]
extdiff =
 
[extdiff]
cmd.meld =
cmd.vimdiff =
```

Now you can, in addition to `hg diff` also call `hg meld` or `hg vimdiff` and open the current diff in any of these programs.

# Useful aliases
```
[alias]
# To see the changes as a diff-file of a specific revision. Use like: hg show <rev>
show = log --patch --verbose --rev
# Nicer log-command
lg = log --graph --style=compact
```
