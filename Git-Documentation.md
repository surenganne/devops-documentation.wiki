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