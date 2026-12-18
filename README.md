# Bandit Games

[source](https://overthewire.org/wargames/bandit/bandit1.html)

## Level 0

### Instructions

The goal of this level is for you to log into the game using SSH. The host to which you need to connect is bandit.labs.overthewire.org, on port 2220. The username is bandit0 and the password is bandit0. Once logged in, go to the Level 1 page to find out how to beat Level 1.

#### Commands:
- ssh

#### Solution

```bash

ssh -p 2220 bandit0@bandit.labs.overthewire.org

username: bandit0
password: bandit0


```


## Level 1

### Instructions

The password for the next level is stored in a file called readme located in the home directory. Use this password to log into bandit1 using SSH. Whenever you find a password for a level, use SSH (on port 2220) to log into that level and continue the game.

#### commands:

- ls
- cd
- cat
- file
- du
- find

#### Solution

```Markdown

Congratulations on your first steps into the bandit game!!
Please make sure you have read the rules at https://overthewire.org/rules/
If you are following a course, workshop, walkthrough or other educational activity,
please inform the instructor about the rules as well and encourage them to
contribute to the OverTheWire community so we can keep these games free!

The password you are looking for is: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR

```

```bash

ssh -p 2220 bandit1@bandit.labs.overthewire.org

username: bandit1
password: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR


```


## Level 2

### Instructions

The password for the next level is stored in a file called - located in the home directory

#### commands:

- ls 
- cd 
- cat 
- file 
- du 
- find

#### Solution:

```bash

cat /home/bandit1/-



ssh -p 2220 bandit2@bandit.labs.overthewire.org
username: bandit2
password: PK8fYLZg2hnHSz83plBL1iEPKdD3QToB

```