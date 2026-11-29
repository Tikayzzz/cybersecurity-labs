# Hack The Box — Crocodile

## Lab Information

| Field | Details |
|---|---|
| Platform | Hack The Box |
| Target | `10.129.121.69` |
| Service | FTP, HTTP |
| Port | `21/tcp`, `80/tcp` |
| Service versions | `vsftpd 3.0.3`, `Apache httpd 2.4.41` |
| Difficulty | Very Easy |

## Objective

Enumerate the target machine, exploit an anonymous FTP login to retrieve credential lists, brute-force web directories to find a login portal, authenticate, and retrieve the flag from the dashboard.

## Methodology

### 1. Port Scanning and Service Enumeration

Start with an Nmap scan to identify open ports and detect the service versions using default scripts:

```bash
nmap -sC -sV 10.129.121.69
```

**Result:**

- The target host was up.
- TCP port `21` was open, running `vsftpd 3.0.3` and allowing anonymous FTP login.
- TCP port `80` was open, running `Apache httpd 2.4.41`.

![Nmap scan showing FTP and HTTP services](crocodile1.png)

### 2. FTP Enumeration

Connect to the FTP server using the `ftp` command line client. When prompted, use the username `anonymous` and leave the password blank.

```bash
ftp 10.129.121.69
```

List the available files and download them using the `get` command:

```ftp
ftp> ls
ftp> get allowed.userlist
ftp> get allowed.userlist.passwd
ftp> exit
```

![FTP anonymous login and file download](crocodile2.png)

### 3. Web Directory Brute-forcing

Use `gobuster` to enumerate directories on the web server. The `-x` flag is used to specify that we want to look for specific file extensions like `php` and `html`.

```bash
gobuster dir -u http://10.129.121.69/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -x php,html
```

**Result:**

- The scan revealed an interesting file: `login.php`.

![Gobuster directory enumeration](crocodile3.png)

### 4. Web Authentication and Flag Retrieval

Navigate to the login page found in the previous step:

```text
http://10.129.121.69/login.php
```

![Web login page](crocodile4.png)

Inspect the downloaded FTP files to find the credentials. The `allowed.userlist` contains the username `admin`. Use this username and the corresponding password from `allowed.userlist.passwd` to log in.

Upon successful authentication, you are redirected to the dashboard where the flag is displayed.

![Dashboard showing the flag](crocodile5.png)

## Task Answers

| Task | Question | Answer |
|---:|---|---|
| 1 | What Nmap scanning switch employs the use of default scripts during a scan? | `-sC` |
| 2 | What service version is found to be running on port 21? | `vsftpd 3.0.3` |
| 3 | What FTP code is returned to us for the "Anonymous FTP login allowed" message? | `230` |
| 4 | After connecting to the FTP server using the ftp client, what username do we provide when prompted to log in anonymously? | `anonymous` |
| 5 | After connecting to the FTP server anonymously, what command can we use to download the files we find on the FTP server? | `get` |
| 6 | What is one of the higher-privilege sounding usernames in 'allowed.userlist' that we download from the FTP server? | `admin` |
| 7 | What version of Apache HTTP Server is running on the target host? | `Apache httpd 2.4.41` |
| 8 | What switch can we use with Gobuster to specify we are looking for specific filetypes? | `-x` |
| 9 | Which PHP file can we identify with directory brute force that will provide the opportunity to authenticate to the web service? | `login.php` |

**Submit Single Flag:** `c7110277ac44d78b6a9fff2232434d16`

![Tasks submission](crocodile6.png)
![Tasks submission](crocodile7.png)

## Key Findings

- Nmap identified `vsftpd 3.0.3` on port 21 and `Apache httpd 2.4.41` on port 80.
- The FTP server allowed anonymous login, which exposed sensitive credential files (`allowed.userlist` and `allowed.userlist.passwd`).
- Directory brute-forcing with Gobuster revealed a `login.php` page.
- The credentials from the FTP server granted access to the web dashboard and revealed the flag.

## What I Learned

- How to use Nmap default scripts (`-sC`) to enumerate services.
- How to connect to an FTP server anonymously and download files using the `get` command.
- How to use Gobuster to brute-force directories and filter by specific file extensions (`-x`).
- The importance of checking exposed services (like FTP) for sensitive information that can be used to compromise other services (like HTTP).

## Commands Cheat Sheet

```bash
# Scan with default scripts and service detection
nmap -sC -sV 10.129.121.69

# Connect to FTP anonymously
ftp 10.129.121.69

# Brute-force web directories for PHP and HTML files
gobuster dir -u http://10.129.121.69/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -x php,html
```

```ftp
# FTP commands to list and download files
ls
get allowed.userlist
get allowed.userlist.passwd
exit
```