_Some useful bits about git_

# git aliases

Gits UI is terrible. But it is very customizable, so here are some snippets from my `~/.gitconfig`:

```bash
[alias]
    # Short status report
    st = status -s 
    # Nicer log history of the current branch
    lg = log --graph --abbrev-commit --decorate --date=relative --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(cyan)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold red)%d%C(reset)' 
    # Nicer log history of all branches
    lga = log --graph --abbrev-commit --decorate --date=relative --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(cyan)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold red)%d%C(reset)' --all
    # Like lga, but also show which files changed for each commit
    ll = log --graph --abbrev-commit --decorate --date=relative --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(cyan)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold red)%d%C(reset)' --all --numstat
    # Use meld as diff
    meld = difftool -y --tool=meld

[pull]
    # So you don't always have to write `git pull --rebase`. Keeps the history clean and straight without any merging and branches. 
    rebase = true
```

If you run `./mach bootstrap`, it will also add some things into your config.
