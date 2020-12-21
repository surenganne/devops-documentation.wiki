## 2020-12-09 07.30 Basil's Meeting

## git using a command line.
In order to understand git using command line, we are trying to create 3 users git, tom & jerry on the same instance. Throughout this course, We will be talking about these users and their roles and what are they performing.

### How to install git?
Need to login as a root user using ``` sudo su - ```. By doing this, the installed software is available to all the users on this instance.

```
apt-get install git
```

In some cases, git is installed by default on the instance.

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

### How to login as ``` git ```, ``` tom ```, ``` jerry ```?

``` su - git ```


