# ctf-writeups
Documentation of my Capture The Flag (CTF) challenge solutions. CTFs are security competitions where you solve challenges to find hidden "flags" — they're one of the best ways to build real penetration testing skills.

## 🎯 Platforms

### OverTheWire: Bandit
Bandit teaches Linux command line fundamentals through a series of security challenges. Each level requires finding a password to access the next level via SSH.

**Progress: Level 0 → 10 ✅**

#### Level 0
**Objective:** Log into the game via SSH
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
# Password: bandit0
```
**Concept learned:** SSH basics, connecting to remote servers

#### Level 0 → 1
**Objective:** Find password stored in a file called `readme`
```bash
cat readme
```
**Concept learned:** Reading files with `cat`

#### Level 1 → 2
**Objective:** Read a file named `-` (dashed filename)
```bash
cat ./-
```
**Concept learned:** Handling special character filenames with `./`

#### Level 2 → 3
**Objective:** Read a file with spaces in the name
```bash
cat "spaces in this filename"
# or
cat spaces\ in\ this\ filename
```
**Concept learned:** Handling filenames with spaces

#### Level 3 → 4
**Objective:** Find a hidden file in the `inhere` directory
```bash
cd inhere
ls -al
cat .hidden
```
**Concept learned:** Hidden files (dot files), `ls -al`

#### Level 4 → 5
**Objective:** Find the only human-readable file in `inhere`
```bash
file inhere/-file0*
cat inhere/-file07
```
**Concept learned:** `file` command to identify file types

#### Level 5 → 6
**Objective:** Find file that is human-readable, 1033 bytes, not executable
```bash
find inhere -readable -size 1033c ! -executable
```
**Concept learned:** `find` command with multiple filters

#### Level 6 → 7
**Objective:** Find file owned by user bandit7, group bandit6, 33 bytes
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```
**Concept learned:** Searching entire filesystem, redirecting errors with `2>/dev/null`

#### Level 7 → 8
**Objective:** Find password next to the word "millionth" in data.txt
```bash
grep "millionth" data.txt
```
**Concept learned:** `grep` for searching text in files

#### Level 8 → 9
**Objective:** Find the only line that occurs once in data.txt
```bash
sort data.txt | uniq -u
```
**Concept learned:** `sort` and `uniq` commands, piping `|`

#### Level 9 → 10
**Objective:** Find human-readable strings preceded by `=` characters
```bash
strings data.txt | grep "=="
```
**Concept learned:** `strings` command to extract readable text from binary files

### TryHackMe
- ✅ **Pre-Security Path** — Certificate earned March 2026
- 🔄 **Jr Penetration Tester Path** — In progress

## 🎯 Goals
- [ ] Complete Bandit level 20
- [ ] Complete TryHackMe Jr Penetration Tester
- [ ] Start HackTheBox challenges
- [ ] Participate in a live CTF competition
- [ ] Earn eJPT certification
