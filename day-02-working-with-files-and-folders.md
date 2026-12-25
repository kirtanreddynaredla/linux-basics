# Day 2 - Working with Files and Folders

**Time:** 45-60 minutes

## Goal
Create, view, copy, move, rename, and delete files and folders, and edit a text file.

🔐 **Why this matters for security:** Incident responders copy evidence, check file types, and inspect file contents all day. You also need to be able to delete safely and never destroy something important by accident.

> We will build a practice area called `lab`. Everything you do today stays inside it.

---

## 1. Make a practice workspace - `mkdir`

```bash
cd ~
mkdir lab
cd lab
pwd
```
Expected output:
```
/home/student/lab
```
**Explanation:** `mkdir` = **m**a**k**e **dir**ectory.

Make several folders in one go, including nested ones:
```bash
mkdir -p projects/notes projects/scripts reports
ls
```
Expected output:
```
projects  reports
```
`-p` creates parent folders as needed (and doesn't complain if they already exist).

Show the structure as a tree:
```bash
tree
```
```
.
├── projects
│   ├── notes
│   └── scripts
└── reports

4 directories, 0 files
```

## 2. Create empty files - `touch`

```bash
touch hello.txt todo.txt
ls
```
```
hello.txt  projects  reports  todo.txt
```
**Explanation:** `touch` creates an empty file (or updates the timestamp of an existing one).

## 3. Put text into files

```bash
echo "My first Linux file" > hello.txt
echo "Learn permissions" >> hello.txt
cat hello.txt
```
Expected output:
```
My first Linux file
Learn permissions
```
**Explanation:**
* `>` **overwrites** the file with the output.
* `>>` **appends** to the end of the file.
* `cat` prints the whole file.

⚠️ **Careful:** `>` destroys the old contents without asking.

## 4. Edit with `nano` (a simple text editor)

```bash
nano todo.txt
```
Type a few lines, e.g.:
```
1. Finish Day 2
2. Practice commands
3. Ask a question
```
Then: **Ctrl + O** (save) → **Enter** (confirm name) → **Ctrl + X** (exit).

```bash
cat todo.txt
```
```
1. Finish Day 2
2. Practice commands
3. Ask a question
```

## 5. Viewing files in different ways

First create a longer file for practice (this command writes the numbers 1-100 into `numbers.txt`):
```bash
seq 1 100 > numbers.txt
```

| Command | What it does | Try it |
|---|---|---|
| `cat file` | print everything | `cat hello.txt` |
| `head file` | first 10 lines | `head numbers.txt` |
| `head -n 3 file` | first 3 lines | `head -n 3 numbers.txt` |
| `tail file` | last 10 lines | `tail numbers.txt` |
| `tail -n 3 file` | last 3 lines | `tail -n 3 numbers.txt` |
| `less file` | scroll through a file (**q** quits) | `less numbers.txt` |
| `wc -l file` | count lines | `wc -l numbers.txt` |

```bash
head -n 3 numbers.txt
tail -n 3 numbers.txt
wc -l numbers.txt
```
Expected output:
```
1
2
3
98
99
100
100 numbers.txt
```

🔐 `tail` and `less` are how you read big log files (Day 10).

## 6. Copy - `cp`

```bash
cp hello.txt hello_backup.txt
cp hello.txt projects/notes/
ls
ls projects/notes
```
Expected output:
```
hello.txt  hello_backup.txt  numbers.txt  projects  reports  todo.txt
hello.txt
```
Copy a whole folder (needs `-r` = recursive):
```bash
cp -r projects projects_copy
ls
```

## 7. Move and rename - `mv`

`mv` does both jobs.
```bash
mv todo.txt reports/                # move
mv hello_backup.txt old_hello.txt   # rename
ls
ls reports
```
Expected output:
```
hello.txt  numbers.txt  old_hello.txt  projects  projects_copy  reports
todo.txt
```

## 8. Delete - `rm` and `rmdir`

```bash
rm old_hello.txt
ls
```
```
hello.txt  numbers.txt  projects  projects_copy  reports
```

Delete a folder and everything in it:
```bash
rm -r projects_copy
ls
```

Ask before deleting (a safe habit while learning):
```bash
rm -i numbers.txt
```
```
rm: remove regular file 'numbers.txt'? y
```

`rmdir` removes only **empty** folders.

⚠️ **Careful:**
* There is **no undo** and no recycle bin.
* **Never** run `rm -rf /` or `rm -rf ~` or `rm -rf *` unless you completely understand what it does. `-r` = recursive, `-f` = force (no questions).
* Always `ls` first to check what the wildcard matches.

## 9. Wildcards (matching many files)

```bash
touch report1.txt report2.txt report3.txt notes.md image.png
ls *.txt
```
```
hello.txt  report1.txt  report2.txt  report3.txt
```
```bash
ls report?.txt
```
```
report1.txt  report2.txt  report3.txt
```
| Wildcard | Matches |
|---|---|
| `*` | any number of characters |
| `?` | exactly one character |
| `[abc]` | one of a, b or c |

## 10. What *kind* of file is this? - `file`

```bash
file hello.txt
file /bin/ls
file image.png
```
Expected output:
```
hello.txt: ASCII text
/bin/ls: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ...
image.png: empty
```
**Explanation:** `file` looks at the *contents*, not the name. 🔐 Malware often hides behind a fake extension (e.g. `invoice.pdf` that is really a program), and `file` reveals the truth.

## 11. Details about a file - `stat`

```bash
stat hello.txt
```
```
  File: hello.txt
  Size: 39        	Blocks: 8          IO Block: 4096   regular file
Access: (0664/-rw-rw-r--)  Uid: ( 1000/ student)   Gid: ( 1000/ student)
Access: 2026-12-25 10:30:11.000000000 +0000
Modify: 2026-12-25 10:29:58.000000000 +0000
Change: 2026-12-25 10:29:58.000000000 +0000
```
Timestamps (**M**odify, **A**ccess, **C**hange) are key evidence in digital forensics.

---

## Cheat box for today

| Command | Meaning |
|---|---|
| `mkdir -p a/b` | make folders |
| `touch f` | create empty file |
| `cat f` `head f` `tail f` `less f` | view file |
| `nano f` | edit file |
| `cp a b` `cp -r dir1 dir2` | copy |
| `mv a b` | move or rename |
| `rm f` `rm -r dir` `rm -i f` | delete |
| `file f` `stat f` | file info |
| `>` / `>>` | overwrite / append output to file |

---

## ✅ Practice Challenge
Inside `~/lab`:
1. Create folders `evidence/day1` and `evidence/day2`.
2. Create a file `evidence/day1/log.txt` containing the line `User login at 09:00`.
3. Copy it to `evidence/day2/log_copy.txt`.
4. Rename `log_copy.txt` to `log_backup.txt`.
5. Show the final structure using `tree evidence`.

<details><summary>Answer</summary>

```bash
cd ~/lab
mkdir -p evidence/day1 evidence/day2
echo "User login at 09:00" > evidence/day1/log.txt
cp evidence/day1/log.txt evidence/day2/log_copy.txt
mv evidence/day2/log_copy.txt evidence/day2/log_backup.txt
tree evidence
```
Output:
```
evidence
├── day1
│   └── log.txt
└── day2
    └── log_backup.txt

3 directories, 2 files
```
</details>

## ❓ Quick Quiz
1. What is the difference between `>` and `>>`?
2. Which command both moves and renames files?
3. Why is `file` useful for security?
4. What does `rm -r` do?

<details><summary>Answers</summary>

1. `>` overwrites; `>>` appends.
2. `mv`
3. It shows the real file type, regardless of the extension.
4. Deletes a folder and everything inside it (recursively).
</details>

⬅️ [Day 1](day-01-terminal-basics-and-navigation.md) | ➡️ [Day 3 - Pipes, Redirection and Text Processing](day-03-pipes-redirection-and-text-processing.md)
