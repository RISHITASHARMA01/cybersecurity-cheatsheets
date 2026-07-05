# 🐧 Linux Commands for Beginners

Linux is the most popular OS used in cybersecurity.
This guide teaches you the **most important commands** in simple language.

---

## 📁 Navigation (Moving Around)

```bash
pwd           # show current folder (like "where am I?")
ls            # list files in current folder
ls -la        # list ALL files including hidden ones
cd Downloads  # go into Downloads folder
cd ..         # go back one folder
cd ~          # go to home folder
clear         # clear the screen
```

---

## 📄 Working with Files

```bash
touch file.txt          # create empty file
mkdir myfolder          # create folder
cat file.txt            # read a file
echo "hello" > file.txt # write text to file
echo "more" >> file.txt # add text to file (don't overwrite)
cp file.txt backup.txt  # copy a file
mv old.txt new.txt      # rename a file
rm file.txt             # delete a file
rm -rf folder           # delete entire folder
```

---

## 🔍 Searching

```bash
grep "word" file.txt         # find word in file
grep -r "word" /folder       # find word in all files
find / -name "myfile.txt"    # find file by name
which python3                # find where program is installed
```

---

## 🌐 Network Commands

```bash
ping google.com          # test internet connection
ping -c 4 google.com     # ping only 4 times
ip addr                  # show your IP address
ip link show             # show network interfaces
nslookup google.com      # find IP of a website
curl http://neverssl.com # download a webpage
ss -tulpn                # show open ports
```

---

## 👤 User Commands

```bash
whoami          # show your username
id              # show user ID and groups
sudo command    # run command as admin
passwd          # change your password
last            # show recent logins
```

---

## 📋 Reading Files

```bash
cat file.txt         # show whole file
less file.txt        # read page by page (press Q to quit)
head file.txt        # show first 10 lines
tail file.txt        # show last 10 lines
tail -f file.txt     # watch file update live (Ctrl+C to stop)
```

---

## 🔒 Permissions

```bash
ls -la               # see file permissions
chmod +x script.py   # make file runnable
chmod 600 secret.txt # only you can read/write it
```

---

## 📝 Security Log Files

```bash
sudo tail -f /var/log/auth.log              # watch login attempts live
sudo grep "Failed" /var/log/auth.log        # find failed logins
sudo grep "Invalid user" /var/log/auth.log  # find invalid usernames
last                                         # show who logged in
```

---

## ⚙️ System Info

```bash
uname -a             # Linux version
df -h                # disk space
free -h              # RAM usage
top                  # running programs (press Q to quit)
```

---

## ⌨️ Keyboard Shortcuts

| Shortcut | What it does |
|---|---|
| Ctrl + C | Stop running command |
| Ctrl + L | Clear screen |
| Tab | Auto-complete |
| ↑ arrow | Previous command |

---

## ✅ Practice Checklist

- [ ] `pwd` then `ls -la`
- [ ] `mkdir test && cd test && touch hello.txt`
- [ ] `echo "Hello!" > hello.txt && cat hello.txt`
- [ ] `ping -c 4 google.com`
- [ ] `ip addr`
- [ ] `whoami`
- [ ] `top` (press Q to quit)
