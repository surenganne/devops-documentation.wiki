## 2020-12-09 07.30 Basil's Meeting

## git using a command line.
In order to understand git using command line, we are trying to create 3 users git, tom & jerry on the same instance. Throughout this course, We will be talking about these users and their roles and what are they performing.

### How to install git?
Need to login as a root user using ``` sudo su - ```. By doing this, the installed software is available to all the users on this instance.

```
apt-get install git
```

In some cases, git is installed by default on the instance.

example:
```
root@ip-172-31-6-47:~# apt-get install git
Reading package lists... Done
Building dependency tree       
Reading state information... Done
git is already the newest version (1:2.17.1-1ubuntu0.7).
0 upgraded, 0 newly installed, 0 to remove and 22 not upgraded.
```

### Create 3 users git, tom & jerry on the same ec2-instance

```
useradd -m -s /bin/bash git
useradd -m -s /bin/bash tom
useradd -m -s /bin/bash jerry
```

Let's also understand about ``` -m & -s ``` options.

``` useradd -m ``` will create a home directory for the user. 

example: ``` /home/tom ```

``` useradd -s /bin/bash ``` will let the user use the shell ``` /bin/bash ``` to execute the commands. We also have more options like ``` /bin/ksh ```, ``` /bin/sh ``` etc.,

### How linux users will login & logout?

``` su - git ``` is used to login as ``` git ``` user. Once you login, type ``` whoami ``` to check who you logged in as.

``` logout ``` will let you logout from the current user and take back to where you logged in from.

### What is a **repository**?
A software repository or a **repo** is usually used to store artifacts, or to mirror external repositories which may be inaccessible due to security restrictions. Such repositories may provide additional functionality, like access control, versioning, security checks for uploaded software.

### What is **local** and **remote** repository in Git?
Git has two sorts of repositories: one called **local**, another called **remote**. ... Git local repository is the one on which we will make local changes, typically this local repository is on our computer. Git remote repository is the one of the server that all team members use to exchange their changes. In most cases, such a remote repository is stored on a code hosting service like **GitHub** or on an **internal server**

### How to create a repository?
``` git init ``` is the command to create a repository (refer to **example1**)

``` git --bare init ``` is used to make your current directory as a git repository (refer to **example**)

example:
```
git@ip-172-31-6-47:~$ su - git
git@ip-172-31-6-47:~$ whoami
git
git@ip-172-31-6-47:~$ ls
git@ip-172-31-6-47:~$ mkdir retail-project
git@ip-172-31-6-47:~$ cd retail-project/
git@ip-172-31-6-47:~/retail-project$ git --bare init
Initialized empty Git repository in /home/git/retail-project/
git@ip-172-31-6-47:~/retail-project$ ls
HEAD  branches  config  description  hooks  info  objects  refs
git@ip-172-31-6-47:~/retail-project$ 
```
example1:

```
root@ip-172-31-6-47:~# su - tom
tom@ip-172-31-6-47:~$ mkdir my-retail-project
tom@ip-172-31-6-47:~$ cd my-retail-project/
tom@ip-172-31-6-47:~/my-retail-project$ pwd
/home/tom/my-retail-project
tom@ip-172-31-6-47:~/my-retail-project$ git init
Initialized empty Git repository in /home/tom/my-retail-project/.git/
tom@ip-172-31-6-47:~/my-retail-project$ ls -a
.  ..  .git
```

For our understanding, ``` /home/git/retail-project/ ``` will be our remote repository where **tom** & **jerry** will be committing & pushing the final code from their local repositories.

User tom has created a local repository (refer to **example1**) ``` /home/tom/my-retail-project/.git/ ``` and this is where he will be performing all code changes and committing, pushing, pulling or merging from or to **branches**.


### Download a sample code to tom's local repository and let's learn some git commands.

``` wget "https://www.knime.com/sites/default/files/org.knime.example.zip" ```

### Pre-requisites to commit:
git should know who you are when committing. Usually administrators add the users as members to a specific repositories in organizations.

``` 
git config --global user.email "john.doe@example.com"
git config --global user.name "John Doe"
``` 

Also before committing, We need to add the code to staging. To **add** the code to the staging, 

```
tom@ip-172-31-6-47:~/my-retail-project$ ls
META-INF  bin  build.properties  plugin.xml  src
tom@ip-172-31-6-47:~/my-retail-project$ git add META-INF bin build.properties plugin.xml src
```

In order to check the status of the code, we can simply run ``` git status ```. Look at the below outpu:

