# Linux Basics Practice and Cheat Sheet

The Linux commands I learned and practiced in this course, grouped by what they are used for.

---

## Navigating the file system

| Command | What it does | Example |
|---|---|---|
| `pwd` | Prints the working directory: the absolute path of the directory you're currently in | In your home directory with the username `analyst`, `pwd` returns `/home/analyst` |
| `whoami` | Returns the username of the current user | If your username is `analyst`, `whoami` returns `analyst` |
| `ls` | Lists the files and directories in the current working directory. Add an absolute or relative path to list another directory | `ls` returns items such as `logs` and `updates.txt`; from `/home/analyst`, `ls /home/analyst/projects` or `ls projects` lists the `projects` subdirectory |
| `cd` | Changes directories. Use a subdirectory name, an absolute path, or `..` to go up one level | From `/home/analyst`: `cd projects`. From `/home/analyst/projects`: `cd /home/analyst/logs`, or `cd ..` to go back to `/home/analyst` |

## Reading files

| Command | What it does | Example |
|---|---|---|
| `cat` | Displays the full content of a file | `cat updates.txt` returns everything in `updates.txt` |
| `head` | Displays the beginning of a file (first 10 lines by default). Use `-n` to choose how many lines | `head updates.txt` shows the first 10 lines; `head -n 5 updates.txt` shows the first 5 |
| `tail` | Displays the end of a file (last 10 lines by default). Useful for reading the most recent entries in a log file | `tail updates.txt` shows the last 10 lines |
| `less` | Displays a file one page at a time, so you can move forward and backward through it | `less updates.txt` |

## Searching and filtering

| Command | What it does | Example |
|---|---|---|
| | | |

## Managing files and directories

| Command | What it does | Example |
|---|---|---|
| | | |

## File permissions

| Command | What it does | Example |
|---|---|---|
| | | |

## Managing users

| Command | What it does | Example |
|---|---|---|
| | | |

## Getting help

| Command | What it does | Example |
|---|---|---|
| | | |

---

## Practice screenshots

_Add screenshots of your own terminal here._
