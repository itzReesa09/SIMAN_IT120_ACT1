- FOLDER AND FILES

Claresa@claresa09 MINGW64 ~ (main)
$ mkdir SIMAN_IT120_Act1

Claresa@claresa09 MINGW64 ~ (main)
$ cd SIMAN_IT120_Act1

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ touch Profile.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ touch Education.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ touch Background.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ touch Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ touch Test.py

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git init
Initialized empty Git repository in C:/Users/Claresa/SIMAN_IT120_Act1/.git/

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git add .

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   Background.txt
        new file:   Education.txt
        new file:   Profile.txt
        new file:   Readme.txt
        new file:   Test.py


Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git commit -m "make 5 files"
[main (root-commit) 3af2e95] make 5 files
 5 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 Background.txt
 create mode 100644 Education.txt
 create mode 100644 Profile.txt
 create mode 100644 Readme.txt
 create mode 100644 Test.py

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git status
On branch main
nothing to commit, working tree clean

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Background.txt
        modified:   Education.txt
        modified:   Profile.txt
        modified:   Test.py

no changes added to commit (use "git add" and/or "git commit -a")

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git add .

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git commit -m "initial infos"
[main 5231474] initial infos
 4 files changed, 14 insertions(+)


- CREATE 4 BRANCHES

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git branch SIMAN_B1

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git branch SIMAN_B2

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git branch SIMAN_B3

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git branch SIMAN_B4

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git branch
  SIMAN_B1
  SIMAN_B2
  SIMAN_B3
  SIMAN_B4
* main


- BRANCH 1

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git checkout SIMAN_B1
Switched to branch 'SIMAN_B1'

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B1)
$ git merge main
Already up to date.

Claresa@claresa09MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B1)
$ git add Profile.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B1)
$ git commit -m "add profile info"
[SIMAN_B1 ecdbb74] add profile info
 1 file changed, 7 insertions(+), 1 deletion(-)

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B1)
$ git status
On branch SIMAN_B1
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Readme.txt

no changes added to commit (use "git add" and/or "git commit -a")

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B1)
$ git add Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B1)
$ git commit -m "Branch1 commands"
[SIMAN_B1 be92a80] insert git commands
 1 file changed, 122 insertions(+)


- BRANCH 2

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B1)
$ git checkout SIMAN_B2
Switched to branch 'SIMAN_B2'

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B2)
$ git status
On branch SIMAN_B2
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Education.txt

no changes added to commit (use "git add" and/or "git commit -a")

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B2)
$ git add Education.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B2)
$ git commit -m "add Education info"
[SIMAN_B2 bbbe409] add Education info
 1 file changed, 4 insertions(+), 1 deletion(-)

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B2)
$ git checkout SIMAN_B1 -- Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B2)
$ git status
On branch SIMAN_B2
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Readme.txt

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Readme.txt


Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B2)
$ git add Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B2)
$ git commit -m "branch2 commands"
[SIMAN_B2 af6de20] branch2 commands
 1 file changed, 168 insertions(+)


-BRANCH 3

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B2)
$ git checkout SIMAN_B3
Switched to branch 'SIMAN_B3'

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git status
On branch SIMAN_B3
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Background.txt

no changes added to commit (use "git add" and/or "git commit -a")

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git add Background.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git commit -m "add Background info"
[SIMAN_B3 498c8f6] add Background info
 1 file changed, 3 insertions(+), 1 deletion(-)

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git rm Test.py
rm 'Test.py'

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git commit -m "remove Test.py"
[SIMAN_B3 530b412] remove Test.py
 1 file changed, 2 deletions(-)
 delete mode 100644 Test.py

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git checkout SIMAN_B2 -- Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git status
On branch SIMAN_B3
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Readme.txt

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Readme.txt


Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git add Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git commit -m "branch3 commands"
[SIMAN_B3 05215d2] branch3 commands
 1 file changed, 217 insertions(+)


- BRANCH 4

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B3)
$ git checkout SIMAN_B4
Switched to branch 'SIMAN_B4'

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B4)
$ git checkout SIMAN_B3 -- Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B4)
$ git commit -m "readme from b3"
[SIMAN_B4 8ac0fb6] readme from b3
 1 file changed, 249 insertions(+)

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B4)
$ git rm Test.py
rm 'Test.py'

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B4)
$ git commit -m "remove Test.py"
[SIMAN_B4 266d5fa] remove Test.py
 1 file changed, 2 deletions(-)
 delete mode 100644 Test.py

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B4)
$ git status
On branch SIMAN_B4
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Readme.txt

no changes added to commit (use "git add" and/or "git commit -a")

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B4)
$ git add Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B4)
$ git commit -m "branch4 commands"
[SIMAN_B4 7590821] branch4 commands
 1 file changed, 28 insertions(+)


- ALL INFORMATIONS IN MAIN

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (SIMAN_B4)
$ git checkout main
Switched to branch 'main'

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git checkout SIMAN_B1 -- Profile.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git checkout SIMAN_B2 -- Education.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git checkout SIMAN_B3 -- Background.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git checkout SIMAN_B4 -- Readme.txt

Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Background.txt
        modified:   Education.txt
        modified:   Profile.txt
        modified:   Readme.txt


Claresa@claresa09 MINGW64 ~/SIMAN_IT120_Act1 (main)
$ git commit -m "all informations"
[main d07d5df] all informations
 4 files changed, 309 insertions(+), 3 deletions(-)