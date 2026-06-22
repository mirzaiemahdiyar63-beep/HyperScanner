# ⚡ HyperScanner

An async Cloudflare IPv4 scanner for finding low latency IPs.

HyperScanner scans Cloudflare IP ranges, checks response speed using ping, optionally tests TCP ports, and sorts results from fastest to slowest.

No Python installation required.  
Just download the EXE and run.

---

## ✨ Features

- ⚡ Fast asynchronous scanning
- ☁️ Automatic Cloudflare IPv4 range fetching
- 📡 Real ICMP ping latency check
- 🔌 TCP port testing
- 📊 Live progress bar
- 🚀 Scan speed display
- 🔢 Custom IP scan amount
- ⚙️ Adjustable workers
- 📁 Automatic result saving
- 🖥️ Simple CMD interface

---

## 🚀 Download

Go to:

Releases

Download:

HyperScanner.exe

Run the file and start scanning.

No Python.  
No setup.  
No dependencies.

---

## 📖 Usage

After opening HyperScanner:

===========================
       HyperScanner
===========================

[+] Getting Cloudflare IPs...

The program will guide you through the scan options.

---

## 🔢 IP Amount

Choose how many IPs you want to scan.

Example:

How many IPs scan?:

> 5000

Press Enter to scan all available Cloudflare IPs.

---

## ⚙️ Workers

Workers control the scan speed.

Example:

Workers (default 500):

Higher values may increase speed depending on your system and network.

---

## 🔍 Scan Modes

### 1) Ping Only

Checks IP response speed.

Example:

104.xx.xx.xx | 25ms


### 2) Ping + Port

Checks:

- Ping latency
- Open TCP ports
- Connection speed

---

## 🔌 Available Ports

Default ports:

443  
2053  
2083  
2087  
2096  
8443

You can select custom ports before scanning.

Example:

Select ports:

1,2,6

Tests:

443  
2053  
8443

---

## 📊 Results

Results are automatically sorted by lowest ping.

Example:

========== RESULTS ==========

1) 104.xx.xx.xx:443

Ping 28ms  
TCP 35ms


Lower latency usually means faster response.

---

## 📁 Output

After scanning, HyperScanner creates:

hyperscanner_results.txt

Containing scan results.

---

## ⚠️ Notes

- Results depend on your internet connection and location.
- The fastest IP for one user may not be the fastest for another user.
- Performance can change over time.
- Port availability may vary.

---

## 🔮 Future Updates

- GUI version
- Better ranking system
- More scanning options
- More export formats

---

## 📜 License

MIT
