## Welcome to the Revert_and_Reset wiki!

Git Restore

![image](https://user-images.githubusercontent.com/58244012/215042540-898ff7f8-fb3e-4846-8a2d-2f5cc23bc494.png)
![image](https://user-images.githubusercontent.com/58244012/215042614-22b88319-94f0-4875-8879-8281be0c2ec1.png)


uja@ubuntu:~$ mkdir my_project
rutuja@ubuntu:~$ cd my_project/
rutuja@ubuntu:~/my_project$ git init
Initialized empty Git repository in /home/rutuja/my_project/.git/
rutuja@ubuntu:~/my_project$ git config --global user.name "rutuja"
rutuja@ubuntu:~/my_project$ git config --global user.email "girmerutu@gmail.com" 
rutuja@ubuntu:~/my_project$ git status
On branch master

Initial commit

nothing to commit (create/copy files and use "git add" to track)
rutuja@ubuntu:~/my_project$ vim firstfile.txt
rutuja@ubuntu:~/my_project$ git add firstfile.txt 
rutuja@ubuntu:~/my_project$ git commit -m "Added first file "
[master (root-commit) 911921f] Added first file
 1 file changed, 1 insertion(+)
 create mode 100644 firstfile.txt
rutuja@ubuntu:~/my_project$ vim secondfile.txt
rutuja@ubuntu:~/my_project$ git add secondfile.txt 
rutuja@ubuntu:~/my_project$ git commit -m "Added the second file "
[master e8e5956] Added the second file
 1 file changed, 1 insertion(+)
 create mode 100644 secondfile.txt
rutuja@ubuntu:~/my_project$ git log --decorate --oneline
e8e5956 (HEAD -> master) Added the second file
911921f Added first file
rutuja@ubuntu:~/my_project$ vim thirdfile.txt
rutuja@ubuntu:~/my_project$ gid add .
The program 'gid' is currently not installed. You can install it by typing:
sudo apt install id-utils
rutuja@ubuntu:~/my_project$ git  add .
rutuja@ubuntu:~/my_project$ git diff
rutuja@ubuntu:~/my_project$ git commit -m "Added the third file "
[master afead1a] Added the third file
 1 file changed, 2 insertions(+)
 create mode 100644 thirdfile.txt
rutuja@ubuntu:~/my_project$ vim thirdfile.txt 
rutuja@ubuntu:~/my_project$ git diff
diff --git a/thirdfile.txt b/thirdfile.txt
index 054fc16..ae1821b 100644
--- a/thirdfile.txt
+++ b/thirdfile.txt
@@ -1,2 +1,5 @@
 This is the gadbad file
 
+
+I'm trying to fix the third file
+
rutuja@ubuntu:~/my_project$ vim secondfile.txt 
rutuja@ubuntu:~/my_project$ git diss
git: 'diss' is not a git command. See 'git --help'.

Did you mean this?
	diff
rutuja@ubuntu:~/my_project$ git diff
diff --git a/secondfile.txt b/secondfile.txt
index 4062cf8..7ab97e8 100644
--- a/secondfile.txt
+++ b/secondfile.txt
@@ -1 +1,3 @@
 This is the second file 
+
+this is something im trying to add
diff --git a/thirdfile.txt b/thirdfile.txt
index 054fc16..ae1821b 100644
--- a/thirdfile.txt
+++ b/thirdfile.txt
@@ -1,2 +1,5 @@
 This is the gadbad file
 
+
+I'm trying to fix the third file
+
rutuja@ubuntu:~/my_project$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   secondfile.txt
	modified:   thirdfile.txt

no changes added to commit (use "git add" and/or "git commit -a")
rutuja@ubuntu:~/my_project$ git checkout secondfile.txt
rutuja@ubuntu:~/my_project$ git checkout thirdfile.txt
rutuja@ubuntu:~/my_project$ git status
On branch master
nothing to commit, working directory clean
rutuja@ubuntu:~/my_project$ git diff
rutuja@ubuntu:~/my_project$ 