```
tom@ip-172-31-6-47:~/my-retail-project$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   META-INF/MANIFEST.MF
	new file:   bin/org/knime/example/NumericBin.class
	new file:   bin/org/knime/example/NumericBinModel$Interval.class
	new file:   bin/org/knime/example/NumericBinModel.class
	new file:   bin/org/knime/example/NumericBinnerCellFactory.class
	new file:   bin/org/knime/example/NumericBinnerNodeDialog.class
	new file:   bin/org/knime/example/NumericBinnerNodeFactory.class
	new file:   bin/org/knime/example/NumericBinnerNodeFactory.xml
	new file:   bin/org/knime/example/NumericBinnerNodeModel.class
	new file:   bin/org/knime/example/NumericBinnerNodePlugin.class
	new file:   bin/org/knime/example/NumericBinnerNodeView$1.class
	new file:   bin/org/knime/example/NumericBinnerNodeView$2.class
	new file:   bin/org/knime/example/NumericBinnerNodeView$3.class
	new file:   bin/org/knime/example/NumericBinnerNodeView$4.class
	new file:   bin/org/knime/example/NumericBinnerNodeView.class
	new file:   bin/org/knime/example/NumericBinnerViewPanel.class
	new file:   bin/org/knime/example/default.png
	new file:   bin/org/knime/example/package.html
	new file:   build.properties
	new file:   plugin.xml
	new file:   src/org/knime/example/NumericBin.java
	new file:   src/org/knime/example/NumericBinModel.java
	new file:   src/org/knime/example/NumericBinnerCellFactory.java
	new file:   src/org/knime/example/NumericBinnerNodeDialog.java
	new file:   src/org/knime/example/NumericBinnerNodeFactory.java
	new file:   src/org/knime/example/NumericBinnerNodeFactory.xml
	new file:   src/org/knime/example/NumericBinnerNodeModel.java
	new file:   src/org/knime/example/NumericBinnerNodePlugin.java
	new file:   src/org/knime/example/NumericBinnerNodeView.java
	new file:   src/org/knime/example/NumericBinnerViewPanel.java
	new file:   src/org/knime/example/default.png
	new file:   src/org/knime/example/package.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	.classpath
	.project
```

So, all the files under ``` /home/tom/my-retail-project/ ``` are now added to staging area except ```.classpath``` & ```.project```. We will look at little later.

### How to commit the changes?
```
git commit
```
is the actual command.

```
git commit -m "Add your comment before committing"
```
-m will let us add the comment

output:
```
tom@ip-172-31-6-47:~/my-retail-project$ git commit -m "This is my first commit"
[master (root-commit) bd4a96e] This is my first commit
 32 files changed, 1433 insertions(+)
 create mode 100644 META-INF/MANIFEST.MF
 create mode 100644 bin/org/knime/example/NumericBin.class
 create mode 100644 bin/org/knime/example/NumericBinModel$Interval.class
 create mode 100644 bin/org/knime/example/NumericBinModel.class
 create mode 100644 bin/org/knime/example/NumericBinnerCellFactory.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodeDialog.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodeFactory.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodeFactory.xml
 create mode 100644 bin/org/knime/example/NumericBinnerNodeModel.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodePlugin.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodeView$1.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodeView$2.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodeView$3.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodeView$4.class
 create mode 100644 bin/org/knime/example/NumericBinnerNodeView.class
 create mode 100644 bin/org/knime/example/NumericBinnerViewPanel.class
 create mode 100644 bin/org/knime/example/default.png
 create mode 100644 bin/org/knime/example/package.html
 create mode 100644 build.properties
 create mode 100644 plugin.xml
 create mode 100644 src/org/knime/example/NumericBin.java
 create mode 100644 src/org/knime/example/NumericBinModel.java
 create mode 100644 src/org/knime/example/NumericBinnerCellFactory.java
 create mode 100644 src/org/knime/example/NumericBinnerNodeDialog.java
 create mode 100644 src/org/knime/example/NumericBinnerNodeFactory.java
 create mode 100644 src/org/knime/example/NumericBinnerNodeFactory.xml
 create mode 100644 src/org/knime/example/NumericBinnerNodeModel.java
 create mode 100644 src/org/knime/example/NumericBinnerNodePlugin.java
 create mode 100644 src/org/knime/example/NumericBinnerNodeView.java
 create mode 100644 src/org/knime/example/NumericBinnerViewPanel.java
 create mode 100644 src/org/knime/example/default.png
 create mode 100644 src/org/knime/example/package.html
tom@ip-172-31-6-47:~/my-retail-project$ git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	.classpath
	.project

nothing added to commit but untracked files present (use "git add" to track)
```

When you run ``` git status -s ```, We still see two more files aren't committed.

output:
```
tom@ip-172-31-6-47:~/my-retail-project$ git status -s
?? .classpath
?? .project
tom@ip-172-31-6-47:~/my-retail-project$ 
```

Reason: When we committed initially, we ignored to commit the hidden files. Any file or directory that starts with **.** is considered as hidden file. Let's now commit these two files as well.

**Note**: So far, all these commits are done only in the **local** repository and not the **remote** repository.

Committing:
```
tom@ip-172-31-6-47:~/my-retail-project$ git add .classpath .project 
tom@ip-172-31-6-47:~/my-retail-project$ git status -s
A  .classpath
A  .project
tom@ip-172-31-6-47:~/my-retail-project$ git commit -m "Committing the missing files"
[master 1d4eeb8] Committing the missing files
 2 files changed, 41 insertions(+)
 create mode 100644 .classpath
 create mode 100644 .project
tom@ip-172-31-6-47:~/my-retail-project$ git status -s
tom@ip-172-31-6-47:~/my-retail-project$ 
```
### How to see list of commits?

