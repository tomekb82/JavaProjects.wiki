[alias]
  st = status
  ct = commit
  co = checkout
  hist = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold cyan)<%an>%Creset' --abbrev-commit --all
  dif = vimdiff
[core]
    editor = vim
        excludesfile = ~/.gitignore
[diff]
        tool = vimdiff
[merge]
        tool = vimdiff
[difftool]
        prompt = false
[color]
        ui = true
[user]
        name = Tomasz Belina
        email = tomasz.belina@qualent.eu
