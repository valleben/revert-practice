## visual scenario with bash

```bash
admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ git clone git@github.com:valleben/revert-practice.git revert-practice
Cloning into 'revert-practice'...
warning: You appear to have cloned an empty repository.

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd revert-practice/

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ echo "file 1" > file1.txt && git add . && git commit -m "commit 1: add file1.txt"
echo "file 2" > file2.txt && git add . && git commit -m "commit 2: add file2.txt"
echo "file 3" > file3.txt && git add . && git commit -m "commit 3: add file3.txt"
echo "file 4" > file4.txt && git add . && git commit -m "commit 4: add file4.txt"
echo "file 5" > file5.txt && git add . && git commit -m "commit 5: add file5.txt"
git push -u origin main
warning: in the working copy of 'file1.txt', LF will be replaced by CRLF the next time Git touches it
[main (root-commit) fef254e] commit 1: add file1.txt
 1 file changed, 1 insertion(+)
 create mode 100644 file1.txt
warning: in the working copy of 'file1.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file2.txt', LF will be replaced by CRLF the next time Git touches it
[main 7e2add4] commit 2: add file2.txt
 1 file changed, 1 insertion(+)
 create mode 100644 file2.txt
warning: in the working copy of 'file1.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file2.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file3.txt', LF will be replaced by CRLF the next time Git touches it
[main 103ae5a] commit 3: add file3.txt
 1 file changed, 1 insertion(+)
 create mode 100644 file3.txt
warning: in the working copy of 'file1.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file2.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file3.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file4.txt', LF will be replaced by CRLF the next time Git touches it
[main 725f505] commit 4: add file4.txt
 1 file changed, 1 insertion(+)
 create mode 100644 file4.txt
warning: in the working copy of 'file1.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file2.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file3.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file4.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'file5.txt', LF will be replaced by CRLF the next time Git touches it
[main 80485af] commit 5: add file5.txt
 1 file changed, 1 insertion(+)
 create mode 100644 file5.txt
Enumerating objects: 15, done.
Counting objects: 100% (15/15), done.
Delta compression using up to 16 threads
Compressing objects: 100% (9/9), done.
Writing objects: 100% (15/15), 1.04 KiB | 1.04 MiB/s, done.
Total 15 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), done.
To github-valleben:valleben/revert-practice.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git log --oneline
80485af (HEAD -> main, origin/main) commit 5: add file5.txt
725f505 commit 4: add file4.txt
103ae5a commit 3: add file3.txt
7e2add4 commit 2: add file2.txt
fef254e commit 1: add file1.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ ls
file1.txt  file2.txt  file3.txt  file4.txt  file5.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git revert HEAD --no-edit
[main c4fad69] Revert "commit 5: add file5.txt"
 Date: Thu Dec 17 16:30:30 2026 +0200
 1 file changed, 1 deletion(-)
 delete mode 100644 file5.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git log --oneline
c4fad69 (HEAD -> main) Revert "commit 5: add file5.txt"
80485af (origin/main) commit 5: add file5.txt
725f505 commit 4: add file4.txt
103ae5a commit 3: add file3.txt
7e2add4 commit 2: add file2.txt
fef254e commit 1: add file1.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ ls
file1.txt  file2.txt  file3.txt  file4.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git push
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 251 bytes | 251.00 KiB/s, done.
Total 2 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github-valleben:valleben/revert-practice.git
   80485af..c4fad69  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git revert --no-edit 725f505 103ae5a
[main 697e6bc] Revert "commit 4: add file4.txt"
 Date: Thu Dec 17 16:32:47 2026 +0200
 1 file changed, 1 deletion(-)
 delete mode 100644 file4.txt
[main e2c1845] Revert "commit 3: add file3.txt"
 Date: Thu Dec 17 16:32:47 2026 +0200
 1 file changed, 1 deletion(-)
 delete mode 100644 file3.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git log --oneline
e2c1845 (HEAD -> main) Revert "commit 3: add file3.txt"
697e6bc Revert "commit 4: add file4.txt"
c4fad69 (origin/main) Revert "commit 5: add file5.txt"
80485af commit 5: add file5.txt
725f505 commit 4: add file4.txt
103ae5a commit 3: add file3.txt
7e2add4 commit 2: add file2.txt
fef254e commit 1: add file1.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ ls
file1.txt  file2.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 489 bytes | 489.00 KiB/s, done.
Total 4 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 1 local object.
To github-valleben:valleben/revert-practice.git
   c4fad69..e2c1845  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git diff 7e2add4 HEAD

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git fetch

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git diff 7e2add4 origin/main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ ls
file1.txt  file2.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/revert-practice (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```