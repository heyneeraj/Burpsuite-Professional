# Burp Suite Professional – Kali Linux

A step-by-step installation and configuration guide for Burp Suite Professional on Kali Linux using Oracle JDK 21.

## Requirements

- Kali Linux
- 64-bit x86_64 architecture
- Internet connection
- Oracle JDK 21
- Burp Suite Professional installer or JAR
- Valid Burp Suite Professional license

## 1. Install Oracle JDK 21

Official Oracle download:

https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html

Download:

`jdk-21.0.12.1_linux-x64_bin.deb`

Install:

```bash
cd ~/Downloads
sudo dpkg -i jdk-21.0.12.1_linux-x64_bin.deb
```

Verify installation:

```bash
java -version
javac -version
```

Expected Java version:

```text
java version "21.0.12.1"
```

## 2. Configure Java 21

Check installed Java versions:

```bash
sudo update-alternatives --config java
```

Select Java 21 if multiple versions are installed.

## 3. Extract Burp Suite Files

Navigate to Downloads:

```bash
cd ~/Downloads
```

List files:

```bash
ls -lah
```

For ZIP archives:

```bash
unzip burpsuite.zip -d burpsuite
```

For TAR archives:

```bash
tar -xvf burpsuite.tar.gz
```

Note: A Burp Suite `.jar` file does not need extraction.

## 4. Launch Burp Suite

Navigate to the directory containing your legitimate Burp JAR:

```bash
cd ~/Downloads
```

Launch:

```bash
java -jar burpsuite_pro.jar
```

Alternatively, allocate 4 GB RAM:

```bash
java -Xmx4g -jar burpsuite_pro.jar
```

Replace the filename with your actual downloaded JAR filename.

## 5. License Activation

1. Launch Burp Suite Professional.
2. Enter your valid license key.
3. Complete online or manual activation.
4. Finish the startup wizard.

Official documentation:

https://portswigger.net/burp/documentation/desktop/getting-started/activating-burp-license

## 6. Troubleshooting

Check Java:

```bash
java -version
```

Check Java location:

```bash
which java
```

Check JAR file:

```bash
file burpsuite_pro.jar
```

Launch with explicit Java 21:

```bash
/usr/lib/jvm/jdk-21-oracle-x64/bin/java -jar burpsuite_pro.jar
```

## Official Resources

- Oracle JDK 21: https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html
- Burp Suite: https://portswigger.net/burp
- Burp Documentation: https://portswigger.net/burp/documentation

---

**Author:** Neeraj Rajeev  
**Platform:** Kali Linux  
**Category:** Web Application Security / VAPT
