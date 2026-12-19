# Repaso espaciado — tarjetas de proceso

## Día 1
- **Veo el puerto 21 abierto con vsftpd 2.3.4:** ¿qué hago? → comprobar versión exacta, buscar CVE-2011-2523, explotar el backdoor (USER acabado en `:)` → bind shell root en 6200).
- **Tengo un hash que empieza por `$1$`:** ¿qué algoritmo es y con qué lo ataco? → MD5-crypt; John/Hashcat con rockyou (Semana 5).
- **Bind shell vs reverse shell:** ¿cuál prefiere un atacante real y por qué? → reverse, porque los firewalls suelen filtrar entrada pero no salida.