```
git log
```

output:
```
tom@ip-172-31-6-47:~/my-retail-project$ git log
commit 1d4eeb868ec7af6e3dfc350ff22ad9d27d9a6d31 (HEAD -> master)
Author: John Doe <john.doe@example.com>
Date:   Mon Dec 21 07:16:13 2020 +0000

    Committing the missing files

commit bd4a96e8cfdbfecc1b844270eee1e441335c8d5e
Author: John Doe <john.doe@example.com>
Date:   Mon Dec 21 06:45:10 2020 +0000

    This is my first commit
tom@ip-172-31-6-47:~/my-retail-project$ 
```

### Made some changes to the code and committed.
output:
```
tom@ip-172-31-6-47:~/my-retail-project/src/org/knime/example$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   NumericBin.java
	modified:   NumericBinnerNodeDialog.java
	modified:   NumericBinnerNodeModel.java

no changes added to commit (use "git add" and/or "git commit -a")
tom@ip-172-31-6-47:~/my-retail-project/src/org/knime/example$ git status -s
 M NumericBin.java
 M NumericBinnerNodeDialog.java
 M NumericBinnerNodeModel.java
tom@ip-172-31-6-47:~/my-retail-project/src/org/knime/example$ git add .
tom@ip-172-31-6-47:~/my-retail-project/src/org/knime/example$ git status -s
M  NumericBin.java
M  NumericBinnerNodeDialog.java
M  NumericBinnerNodeModel.java
tom@ip-172-31-6-47:~/my-retail-project/src/org/knime/example$ git commit -m "Changed the support email id"
[master 52d191d] Changed the support email id
 3 files changed, 3 insertions(+), 3 deletions(-)
tom@ip-172-31-6-47:~/my-retail-project/src/org/knime/example$ git log
commit 52d191d369970bc1a4a662e95612fb10069bea7d (HEAD -> master)
Author: John Doe <john.doe@example.com>
Date:   Mon Dec 21 07:39:17 2020 +0000

    Changed the support email id

commit 1d4eeb868ec7af6e3dfc350ff22ad9d27d9a6d31
Author: John Doe <john.doe@example.com>
Date:   Mon Dec 21 07:16:13 2020 +0000

    Committing the missing files

commit bd4a96e8cfdbfecc1b844270eee1e441335c8d5e
Author: John Doe <john.doe@example.com>
Date:   Mon Dec 21 06:45:10 2020 +0000

    This is my first commit
```

### How to check the changes in commits?

``` git show <commit id> ```

output:
```
tom@ip-172-31-6-47:~/my-retail-project/src/org/knime/example$ git show 52d191d369970bc1a4a662e95612fb10069bea7d
commit 52d191d369970bc1a4a662e95612fb10069bea7d (HEAD -> master)
Author: John Doe <john.doe@example.com>
Date:   Mon Dec 21 07:39:17 2020 +0000

    Changed the support email id

diff --git a/src/org/knime/example/NumericBin.java b/src/org/knime/example/NumericBin.java
index 1f2d1ca..7637347 100644
--- a/src/org/knime/example/NumericBin.java
+++ b/src/org/knime/example/NumericBin.java
@@ -14,7 +14,7 @@
  *
  * If you have any questions please contact the copyright holder:
  * website: www.knime.com
- * email: contact@knime.com
+ * email: support@knime.com^M
  * ---------------------------------------------------------------------
  */
 package org.knime.example;
diff --git a/src/org/knime/example/NumericBinnerNodeDialog.java b/src/org/knime/example/NumericBinnerNodeDialog.java
index 9716bba..1ef1f30 100644
--- a/src/org/knime/example/NumericBinnerNodeDialog.java
+++ b/src/org/knime/example/NumericBinnerNodeDialog.java
@@ -14,7 +14,7 @@
  *
  * If you have any questions please contact the copyright holder:
  * website: www.knime.com
- * email: contact@knime.com
+ * email: support@knime.com
  * ---------------------------------------------------------------------
  */
 package org.knime.example;
diff --git a/src/org/knime/example/NumericBinnerNodeModel.java b/src/org/knime/example/NumericBinnerNodeModel.java
index ad21280..0ec1cba 100644
--- a/src/org/knime/example/NumericBinnerNodeModel.java
+++ b/src/org/knime/example/NumericBinnerNodeModel.java
@@ -14,7 +14,7 @@
  *
  * If you have any questions please contact the copyright holder:
  * website: www.knime.com
- * email: contact@knime.com
+ * email: support@knime.com
  * ---------------------------------------------------------------------
  */
 package org.knime.example;
tom@ip-172-31-6-47:~/my-retail-project/src/org/knime/example$ 
```