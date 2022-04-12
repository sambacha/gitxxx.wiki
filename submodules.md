# Git Submodules

```shell
git config --global status.submoduleSummary true
git config --global diff.submodule log
git config --global pull.rebase = preserve
git submodule update — init — recursive
git config --global alias.spush 'push --recurse-submodules=on-demand'
```

```env
GIT_PS1_DESCRIBE_STYLE=branch
```
```shell
git config --global alias.spull '!git pull && git submodule sync --recursive && git submodule update --init --recursive'

git config --global alias.spull '__git_spull() { git pull "$@" && git submodule sync --recursive && git submodule update --init --recursive; }; __git_spull'
```

### Git Spull
```shell
#! /bin/bash
# git-spull
git pull "$@" &&
  git submodule sync --recursive &&
  git submodule update --init --recursive
```

Git Config
```config
diff.submodule = log
fetch.recurseSubmodules = on-demand
status.submoduleSummary = true 
```
### Updating 
```shell
git pull
git submodule sync — recursive
git submodule update — init — recursive
