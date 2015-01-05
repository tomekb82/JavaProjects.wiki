- sprawdzenie różnic:
`$ git status .`

- zaciaganie zrodel z konkretnego brancha:

    git pull origin marek

- powrót do starego komita:
    git checkout e8777d8a3

- komitowanie:
`$ git commit -m "opis zmiany"`

- sprawdzenie branch'y:
`$ git branch`

- przejscie do konkretnego komitu:
`git checkout <hash>`

 - error: The following untracked working tree files would be overwritten by checkout:
	.../dir1/file1
	../dir1/file2
Please move or remove them before you can switch branches.
Aborting

$ sudo rm -r dir1

$ git checkout branch_tomekb
 
Switched to branch 'branch_tomekb'

- cofnięcie zmian:   
`$ git checkout <file>`

- sprawdzenie lokalnych roznic
`$ git difftool <file>`

- tworzenie branch'y
`$git checkout -b <branch>`

- pobranie zmian
`$ git log -n 2`

- wyswietlenie 2 ostatnich zmian szczegolowych
`$ git log -p -2`

- wyświetlanie zmian
`git log --pretty=format:"%h - %an, %ar : %s"`

- wyświetlenie informacji o konkretnym commicie
`$ git show bb0f1fa`

- różnice miedzy commitami (patch):

`git diff 0da94be  59ff30c > my.patch`

`git apply my.patch`

`[to samo fajniej z wykorzystaniem difftool]`

`$ git difftool bb0f1fa 2c8f290`

- różnice miedzy dwoma branchami
`git diff branch_1..branch_2`

- przywrócenie usuniętego pliku:
`$ git checkout HEAD ProcessTest.java`

`$ git clone https://tomekbelina@<...>.git`

`$ git checkout -b tomekb`

`$ git difftool .`

dodaj tylko zmodyfikowane pliki:
`$git add -u`

`$ git checkout master`

- ważne (!)
`$ git pull`

- zmiana branch'y
`git checkout tomekb`
`git checkout master`

- mergowanie
`git merge tomekb`

- Error: Untracked working tree file ‘xxxxx’ would be overwritten by merge.

    `$ git fetch --all`

   ` $ sudo git reset --hard origin/nazwaBrancha_tomekb `


-------------------------------------------------------

- konfiguracja GIT: `/home/tomek/.gitconfig`

`[alias]`

  `st = status`

  `ct = commit`

  `co = checkout`

  `hist = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold cyan)<%an>%Creset' --abbrev-commit --all`

  `dif = vimdiff`

`[core]`

    `editor = vim`

        `excludesfile = ~/.gitignore`

`[diff]`

        `tool = vimdiff`

`[merge]`

        `tool = vimdiff`

`[difftool]`

        `prompt = false`

`[color]`

        `ui = true`

`[user]`

        `name = Tomasz Belina`

        `email = tomasz.belina@bbb.com`

-----------------------------------------------------

- git -> vimdiff

$ git config --global diff.tool vimdiff
$ git config --global merge.tool vimdiff
$ git config --global difftool.prompt false
$ git config --global diff.tool vimdiff
$ git config --global difftool.prompt false
$ git config --global alias.d difftool
$ git config --global color.ui true

$ git log --stat
$ git log --pretty=format:"%h - %an, %ar : %s"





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
