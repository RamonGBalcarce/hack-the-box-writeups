# Hack The Box — Appointment

**Platform:** Hack The Box, Starting Point
**Service:** HTTP, port 80, Apache httpd 2.4.38
**Vulnerability:** SQL Injection, OWASP A03:2021-Injection
**Status:** Completed

## Enumeration

```bash
nmap -sCV -Pn <target-ip> -oN escaneoAppointment.txt
```

One open port: **80/tcp, Apache httpd 2.4.38**, serving a page titled **Login**. One door, so everything goes through the web application.

Opening `http://<target-ip>` shows a login form asking for a username and a password. Behind a login there is a database storing the users.

## First test: common credentials

`admin / admin` did not work. The open door was closed.

## SQL Injection

In the username field:

```text
admin'-- -
```

with any password, logs in as admin and returns the flag.

The application asks the database: *"does user admin exist with this password?"* The single quote `'` cuts the query in the middle, and `--` in SQL means *"ignore the rest, it is a comment"*. The database only hears *"does user admin exist?"*, and since admin exists, it lets you in without checking the password.

In MySQL, `#` also comments out the rest of a line, so `admin'#` works the same way.

## Lessons learned

- Port **80** means a web page. Open it and look at it.
- A **login form** means a database behind it. Test common credentials first, then SQL Injection.
- SQL stands for **Structured Query Language**, the language used to talk to a database.
- **SQL Injection** is one of the most common SQL vulnerabilities, classified **A03:2021-Injection** in the OWASP Top 10.
- HTTPS runs on port **443**, and Not Found errors return HTTP **404**.
- A folder in web terminology is a **directory**, and Gobuster discovers directories with the `dir` mode.
