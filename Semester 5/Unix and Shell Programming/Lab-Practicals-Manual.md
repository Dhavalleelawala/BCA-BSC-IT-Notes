# Lab Practicals Manual — Unix and Shell Programming

**Course Code:** 006301501  
**Course Name:** Unix and Shell Programming  
**Practical Hours:** 4 hrs/week × 15 = **60 hrs**  

---

## How to use this manual

1. Work in a **Linux/UNIX terminal** (or WSL Ubuntu).  
2. Create a folder: `mkdir -p ~/unixlab && cd ~/unixlab`  
3. Save scripts with `nano script.sh` or VS Code.  
4. Always: `chmod u+x script.sh` then `./script.sh` (or `bash script.sh`).  
5. Paste **commands + output** in the journal.

---

## Practical Index

| No. | Practical | Unit | Hours |
|---|---|---|---|
| 1 | Terminal vs DOS; architecture commands | 1 | 6 |
| 2 | Login info; inode; file types | 2 | 6 |
| 3 | Permissions and directory/file commands | 2 | 6 |
| 4 | Variables, quoting, if/test, arithmetic | 3 | 6 |
| 5 | Loops, case, redirection, pipes, background, nice | 3 | 6 |
| 6 | Arguments, shift; nohup / cron or at | 3 | 6 |
| 7 | split, cmp, diff, sort, uniq, cat, paste, join, cut | 3 | 6 |
| 8 | grep / egrep / fgrep | 4 | 6 |
| 9 | sed | 4 | 6 |
| 10 | awk reports | 4 | 6 |
| | **Total** | | **60** |

---

# Practical 1: First UNIX session (Unit 1)

## Objective
Compare UNIX with DOS. Identify kernel vs shell. Use general-purpose commands.

## Commands to run and record

```bash
echo $SHELL
uname -s -r
pwd
ls -l
cd
pwd
cd ..
pwd
cd
date
who
whoami
man ls          # q to quit
cal
```

## Journal (5 lines in your own words)
Kernel vs shell. Why `$` is not `#`.

## Viva
What is bash? What is `uname`?

---

# Practical 2: Inodes and identity (Unit 2)

## Objective
See inode numbers, file types, login-related files (read-only).

```bash
id
echo $HOME
ls -li $HOME | head
touch a.txt
ln a.txt b.txt
ls -li a.txt b.txt          # same inode
ln -s a.txt c.txt
ls -li a.txt c.txt          # different inode
ls -ld /tmp
file a.txt
stat a.txt
```

Draw: directory entry → inode → data blocks.

## Viva
Hard link vs soft link. What does `ls -i` show?

---

# Practical 3: Permissions (Unit 2)

```bash
mkdir p3 && cd p3
echo hello > note.txt
ls -l note.txt
chmod 600 note.txt
ls -l note.txt
chmod u+x note.txt
ls -l note.txt
chmod 644 note.txt
umask
umask 022
touch newf
ls -l newf
cd ..
ls -ld p3
chmod 700 p3
```

Also practise: `mkdir`, `cp`, `mv`, `rm`, `cat`, `head`, `tail`, `wc`.

**Do not** run `rm -rf /` or random `chmod 777` on system folders.

## Viva
Meaning of `755` and `644`. Why directory needs `x`.

---

# Practical 4: Variables and if (Unit 3)

**`p4_var.sh`**

```bash
#!/bin/bash
echo "HOME=$HOME"
echo "PATH=$PATH"
read -p "Your name: " name
export GREET="Hello $name"
echo "$GREET"
today=$(date +%F)
echo "Today $today"
```

**`p4_if.sh`**

```bash
#!/bin/bash
if [ $# -ne 1 ]
then
  echo "Usage: $0 filename"
  exit 1
fi
if [ -f "$1" ]
then echo "file"
elif [ -d "$1" ]
then echo "directory"
else echo "not found"
fi
```

**`p4_arith.sh`** — read two numbers, print `$((a+b))` and `expr $a + $b`.

## Viva
Why no spaces in `name=Asha`? What is `export`?

---

# Practical 5: Control, redirect, jobs (Unit 3)

