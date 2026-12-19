# Informe de pentest — Metasploitable 2 (vsftpd 2.3.4 backdoor)

> Borrador a partir de lo ejecutado el Día 1. Revisa y haz tuyo el razonamiento del CVSS (sección 4): es la habilidad que la ruta mide.

## 1. Resumen ejecutivo
El servidor FTP del objetivo (10.66.66.116) ejecuta vsftpd 2.3.4, una versión cuyo código fue troyanizado en origen. Un atacante sin credenciales obtiene una shell con privilegios de **root** de forma remota. El riesgo es **crítico**: compromiso total de confidencialidad, integridad y disponibilidad del sistema. Mitigación inmediata: retirar esa versión y obtener binarios solo de fuentes firmadas.

## 2. Alcance
- **Objetivo:** 10.66.66.116 (Metasploitable 2), únicamente.
- **Red:** `vulnhub` 10.66.66.0/24, aislada. Atacante: Kali 10.66.66.102.
- **Tipo de prueba:** caja negra.
- **Permitido:** recon, escaneo, explotación y post-explotación de solo lectura sobre esa IP.
- **Fechas:** 2026-12-18 / 19.

## 3. Metodología
1. Reconocimiento con `nmap -sV` sobre el /24 y luego sobre el objetivo (23 servicios abiertos; ver `escaneos/d01-metasploitable2-nmap-sV.txt`).
2. Priorización de servicios por impacto/esfuerzo (ver `dias/d01/ofensiva.md`).
3. Explotación del puerto 21 por dos vías (Metasploit y manual).
4. Post-explotación de solo lectura.

## 4. Hallazgos

| # | Hallazgo | CVSS | Criticidad |
|---|---|---|---|
| 1 | Backdoor en vsftpd 2.3.4 (CVE-2011-2523) | 10.0 (v2) / 9.8 (v3.1) | Crítica |

### H1 — Backdoor de ejecución de comandos en vsftpd 2.3.4
- **CVE:** CVE-2011-2523.
- **Descripción:** la versión 2.3.4 distribuida en 2011 contenía una puerta trasera: un `USER` cuyo nombre termina en `:)` provoca que el servicio abra un bind shell de root en el puerto TCP 6200.
- **Evidencia:** `exploit/unix/ftp/vsftpd_234_backdoor` en Metasploit abrió sesión en `10.66.66.116:6200`; `id` devolvió `uid=0(root) gid=0(root)`. Replicado a mano con el exploit de Python (exploit-db 49757).
- **Impacto:** control total del sistema sin autenticación previa. Lectura de `/etc/shadow` (hashes MD5-crypt), posibilidad de modificar cualquier dato o servicio.
- **Reproducción:** ver sección 5.
- **CVSS — razónalo tú:** vector de **red**, complejidad **baja**, **sin** privilegios ni interacción, impacto **total** en C/I/A. Vector v3.1 sugerido: `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`. Comprueba que coincide con el razonamiento y ajústalo si no.

## 5. Pasos para reproducir
1. Confirmar el servicio: `nmap -sV -p 21 10.66.66.116` → vsftpd 2.3.4.
2. En msfconsole: `use exploit/unix/ftp/vsftpd_234_backdoor`, `set RHOSTS 10.66.66.116`, `run`.
3. Al abrir la sesión, verificar con `id` → root.
4. (Manual) Conectar al 21, enviar un usuario acabado en `:)`, luego conectar al 6200.

## 6. Recomendaciones de mitigación
- **Preventivo:** desinstalar vsftpd 2.3.4; instalar solo paquetes firmados desde repositorios oficiales y verificar checksums/GPG (defensa de cadena de suministro).
- **Detección:** IDS/IPS en el perímetro con firma del backdoor; alertar sobre conexiones al puerto 6200.
- **Correctivo:** si se detecta, aislar el host y reinstalar; rotar todas las credenciales (los hashes quedaron expuestos).
- **Arquitectura:** segmentar el servicio FTP y no exponerlo; la red del laboratorio sin salida ya limita el "llamar a casa".

## 7. Anexos
- `escaneos/d01-metasploitable2-nmap-sV.txt`
- Capturas en Obsidian: explotación (`uid=0`) y volcado de `/etc/passwd`.
