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


Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ git add Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ git command -m "add commands to Readme.txt"
git: 'command' is not a git command. See 'git --help'.

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ git commit -m "add commands to Readme.txt"
[BAYANG_B1 2ad31a8] add commands to Readme.txt
 1 file changed, 115 insertions(+)

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ ^C

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B1)
$ git checkout BAYANG_B2
Switched to branch 'BAYANG_B2'

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B2)
$ git status
On branch BAYANG_B2
nothing to commit, working tree clean

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B2)
$ git add Education.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B2)
$ git commit -m "added college details in Education.txt"
[BAYANG_B2 f8ea387] added college details in Education.txt
 1 file changed, 3 insertions(+)

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B2)
$ git checkout BAYANG_B1 -- Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B2)
$ git status
On branch BAYANG_B2
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B2)
$ git add Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B2)
$ git commit -m "insert commands to Readme.txt"
[BAYANG_B2 9804cf0] insert commands to Readme.txt
 1 file changed, 115 insertions(+)


Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B2)
$ git checkout BAYANG_B3
Switched to branch 'BAYANG_B3'

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git add Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git checkout BAYANG_B3
Already on 'BAYANG_B3'

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git commit -m "inserr command"
On branch BAYANG_B3
nothing to commit, working tree clean

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git checkout BAYANG_B3
Already on 'BAYANG_B3'

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git status
On branch BAYANG_B3
nothing to commit, working tree clean

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git commit -m "insert command"
On branch BAYANG_B3
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Background.txt

no changes added to commit (use "git add" and/or "git commit -a")

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git add Background.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git commit -m "updated Background.txt and removed Test.py"
[BAYANG_B3 c3ddeaa] updated Background.txt and removed Test.py
 1 file changed, 4 insertions(+), 1 deletion(-)
Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git rm Test.py
rm 'Test.py'

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git status
On branch BAYANG_B3
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        deleted:    Test.py


Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git commit -m "remove Test.py"
[BAYANG_B3 d4439fd] remove Test.py
 1 file changed, 2 deletions(-)
 delete mode 100644 Test.py

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git checkout BAYANG_B2 -- Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git status
On branch BAYANG_B3
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git add Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git commit -m "insert commands"
[BAYANG_B3 e16c322] insert commands
 1 file changed, 240 insertions(+)

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B3)
$ git checkout BAYANG_B4
Switched to branch 'BAYANG_B4'

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B4)
$ git checkout BAYANG_B3 -- Readme.txt

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B4)
$ git rm Test.py
rm 'Test.py'

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B4)
$ git commit -m "remove Test.py"
[BAYANG_B4 861d7c8] remove Test.py
 2 files changed, 240 insertions(+), 2 deletions(-)
 delete mode 100644 Test.py

Thinker@DESKTOP-ED941M0 MINGW64 ~/BAYANGG_IT120_ACT1 (BAYANG_B4)
$ git status
On branch BAYANG_B4
nothing to commit, working tree clean






