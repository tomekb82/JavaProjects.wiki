

Dodaj remote'a


    FORK repository from GitLab
    CLONE your repository locally

    $ git clone git@<ip>:<...>.git

    creating new branch:

    $ git branch login_TB
    $ git branch
      login_TB
    * master

    swtich to user branch:

    $ git checkout login_TB
    Switched to branch 'login_TB'
    $ git branch
    * login_TB
      master

    modyfy readme file i.e.:

## Przydatne linki

[Interaktywny Git tutorial](https://try.github.io/levels/1/challenges/1)

[Git workflows](https://www.atlassian.com/git/workflows) 

$ git config --global user.name "Tomasz Belina" 
$ git config --global user.email tomasz.belina@bbbb
$ git add README.md
$ git commit -m "dodaj uczestnika Tomasz Belina" 
$ git push origin login_TB 

    choose Create Merge Request in GitLab

important: in New Merge Request select development branch
Przydatne rzeczy:

    ignorowanie plików do komitowania: zmodyfikować/stworzyć plik .gitignore w katalogu domowym (//home/user/.gitignore)

build*properties*
.project
.settings
*.war
classes

    usuwanie zapisywanych w cache plikow do zakomitowania:

    git rm --cached -r <katalog_do_usuniecia>





$ git remote add upstream git@<ip>:<..>.git
$ git fetch upstream

Stworz wlasny branch i zaloguj sie do niego

$ git branch test_TB
$ git checkout test_TB

Pobierz dane z HEAD (gałąź master)

$ git merge upstream/dev-0.1

Normalna praca z repozytorium

$git add,commit, push (test_TB)