**`p5_loop.sh`** — `for i in 1 2 3 4 5; do echo $i; done` and a `while` counter.

**`p5_case.sh`** — menu: 1 date, 2 who, 3 pwd.

Redirection:

```bash
ls > out.txt
date >> out.txt
cat out.txt
ls /no_such 2> err.txt
cat err.txt
who | wc -l
```

Background:

```bash
sleep 20 &
jobs
ps
```

If allowed: `nice -n 10 sleep 5 &`

## Viva
`>` vs `>>`. What is `&`? What is a pipe?

---

# Practical 6: Arguments and batch (Unit 3)

**`p6_args.sh`**

```bash
#!/bin/bash
echo "script=$0 count=$#"
echo "all=$*"
while [ $# -gt 0 ]
do
  echo "arg=$1"
  shift
done
```

Run: `bash p6_args.sh one two three`

**Batch (pick what the lab supports)**

```bash
nohup bash -c 'date; sleep 5; date' > nohup_demo.log 2>&1 &
cat nohup_demo.log
```

If `crontab` is allowed, add a comment in the journal showing a line that would run `date` every weekday at 17:00. If not allowed, write the line anyway as **theory**.

## Viva
`$1` vs `$#`. `shift`. `nohup`.

---

# Practical 7: File tools (Unit 3)

```bash
printf "banana\napple\ncherry\napple\n" > f1.txt
printf "apple\ndate\n" > f2.txt

split -l 2 f1.txt sp_
ls sp_*

cmp f1.txt f2.txt || true
diff f1.txt f2.txt

sort f1.txt
sort f1.txt | uniq
sort f1.txt | uniq -c

cat f1.txt f2.txt > merged.txt
paste f1.txt f2.txt

sort f1.txt -o s1.txt
sort f2.txt -o s2.txt
join s1.txt s2.txt || true

cut -c1-3 f1.txt
```

## Viva
Why `uniq` needs `sort` first. `cat` vs `paste` vs `join`.

---

# Practical 8: grep (Unit 4)

Use `students.txt` from Unit 4 notes (create it).

```bash
grep BCA students.txt
grep -n BCA students.txt
grep -v BCA students.txt
grep -i it students.txt
grep '^2' students.txt
grep '33$' students.txt
grep -E 'BCA|IT' students.txt
grep -F 'BCA' students.txt
grep -c BCA students.txt
```

**`p8.sh`** — save all BCA lines to `bca.txt` and count them.

## Viva
`-v` `-n` `-c`. egrep vs fgrep.

---

# Practical 9: sed (Unit 4)

```bash
sed 's/BCA/B.C.A./' students.txt
sed 's/:/ /g' students.txt
sed '2d' students.txt
sed -n '1,3p' students.txt
sed -n '/IT/p' students.txt
```

Create `change.sed`:

```
s/Asha/ASHA/
s/Ravi/RAVI/
```

```bash
sed -f change.sed students.txt
```

## Viva
What is `g` in `s///g`? What does `-n` do?

---

# Practical 10: awk (Unit 4)

```bash
awk -F: '{ print $2 }' students.txt
awk -F: '{ print NR, $2, $4 }' students.txt
awk -F: '$4+0 < 40 { print $2, "FAIL" }' students.txt
awk -F: 'BEGIN { t=0; n=0 }
{ t+=$4; n++ }
END { print "Average", t/n }' students.txt
```

**`report.awk`** — header, only BCA names and marks, END “Done”.

Pipeline:

```bash
grep ':BCA:' students.txt | awk -F: '{ print $2 }' | sort
```

## Viva
`$1` vs `$0`. BEGIN vs END. When awk is better than grep.

---

# Common mistakes

1. `name = Asha` (spaces around `=`).  
2. Forgetting `chmod +x`.  
3. `[ $a-eq 5 ]` missing spaces.  
4. `rm` with wrong path.  
5. Expecting `uniq` to work without `sort`.

---

**Syllabus:** [00-Course-Syllabus.md](./00-Course-Syllabus.md) · **Units:** [Unit1](./Unit1-Introduction.md) → [Unit4](./Unit4-Advance-Shell-Programming.md)
