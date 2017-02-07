#Some useful tips

 * To prevent git from always asking for your credentials when typing a command, you can follow [this instructions](https://help.github.com/articles/generating-ssh-keys/).

 * If you are using __GitBash in Windows__, it'd may come in handy to have this added to your _.bash_profile_ (create it in ~/.bash_profile if it doesn't exist already) to keep track of your commands history:
 
 ```
PROMPT_COMMAND='history -a'
 ```

 An example _.bash_profile_ from Jimmys PC is here:

 ```
#!/bin/sh

### KEEP HISTORY AFTER CLOSING WINDOW
### NOTE GITBASH ONLY SAVES HISTORY WHEN TYPING "exit" 
### IN THE COMMAND LINE TO EXIT GITBASH

PROMPT_COMMAND='history -a'

### ALIASES
alias ls="ls --color"
alias ll="ls --color -lhtra"
alias la="ls --color -a"
alias vim="vim -y"
alias nano="nano -w"
alias notepad="'C:\Program Files (x86)\Notepad++\notepad++.exe'"
 ```

 __Note__: Make sure you make this changes without Windows line endings. If you have used notepad, for example, which by default inserts those line endings, you can convert your bash_profile with ```dos2unix .bash_profile```.

* Add a `.bashrc` file. This isnt automatically read when using gitbash, so create it and then add this to your `.bash_profile` from [here](https://github.com/git-for-windows/git/issues/191):

```
if [ -f ~/.bashrc ]; then . ~/.bashrc; fi
```

* Infinite history with timestamps. Add the following to your `.bashrc` from [here](https://stackoverflow.com/questions/9457233/unlimited-bash-history)
```
# Eternal bash history.
# ---------------------
# Undocumented feature which sets the size to "unlimited".
# http://stackoverflow.com/questions/9457233/unlimited-bash-history
export HISTFILESIZE=
export HISTSIZE=
export HISTTIMEFORMAT="[%F %T] "
# Change the file location because certain bash sessions truncate .bash_history file upon close.
# http://superuser.com/questions/575479/bash-history-truncated-to-500-lines-on-each-login
export HISTFILE=~/.bash_eternal_history
# Force prompt to write history after every command.
# http://superuser.com/questions/20900/bash-history-loss
PROMPT_COMMAND="history -a; $PROMPT_COMMAND"
```




 * Also, a ___.gitconfig___ file may come in handy for git aliases (i.e. typing ```git st``` instead of ```git status``` or ```git push``` instead of ```git push origin master```), preventing git from always asking for your username, opening notepad++ automatically when you commit something without a message, etc. Here is an example _.gitconfig_ **THIS IS FOR WINDOWS ONLY! IN LINUX CHANGE THE LINE AUTOCLRF TO FALSE**:
 
 ```
# set your user tokens as environment variables, such as ~/.secrets
# See the README for examples.
[color]
  ui = true
[color "branch"]
  current = yellow reverse
  local = yellow
  remote = green
[color "diff"]
  meta = yellow bold
  frag = magenta bold
  old = red
  new = green
[alias]
  # add
  a = add # add
  chunkyadd = add --patch # stage commits chunk by chunk

  # via http://blog.apiaxle.com/post/handy-git-tips-to-stop-you-getting-fired/
  snapshot = !git stash save snapshot: $(date) && git stash apply stash@{0}
  snapshots = !git stash list --grep snapshot

  #via http://stackoverflow.com/questions/5188320/how-can-i-get-a-list-of-git-branches-ordered-by-most-recent-commit
  recent-branches = !git for-each-ref --count=15 --sort=-committerdate refs/heads/ --format='%(refname:short)'

  # branch
  b = branch -v # branch (verbose)

  # commit
  c = commit -m # commit with message
  ca = commit -am # commit all with message
  ci = commit # commit
  amend = commit --amend # ammend your last commit
  ammend = commit --amend # ammend your last commit

  # checkout
  co = checkout # checkout
  nb = checkout -b # create and switch to a new branch (mnemonic: "git new branch branchname...")

  # cherry-pick
  cp = cherry-pick -x # grab a change from a branch

  # diff
  d = diff # diff unstaged changes
  dc = diff --cached # diff staged changes
  last = diff HEAD^ # diff last committed change

  # log
  l = log --graph --date=short
  changes = log --pretty=format:\"%h %cr %cn %Cgreen%s%Creset\" --name-status
  short = log --pretty=format:\"%h %cr %cn %Cgreen%s%Creset\"
  simple = log --pretty=format:\" * %s\"
  shortnocolor = log --pretty=format:\"%h %cr %cn %s\"

  # pull
  pl = pull # pull

  # push
  ps = push # push

  # rebase
  rc = rebase --continue # continue rebase
  rs = rebase --skip # skip rebase

  # remote
  r = remote -v # show remotes (verbose)

  # reset
  unstage = reset HEAD # remove files from index (tracking)
  uncommit = reset --soft HEAD^ # go back before last commit, with files in uncommitted state
  filelog = log -u # show changes to a file
  mt = mergetool # fire up the merge tool

  # stash
  ss = stash # stash changes
  sl = stash list # list stashes
  sa = stash apply # apply stash (restore changes)
  sd = stash drop # drop stashes (destory changes)

  # status
  s = status # status
  st = status # status
  stat = status # status

  # tag
  t = tag -n # show tags with <n> lines of each tag message

  # svn helpers
  svnr = svn rebase
  svnd = svn dcommit
  svnl = svn log --oneline --show-commit
[format]
  pretty = format:%C(blue)%ad%Creset %C(yellow)%h%C(green)%d%Creset %C(blue)%s %C(magenta) [%an]%Creset
[mergetool]
  prompt = false
[mergetool "mvimdiff"]
  cmd = mvim -c 'Gdiff' $MERGED # use fugitive.vim for 3-way merge
  keepbackup = false
[merge]
  summary = true
  verbosity = 1
  tool = mvimdiff
[apply]
  whitespace = nowarn
[branch]
  autosetupmerge = true
[push]
  # 'git push' will push the current branch to its tracking branch
  # the usual default is to push all branches
    default = current
[core]
  autocrlf = false
  editor = 'C:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin
[advice]
  statusHints = false
[diff]
  # Git diff will use (i)ndex, (w)ork tree, (c)ommit and (o)bject
  # instead of a/b/c/d as prefixes for patches
  mnemonicprefix = true
    algorithm = patience
[rerere]
  # Remember my merges
  # http://gitfu.wordpress.com/2008/04/20/git-rerere-rereremember-what-you-did-last-time/
  enabled = true
[include]
  path = .gitconfig.user
[filter "lfs"]
    clean = git lfs clean %f
    smudge = git lfs smudge %f
    required = true
[user]
    name = your_name_here
    email = your_GitHub_email_here
```

You can customise this to have your details (username, path to preferred text/merge editor, etc). Once it's done, you can save it in _~/.gitconfig_. 



