# Hack The Box — Vaccine

## English

### Summary
Vaccine is a Starting Point Tier 2 machine. The path goes through an exposed FTP service with a password-protected backup, a cracked MD5 password hash, a SQL injection in the web application, and a PostgreSQL command execution that gives a shell and the user flag.

### Enumeration
- Port scan showed FTP, SSH and HTTP open.
- FTP allowed anonymous login.
- Inside FTP there was a `backup.zip` file, protected with a password.

### Getting credentials
- Downloaded `backup.zip` from FTP.
- Extracted the zip hash with `zip2john` and cracked it with John the Ripper.
- Inside the backup there was an `index.php` file with the database credentials and an MD5 password hash for the admin user.
- Cracked the MD5 hash to recover the admin password.

### Web exploitation
- Logged in to the web application as admin.
- The search parameter was vulnerable to SQL injection.
- Used `sqlmap` to confirm the injection and get an operating system shell with `--os-shell`.
- The shell ran as the `postgres` user.

### User flag
- From the shell, read the user flag in the user's home directory.

### What I learned
- Always check FTP for anonymous access and backup files.
- Backup files often contain credentials and password hashes.
- MD5 hashes crack fast with wordlists.
- SQL injection in PostgreSQL can lead to command execution.

---

## Español

### Resumen
Vaccine es una máquina de Starting Point Tier 2. El camino pasa por un servicio FTP expuesto con un backup protegido con contraseña, un hash MD5 crackeado, una inyección SQL en la aplicación web y una ejecución de comandos en PostgreSQL que da una shell y la bandera de usuario.

### Enumeración
- El escaneo de puertos mostró FTP, SSH y HTTP abiertos.
- FTP permitía entrar como anónimo.
- Adentro de FTP había un archivo `backup.zip`, protegido con contraseña.

### Conseguir credenciales
- Bajé `backup.zip` desde FTP.
- Extraje el hash del zip con `zip2john` y lo crackeé con John the Ripper.
- Adentro del backup había un archivo `index.php` con las credenciales de la base de datos y un hash MD5 de la contraseña del usuario admin.
- Crackeé el hash MD5 para recuperar la contraseña de admin.

### Explotación web
- Entré a la aplicación web como admin.
- El parámetro de búsqueda era vulnerable a inyección SQL.
- Usé `sqlmap` para confirmar la inyección y conseguir una shell del sistema operativo con `--os-shell`.
- La shell corría como el usuario `postgres`.

### Bandera de usuario
- Desde la shell, leí la bandera de usuario en el directorio home del usuario.

### Lo que aprendí
- Siempre revisar FTP por acceso anónimo y archivos de backup.
- Los backups suelen contener credenciales y hashes de contraseñas.
- Los hashes MD5 se crackean rápido con diccionarios.
- Una inyección SQL en PostgreSQL puede llevar a ejecución de comandos.
