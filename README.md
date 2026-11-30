# 🔥 Burp Suite Professional – Kali Linux

**Professional Web Application Security Testing Setup**

A complete installation and configuration guide for Burp Suite Professional on Kali Linux.

## 📌 Features

- Oracle JDK 21 installation
- Burp Suite download
- Burp Suite installation
- JAR execution
- Terminal alias (`burppro`)
- Automated installation scripts
- Java version verification

## 📥 1. Download Burp Suite Pro

Download:

https://drive.google.com/file/d/1Yn-CTq3S1N3otTkr7LmE8h1Y_AVTRVDq/view?usp=drive_link

Select:
- Linux x64 or
- JAR (for custom Java installation)

## ☕ 2. Install Oracle JDK 21

Oracle JDK 21 Archive:

https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html

Download the Linux x64 `.deb` package.

Install:

```bash
cd ~/Downloads
sudo dpkg -i jdk-21*_linux-x64_bin.deb
```

Verify:

```bash
java -version
javac -version
```

## 📦 3. Extract Burp Suite

For ZIP archives:

```bash
unzip burpsuite_pro_v2025.10.4.zip -d burpsuite
```

## 🚀 4. Run Burp Suite

Run command:

```bash
java -jar BurpLoaderKeygen117.jar
```

## ⚡ 5. Create Terminal Shortcut

Open and add the alias:

```bash
echo "alias burpsuitepro='java -jar ~/Downloads/burpsuite_pro_v2025.10.4/BurpLoaderKeygen117.jar'" >> ~/.zshrc
```

Reload:

```bash
source ~/.zshrc
```

Launch:

```bash
burpsuitepro
```

## 🛠️ Requirements

- Kali Linux
- 64-bit architecture
- Java 21 or later for standalone JAR
- 4 GB RAM minimum recommended for basic usage
- Valid Burp Suite license

## 👨‍💻 Author

**Neeraj Rajeev**

Cybersecurity Researcher | VAPT | Web Application Security

GitHub: https://github.com/heyneeraj

## ⚠️ Disclaimer

This repository is intended for educational purposes and authorized security testing.

Burp Suite is proprietary software owned by PortSwigger. Use official downloads and valid licensing.

---

**Repository:** burp-suite-kali-linux  
**Category:** Web Application Security | VAPT | Kali Linux
