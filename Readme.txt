Thinker@DESKTOP-ED941M0 MINGW64 ~
$ mkdir BAYANGG_IT120_ACT1

Thinker@DESKTOP-ED941M0 MINGW64 ~
$ cd BAYANGG_IT120_ACT1

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1
$ touch Profile.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1
$ touch Education.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1
$ touch Background.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1
$ touch Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1
$ touch Test.py

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1
$ git init
Initialized empty Git repository in C:/Users/Thinker/BAYANGG_IT120_ACT1/.git/

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git add .

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   Background.txt
        new file:   Education.txt
        new file:   Profile.txt
        new file:   Readme.txt
        new file:   Test.py


Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git commit -m "initial commit - add all base files"
[master (root-commit) f1cccf4] initial commit - add all base files
 5 files changed, 13 insertions(+)
 create mode 100644 Background.txt
 create mode 100644 Education.txt
 create mode 100644 Profile.txt
 create mode 100644 Readme.txt
 create mode 100644 Test.py

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git status
On branch master
nothing to commit, working tree clean

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git add .

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git commit -m "add initial info to files"
On branch master
nothing to commit, working tree clean

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git branch BAYANG_B1

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git branch BAYANG_B2

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git branch BAYANG_B3

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git branch BAYANG_B4

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git status
On branch master
nothing to commit, working tree clean

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git branch
  BAYANG_B1
  BAYANG_B2
  BAYANG_B3
  BAYANG_B4
* master

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ get checkout BAYANG_B1
bash: get: command not found

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (master)
$ git checkout BAYANG_B1
Switched to branch 'BAYANG_B1'

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ git merge master
Already up to date.

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ git add Profile.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ git commit -m "added additional details in Profile.txt"
[BAYANG_B1 150836f] added additional details in Profile.txt
 1 file changed, 6 insertions(+)

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ git status
On branch BAYANG_B1
nothing to commit, working tree clean
