# Bitácora — Ruta Ciberseguridad 90 días

## 2026-12-18 / 19 — Día 1: Metodología, alcance y campo de tiro

**Máquina:** Metasploitable 2 (10.66.66.116) · red aislada `vulnhub` 10.66.66.0/24 · Kali 10.66.66.102
**Tipo de prueba:** caja negra.

### Qué hice
- Reconocimiento de red con nmap (`-sV`) sobre el /24: 3 hosts, identifiqué la Metasploitable2.
- Escaneo de versiones completo del objetivo: 23 servicios abiertos.
- Monté la tabla puerto/servicio/versión/idea de ataque y marqué los 3 más débiles.
- **Explotación del backdoor vsftpd 2.3.4 (CVE-2011-2523)** por dos vías:
  - Metasploit (`exploit/unix/ftp/vsftpd_234_backdoor`) → sesión con `uid=0(root)`.
  - A mano con el exploit de Python/telnet, tras leer el código y entender el mecanismo.
- Post-explotación de solo lectura: volqué `/etc/passwd` y `/etc/shadow`. No modifiqué nada.

### Qué funcionó
- El backdoor abre un bind shell de root en el 6200 sin autenticación: compromiso total con esfuerzo mínimo.

### Qué se rompió / qué aprendí
- Confundí dirección de red (10.66.66.0) con gateway: la red del lab es aislada y no tiene gateway (la salida a Internet va por eth1/NAT).
- Usé el puerto 6000 como listener de netcat; en Metasploitable el 6000 es X11. Para próximos listeners usar 4444/9001.

### Pendiente del día (sin terminar)
- Bloque 3 (defensa/azul): logs de la víctima, Suricata, clasificar 10 controles, 3 mitigaciones.
- Bloque 4: prueba de dominio y commits de cierre.
