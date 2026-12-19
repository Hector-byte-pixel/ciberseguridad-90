# Día 1 — Ofensiva

## Alcance (reglas de enfrentamiento)
- **Objetivo:** 10.66.66.116 (Metasploitable 2), únicamente.
- **Red:** `vulnhub` 10.66.66.0/24, aislada, sin salida a Internet.
- **Atacante:** Kali 10.66.66.102.
- **Permitido:** reconocimiento, escaneo, explotación y post-explotación de solo lectura sobre ESA IP.
- **No permitido:** tocar otras máquinas, denegación de servicio, salir de la red del laboratorio.
- **Tipo de prueba:** caja negra (sin información previa; las credenciales por defecto se "descubren", no se asumen).
- **Fin:** demostrada una shell de root y documentado el hallazgo.

## Las 5 fases de un pentest
1. **Reconocimiento** — pasivo (OSINT, DNS, sin tocar) y activo (descubrir hosts y puntos de entrada). Produce: superficie de ataque.
2. **Escaneo y análisis de vulnerabilidades** — puertos, servicios, versiones y fallos probables (escáner + revisión manual). Produce: lista priorizada de candidatos.
3. **Explotación** — aprovechar de forma controlada una vulnerabilidad confirmada para demostrar impacto real. Produce: acceso.
4. **Post-explotación** — hasta dónde llega el acceso: escalada, movimiento lateral, persistencia (en laboratorio). Produce: medida del riesgo real.
5. **Informe** — evidencia, severidad/CVSS, impacto y mitigación. Produce: el entregable que vale la mitad de la nota.

## Reconocimiento
- `nmap -sV 10.66.66.0/24` → hosts arriba: 10.66.66.1 (gateway virtual), 10.66.66.116 (objetivo), 10.66.66.102 (Kali).
- Salida completa del escaneo de versiones en `escaneos/d01-metasploitable2-nmap-sV.txt`.
- Interfaz del lab: eth0; la red 10.66.66.0/24 es aislada y **no tiene gateway** (la ruta `default` sale por eth1 → 192.168.122.1, NAT de libvirt).

## Tabla de servicios y candidatos

| Puerto | Servicio | Versión | Idea de ataque | Débil |
|---|---|---|---|---|
| 21 | ftp | vsftpd 2.3.4 | Backdoor CVE-2011-2523 → shell root | ⭐ |
| 22 | ssh | OpenSSH 4.7p1 | Credenciales débiles (msfadmin:msfadmin) | |
| 23 | telnet | Linux telnetd | Protocolo en claro, captura de credenciales | ⭐ |
| 25 | smtp | Postfix | Enumeración de usuarios (VRFY/EXPN) | |
| 53 | domain | ISC BIND 9.4.2 | Transferencia de zona (AXFR) | |
| 80 | http | Apache 2.2.8 DAV | Enumeración web, apps vulnerables (DVWA/Mutillidae) | |
| 111 | rpcbind | RPC | Pivote a NFS | |
| 139/445 | smb | Samba 3.x | CVE-2007-2447 usermap_script → RCE root | ⭐ |
| 512/513/514 | r-services | rexec/rlogin/rsh | Confianza por .rhosts, sin cifrado | |
| 1099 | java-rmi | GNU Classpath | Carga de clase remota → RCE | |
| 1524 | bindshell | root shell | Puerta trasera abierta: nc al 1524 = root | ⭐ |
| 2049 | nfs | NFS | Exportaciones sin restricción | |
| 2121 | ftp | ProFTPD 1.3.1 | Fallos conocidos de versión | |
| 3306 | mysql | MySQL 5.0.51a | root sin contraseña | |
| 5432 | postgresql | PostgreSQL 8.3 | postgres:postgres, lectura de ficheros | |
| 5900 | vnc | VNC 3.3 | Contraseña débil (password) | |
| 6667 | irc | UnrealIRCd | CVE-2010-2075 backdoor → RCE | ⭐ |
| 8180 | http | Tomcat 1.1 | Manager tomcat:tomcat → desplegar WAR | |

**Tres más débiles** (criterio: impacto alto × esfuerzo bajo × sin autenticación):
1. **vsftpd 2.3.4 (21)** — root sin credenciales. Explotado hoy.
2. **bindshell (1524)** — shell root ya escuchando; solo conectarse.
3. **Samba usermap_script (139/445)** — RCE root sin autenticación (candidato para repetir otro día).

## Explotación — vsftpd 2.3.4 (CVE-2011-2523)
- **Vulnerabilidad:** código fuente troyanizado del servidor; un `USER` acabado en `:)` abre un bind shell de root en el 6200. Es un ataque a la **cadena de suministro**, no un bug de programación.
- **Metasploit:** `use exploit/unix/ftp/vsftpd_234_backdoor` → `set RHOSTS 10.66.66.116` → `run` → `Command shell session opened … :6200`. `id` = `uid=0(root) gid=0(root)`.
- **A mano:** exploit de Python (telnet al 21 enviando el usuario malicioso, luego conexión al 6200). Referencia: exploit-db 49757.
- **Post-explotación (solo lectura):** `cat /etc/passwd` y `/etc/shadow`. Los hashes empiezan por `$1$` = MD5-crypt → candidatos a cracking (enlaza con Semana 5). Volcado guardado en el informe.
