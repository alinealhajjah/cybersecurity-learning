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

**Filtering** means selecting data that matches a certain condition, such as a file extension or a string of text.

| Command | What it does | Example |
|---|---|---|
| `grep` | Searches a file and returns every line that contains a given string. Takes two arguments: the string to search for and the file to search through | `grep OS updates.txt` returns all lines containing `OS`; `grep error time_logs.txt` returns only the lines containing `error` |
| `\|` (pipe) | Sends the standard output of one command as the standard input of another command | `ls /home/analyst/reports \| grep users` lists only the file and directory names in `reports` that contain `users` |
| `find` | Searches for files and directories that meet given criteria (name, size, last modified time). The first argument is where to start searching, followed by options for the criteria | `find /home/analyst/projects` searches everything starting at the `projects` directory |
| `find -name` | Finds names containing a string. Case-sensitive. The string goes in quotes, and `*` is a wildcard for zero or more characters | `find /home/analyst/projects -name "*log*"` matches `log` but not `Log` or `LOG` |
| `find -iname` | Same as `-name`, but not case-sensitive | `find /home/analyst/projects -iname "*log*"` matches `log`, `Log` and `LOG` |
| `find -mtime` | Finds files and directories by when they were last modified, in days. `-` means less than, `+` means more than | `find /home/analyst/projects -mtime -3` returns items modified in the past 3 days; `-mtime +1` means more than 1 day ago |
| `find -mmin` | Same as `-mtime`, but in minutes instead of days | `find /home/analyst/projects -mmin -60` returns items modified in the past 60 minutes |

> **Note:** Piping is a general form of redirection. Use it whenever you want the output of one command to become the input of another, not only for filtering.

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
