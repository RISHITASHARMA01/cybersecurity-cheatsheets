# 🦈 Wireshark for Beginners

Wireshark lets you **see all data travelling through your network**.
Think of it like reading every letter passing through a post office.

---

## 🤔 What is Wireshark?

When your computer talks to the internet, it sends tiny pieces of data called **packets**.
Wireshark **captures and shows you these packets** in a readable way.

---

## ⚙️ Install Wireshark

```bash
sudo apt install wireshark
wireshark        # open graphical version
tshark           # open terminal version
```

---

## ▶️ How to Start Capturing

1. Open Wireshark
2. Double-click your WiFi interface (wlp0s20f3)
3. Packets start appearing!
4. Press red square button to stop

---

## 🎨 Packet Colors

| Color | Meaning |
|---|---|
| 🟢 Green | Normal TCP traffic |
| 🔵 Blue | DNS queries |
| ⬛ Black | TCP errors |

---

## 🔍 Display Filters (type in filter bar)

```
http          show only website traffic
dns           show only DNS lookups
tcp           show only TCP traffic
icmp          show only ping traffic
arp           show only ARP traffic

ip.addr == 192.168.1.1      traffic from/to this IP
ip.src == 192.168.1.1       traffic FROM this IP
tcp.port == 80              HTTP traffic
tcp.port == 22              SSH traffic
udp.port == 53              DNS traffic

http && ip.src == 192.168.1.1    combine filters
dns || http                       DNS OR HTTP
!arp                              exclude ARP
```

---

## 🧪 Practice Exercises

**See ping packets:**
```bash
# Terminal 1: start Wireshark, filter: icmp
# Terminal 2:
ping -c 4 google.com
```

**See DNS queries:**
```bash
# Wireshark filter: dns
nslookup youtube.com
```

**See HTTP traffic:**
```bash
# Wireshark filter: http
curl http://neverssl.com
```

---

## 🖥️ TShark (Terminal Version)

```bash
tshark -i wlp0s20f3 -c 20           # capture 20 packets
tshark -i wlp0s20f3 -f "port 53"    # DNS only
tshark -i wlp0s20f3 -w capture.pcap # save to file
tshark -r capture.pcap               # read saved file
```

---

## ✅ Practice Checklist

- [ ] Open Wireshark and start capture
- [ ] Ping google.com and filter `icmp`
- [ ] Run nslookup and filter `dns`
- [ ] Run curl http://neverssl.com and filter `http`
- [ ] Right-click a packet → Follow → TCP Stream

---

## ⚠️ Only capture traffic on YOUR OWN network!
