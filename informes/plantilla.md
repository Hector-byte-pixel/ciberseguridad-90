# Informe de pentest — [Nombre de la máquina]

> Plantilla base. Un informe por máquina resuelta. Copiar a `informes/<maquina>.md`.

## 1. Resumen ejecutivo
Dos o tres frases, sin jerga, para quien decide: qué se probó, qué se encontró y cuál es el riesgo de negocio. Incluye el peor hallazgo y su criticidad.

## 2. Alcance
- Objetivo(s): IP / rango / dominio autorizado.
- Red y tipo de prueba (caja negra/gris/blanca).
- Qué estaba permitido y qué no.
- Fechas y ventana.

## 3. Metodología
Fases seguidas (reconocimiento → escaneo → explotación → post-explotación) y herramientas usadas. Suficiente para que otro repita el trabajo.

## 4. Hallazgos
Por cada hallazgo:
- **Título** y **criticidad** (CVSS base + vector).
- **Descripción**: qué es el fallo.
- **Evidencia**: comando y salida resumida / captura.
- **Impacto**: qué consigue un atacante.
- **Reproducción**: pasos numerados.
- **Mitigación**: cómo se corrige.

| # | Hallazgo | CVSS | Criticidad |
|---|---|---|---|
| 1 | | | |

## 5. Pasos para reproducir
Numerados, de principio a fin, para el hallazgo principal.

## 6. Recomendaciones de mitigación
Lista priorizada: primero lo crítico. Preventivo, de detección y correctivo.

## 7. Anexos
Salidas completas (nmap `-oA`, etc.) referenciadas desde `escaneos/` y `capturas/`.
