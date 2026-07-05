# 🔍 Nmap for Beginners

Nmap is a tool that helps you **see what devices and services are running on a network**.
Think of it like knocking on doors to see which ones are open.

---

## 🤔 What is Nmap?

Imagine a computer has 65,535 doors (called **ports**).
Each door may have a service behind it (web server, SSH, database).
Nmap **knocks on those doors** and tells you which ones are open.

---

## ⚙️ Install Nmap

```bash
sudo apt install nmap
nmap --version   # check it works
```

---

## 🎯 Your First Scan

```bash
nmap localhost       # scan your own computer (always safe!)
nmap 127.0.0.1      # same thing using IP
nmap scanme.nmap.org # official legal practice target
```

Output looks like:
```
PORT     STATE  SERVICE
22/tcp   open   ssh
80/tcp   open   http
443/tcp  open   https
```
This means port 22 (SSH), 80 (website), 443 (secure website) are open.

---

## 🔢 Common Port Numbers

| Port | Service | What it does |
|---|---|---|
| 21 | FTP | File transfer |
| 22 | SSH | Remote login |
| 80 | HTTP | Websites |
| 443 | HTTPS | Secure websites |
| 3306 | MySQL | Database |
| 8080 | HTTP Alt | Alternative web |

---

## 📝 Basic Commands

```bash
nmap localhost                    # scan your computer
nmap scanme.nmap.org              # scan legal practice target
nmap -p 80 192.168.1.1           # scan specific port
nmap -p 22,80,443 192.168.1.1    # scan multiple ports
nmap -F 192.168.1.1              # fast scan (top 100 ports)
nmap -sV 192.168.1.1             # show service versions
nmap -oN results.txt 192.168.1.1 # save results to file
nmap 192.168.1.0/24              # scan all devices on network
```

---

## ✅ Practice Checklist

- [ ] `nmap localhost`
- [ ] `nmap scanme.nmap.org`
- [ ] `nmap -sV localhost`
- [ ] `nmap -F localhost`

---

## ⚠️ Only scan computers you OWN or have permission to scan!
