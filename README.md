# OSLAB-5W2
It is an operating system lab
# Experiment 1(a): Practicing Basic UNIX Commands

## Aim
To practice basic UNIX commands.

## 1. GENERAL COMMANDS

```bash
# 1. Display current date and time
date

# Output:
![Date](WEEK1/EXP-1A/images/date.png)


# 2. Display date only
date +%D

# Output:
![Date](WEEK1/EXP-1A/images/dateD.png)


# 3. Display time only
date +%T

# Output:
![Time](WEEK1/EXP-1A/images/dateT.png)


# 4. Display year
date +%Y

# Output:
![Year](WEEK1/EXP-1A/images/dateY.png)


# 5. Display hour
date +%H

# Output:
![Hour](WEEK1/EXP-1A/images/dateH.png)


# 6. Display current month calendar
cal

# Output:
![Calendar](WEEK1/EXP-1A/images/calculator.png)


# 7. Display calendar of a year
cal 2026

# Output:
![Year Calendar](WEEK1/EXP-1A/images/calyear.png)


# 8. Display calendar of a specific month and year
cal 12 2026

# Output:
![Month Calendar](WEEK1/EXP-1A/images/calmonyear.png)


# 9. Display all logged-in users
who

# Output:
![Who](WEEK1/EXP-1A/images/who.png)


# 10. Display current user details
who am i

# Output:
![Who Am I](WEEK1/EXP-1A/images/whoami.png)


# 11. Display terminal name
tty

# Output:
![TTY](WEEK1/EXP-1A/images/tty.png)


# 12. Display operating system
uname

# Output:
![Uname](WEEK1/EXP-1A/images/uname.png)


# 13. Display kernel version
uname -r

# Output:
![Kernel Version](WEEK1/EXP-1A/images/uname%20-r.png)


# 14. Display node name
uname -n

# Output:
![Node Name](WEEK1/EXP-1A/images/uname%20-n.png)


# 15. Display given text
echo "Hello World"

# Output:
![Echo](WEEK1/EXP-1A/images/echotxt.png)


# 16. Display home directory
echo $HOME

# Output:
![Home](WEEK1/EXP-1A/images/echohome.png)


# 17. Basic calculator
bc

# Output:
![Calculator](WEEK1/EXP-1A/images/bc.png)


# 18. Print a file
lp file1

# Output:
![LP](WEEK1/EXP-1A/images/lpfile.png)


# 19. Display manual of a command
man ls

# Output:
![Manual](WEEK1/EXP-1A/images/man%20ls.png)


# 20. Display command history
history

# Output:
![History](WEEK1/EXP-1A/images/history.png)


# 21. Exit
exit

# Output:
![Exit](WEEK1/EXP-1A/images/exit.png)
```

## 2. DIRECTORY COMMANDS

```bash
# 22. Display present working directory
pwd

# Output:
![PWD](WEEK1/EXP-1A/images/pwd,mkdir.png)


# 23. Create a directory
mkdir dir

# Output:
![Mkdir](WEEK1/EXP-1A/images/pwd,mkdir.png)


# 24. Create multiple directories
mkdir dir1 dir2

# Output:
![Multiple Directories](WEEK1/EXP-1A/images/mkdirdir1.png)


# 25. Change directory
cd subdir

# Output:
![CD](WEEK1/EXP-1A/images/cd%20dir1.png)


# 26. Switch to home directory
cd

# Output:
![Home Directory](WEEK1/EXP-1A/images/cd.png)


# 27. Switch to root directory
cd /

# Output:
![Root Directory](WEEK1/EXP-1A/images/cdslash.png)


# 28. Move to parent directory
cd ..

# Output:
![Parent Directory](WEEK1/EXP-1A/images/cd...png)


# 29. Remove empty directory
rmdir subdir

# Output:
![Rmdir](WEEK1/EXP-1A/images/rmdir.png)
```

## 3. FILE COMMANDS

```bash
# 30. Create a file with contents
cat > file1

# Output:
![Create File](WEEK1/cat%20filename.png)


# 31. Display file contents
cat file1

# Output:
![Display File](WEEK1/cat%20display.png)


# 32. Append contents to a file
cat >> file1

# Output:
![Append File](WEEK1/cat%20append.png)


# 33. Copy a file
cp file1 file2

# 34. Copy with confirmation
cp -i file1 file2


# 35. Copy directory recursively
cp -r dir1 dir2

# 36. Rename a file
mv file1 file2

# 37. Move multiple files to a directory
mv f1 f2 f3 dir


# 38. Remove a file
rm file1

# 39. Remove all non-hidden files
rm *


# 40. Remove files and directories recursively
rm -r *

# 41. List files and directories
ls

# 42. Check a file or directory
ls file1

# 43. List files matching a pattern
ls name*


# 44. List hidden files
ls -a


# 45. List directory contents in columns
ls -x dir


# 46. Recursive listing
ls -R


# 47. Long listing
ls -l

# 48. Compare two files
cmp file1 file2

# 49. Count lines, words and bytes
wc file1


# 50. Change file permissions
chmod 740 file1
# Output:
![All File](WEEK1/EXP-1B/filecommands.png)

## Result
Thus, the basic UNIX commands were practiced and their outputs were verified successfully.