# Hack The Box — Sequel

## Lab Information

| Field | Details |
|---|---|
| Platform | Hack The Box |
| Target | `10.129.121.191` |
| Service | MySQL / MariaDB |
| Port | `3306/tcp` |
| MariaDB version | `10.3.27-MariaDB` |
| Difficulty | Very Easy |

## Objective

Enumerate the target machine, identify the exposed MySQL service, connect to it as the root user without a password, and inspect the available databases to extract the flag.

## Methodology

### 1. Port Scanning and Service Enumeration

Start with an Nmap scan to identify open ports and detect the service version:

```bash
nmap -sC -sV 10.129.121.191
```

**Result:**

- The target host was up.
- TCP port `3306` was open.
- Nmap identified the service as MySQL.
- The detected version was `5.5.5-10.3.27-MariaDB-0+deb10u1`.

![Nmap scan showing MySQL on port 3306](sequel1.png)

### 2. Connect to the MySQL Server

Use the `mysql` command-line client to connect to the target service. We can connect as the `root` user without a password. The `--skip-ssl` flag is used to bypass SSL connection issues.

```bash
mysql -h 10.129.121.191 -u root --skip-ssl
```

The `-u` option specifies the login username.

![MySQL command line client -u flag](sequel2.png)

Once connected, you will see the MariaDB monitor prompt.

![MariaDB connection successful](sequel3.png)

### 3. Enumerate Databases

Once connected, list all available databases:

```sql
SHOW Databases;
```

The server returned the following databases:
- `htb`
- `information_schema`
- `mysql`
- `performance_schema`

![MariaDB database list](sequel4.png)

### 4. Select Database and Retrieve Flag

Select the custom `htb` database and list its tables:

```sql
USE htb;
SHOW tables;
```

The database contains two tables: `config` and `users`. Query the `config` table to view its contents:

```sql
SELECT * FROM config;
```

The output reveals a row where the `name` is `flag` and the `value` contains the root flag.

![MariaDB retrieving the flag](sequel5.png)

## Task Answers

| Task | Question | Answer |
|---:|---|---|
| 1 | During our scan, which port do we find serving MySQL? | `3306` |
| 2 | What community-developed MySQL version is the target running? | `MariaDB` |
| 3 | When using the MySQL command line client, what switch do we need to use in order to specify a login username? | `-u` |
| 4 | Which username allows us to log into this MariaDB instance without providing a password? | `root` |
| 5 | In SQL, what symbol can we use to specify within the query that we want to display everything inside a table? | `*` |
| 6 | In SQL, what symbol do we need to end each query with? | `;` |
| 7 | There are three databases in this MySQL instance that are common across all MySQL instances. What is the name of the fourth that's unique to this host? | `htb` |
| 8 | What is the command in MySQL to select a database to interact with? | `use` |
| 9 | What is the command in MySQL to show the different columns for a given table? | `describe` |
| 10 | Which table has an entry that contains a value called flag in one of it's columns? | `config` |

**Submit Single Flag:** `7b4bec00d1a39e3dd4e021ec3d915da8`


## Key Findings

- Nmap identified MariaDB `10.3.27` exposed on TCP port `3306`.
- The MySQL server allowed a connection as the `root` user without a password.
- The `htb` database contained a `config` table.
- The flag was stored in the `value` column of the `config` table.

## What I Learned

- How to identify a MySQL/MariaDB service and its version with Nmap.
- How to connect to a remote MySQL server using the `mysql` client and specify a username.
- How to bypass SSL requirements using `--skip-ssl`.
- How to enumerate databases with `SHOW Databases;`, select them with `USE`, and list tables with `SHOW tables;`.
- How to query all data from a table using `SELECT * FROM table_name;`.

## Commands Cheat Sheet

```bash
# Scan all TCP ports and detect service versions
nmap -sC -sV 10.129.121.191

# Connect to MySQL as root without a password
mysql -h 10.129.121.191 -u root --skip-ssl
```

```sql
-- Show all databases
SHOW Databases;

-- Select a specific database
USE htb;

-- Show tables in the selected database
SHOW tables;

-- Display all columns and data inside a specific table
SELECT * FROM config;
```
```