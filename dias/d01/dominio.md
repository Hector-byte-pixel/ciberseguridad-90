# Día 1 — Prueba de dominio (responder SIN ayuda)

1. ¿Qué diferencia hay entre vulnerabilidad, amenaza y riesgo?

La vulnerabilidad es una debilidad o fallo interno de un sistema (como un software sin actualizar o una contraseña débil), mientras que la amenaza es el agente o evento externo con potencial de explotar esa debilidad para causar daño (como un atacante o un malware); finalmente, el riesgo es la probabilidad e impacto real de que esa amenaza logre aprovechar la vulnerabilidad y comprometa el sistema.

2. ¿Por qué el alcance se firma antes de tocar nada?

Aspecto legal ("problemas legales"): Es el punto más crítico. Sin un documento firmado por alguien con autoridad, cualquier escaneo o prueba de intrusión es indistinguible de un ciberataque real y constituye un delito informático. El alcance actúa como el "permiso legal" (Get Out of Jail Free card).

Aspecto técnico ("evitar posibles daños en los sistemas"): Definir qué IPs, dominios o sistemas están dentro y cuáles están prohibidos (por ejemplo, servidores en producción críticos o sistemas médicos) evita caídas de servicio (DoS accidental) y pérdida de datos.

Aspecto comercial ("poder cotizar según alcance"): El tiempo, los recursos y las herramientas necesarias dependen directamente de la cantidad de activos a evaluar (no cuesta lo mismo auditar 1 aplicación web que 500 servidores).
