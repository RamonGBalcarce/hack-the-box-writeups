# Hack The Box — Archetype

## English

### Enumeration
- `nmap -sCV` showed a Windows host with SMB (445), Microsoft SQL Server (1433) and WinRM (5985). Knowing the services first tells us which clients to use.
- `smbclient -L <IP> -N` listed the shares without credentials; a non-administrative share named `backups` was readable. Anonymous SMB enumeration often leaks configuration files.
- Inside `backups` there was `prod.dtsConfig`. Downloading it with `get` and reading it revealed SQL Server credentials in the connection string. Config files in shares are a classic credential leak.

### Exploitation
- Connected to SQL Server with Impacket's `mssqlclient.py` using Windows authentication.
- Enabled command execution with `enable_xp_cmdshell`; `xp_cmdshell` is the extended stored procedure that runs Windows commands from SQL.
- `xp_cmdshell whoami` confirmed execution as the SQL service account, and reading the Desktop file gave the user flag.

### Privilege escalation
- The PowerShell history file `ConsoleHost_history.txt` in the service account's profile contained a command with the administrator password in plain text. History files often store credentials people typed once.
- Logged in as administrator over WinRM with `evil-winrm` and read the root flag from the Administrator Desktop.

### What I learned
- Enumerate every open service: SMB gave the credentials, SQL gave command execution, WinRM gave the admin session.
- Credentials hide in config files and shell history, not only in databases.

---

## Español

### Enumeración
- `nmap -sCV` mostró un Windows con SMB (445), Microsoft SQL Server (1433) y WinRM (5985). Saber los servicios primero dice qué cliente usar para cada uno.
- `smbclient -L <IP> -N` listó las carpetas compartidas sin credenciales; una carpeta no administrativa llamada `backups` se podía leer. La enumeración SMB anónima suele filtrar archivos de configuración.
- Adentro de `backups` estaba `prod.dtsConfig`. Bajarlo con `get` y leerlo reveló credenciales de SQL Server en la cadena de conexión. Los archivos de configuración en carpetas compartidas son una fuga clásica de credenciales.

### Explotación
- Me conecté a SQL Server con `mssqlclient.py` de Impacket usando autenticación de Windows.
- Activé la ejecución de comandos con `enable_xp_cmdshell`; `xp_cmdshell` es el procedimiento almacenado extendido que corre comandos de Windows desde SQL.
- `xp_cmdshell whoami` confirmó ejecución como la cuenta de servicio SQL, y leer el archivo del Escritorio dio la bandera de usuario.

### Escalada de privilegios
- El historial de PowerShell `ConsoleHost_history.txt` en el perfil de la cuenta de servicio contenía un comando con la contraseña del administrador en texto plano. Los historiales guardan credenciales que alguien tipeó una vez.
- Entré como administrador por WinRM con `evil-winrm` y leí la bandera root del Escritorio del Administrador.

### Lo que aprendí
- Enumerar cada servicio abierto: SMB dio las credenciales, SQL dio ejecución de comandos, WinRM dio la sesión admin.
- Las credenciales se esconden en archivos de configuración e historiales, no solo en bases de datos.
