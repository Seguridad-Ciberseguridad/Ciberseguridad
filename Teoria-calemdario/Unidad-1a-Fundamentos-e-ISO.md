# Unidad 1a — ISO 27001 y Anexo A (14 sep – 29 sep 2026)

> **Unidad 1** de la pista de teoría — índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Ritmo: 1 h/día · lunes a viernes · sábado y domingo descanso fijo.**
>
> Cada tema de teoría y cada laboratorio ocupan **un día independiente**.
> Los días marcados como `[T]` son de estudio y apuntes. Los días `[L]` son de laboratorio puro — la hora completa va al artefacto.
>
> Este tramo: **14 sep – 29 sep** · Unidad 1b arranca el **30 sep**.

---

## Temario de la Unidad 1

**Fundamentos**
- Tríada **CIA** + autenticidad, no repudio, trazabilidad
- **AAA**: autenticación, autorización, accounting
- **Riesgo = Amenaza × Vulnerabilidad × Impacto**
- Defensa en profundidad, mínimo privilegio, Zero Trust, superficie de ataque

**Las cuatro ISO**

| Norma | Qué cubre | Frase clave |
|---|---|---|
| **27001** | Requisitos del **SGSI** — la certificable | "El *qué*: qué exige un SGSI" |
| **27002** | Catálogo de **controles** y guía de implementación | "El *cómo*: cómo aplicar cada control" |
| **27005** | Metodología de **gestión de riesgos** | "El *riesgo*: identificar, analizar, tratar" |
| **27032** | Ciberseguridad en el **ciberespacio** | "El *ciberespacio*: más allá de la organización" |

**También obligatorio**
- Ciclo **PDCA** que estructura el 27001
- Estructura del **Anexo A** (~93 controles, versión 2022)
- Proceso 27005: activos → amenazas → vulnerabilidades → probabilidad × impacto → tratamiento
- **SoA** (Declaración de Aplicabilidad)

**Entregable de la Unidad 1**
Análisis de riesgos ISO 27005 de una empresa ficticia: 10 activos → amenazas → vulnerabilidades → valoración → tratamiento + mini SoA.

---

## Método de estudio

```
00:00–00:05   Repaso relámpago del tema de ayer, de memoria
00:05–00:35   Fuente autoritativa (norma / NIST / Anderson)
00:35–00:50   Apuntes propios SIN mirar la fuente
00:50–01:00   Pregunta de control sobre lo escrito
```

**Días de laboratorio — hora completa al artefacto:**
```
00:00–00:10   Leer el objetivo y los requisitos del lab
00:10–00:50   Construir el artefacto
00:50–01:00   Documentar qué concepto de seguridad ilustra — esto va al README
```

---

## Fuentes

| Fuente | Uso |
|---|---|
| **ISO27001security.com** | Plantillas, mapas de controles, explicaciones de cada cláusula — gratis |
| **Advisera** | Diagramas, checklists, comparativa 2013 vs 2022 — gratis con registro |
| **NIST SP 800-30 Rev.1** | Metodología de riesgo — gratis (csrc.nist.gov) |
| **CIS Controls v8** | 18 controles priorizados — gratis con registro |
| **MAGERIT v3** | Metodología española de análisis de riesgos — gratis |
| **INCIBE** | Guías en español para pymes — gratis |
| **Ross Anderson — *Security Engineering* 3ª ed.** | Gratis en PDF — caps. 1–5 esta unidad |

---

## Calendario (14 sep – 29 sep)

### ISO 27001 a fondo

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 1 | **[T]** | **Lun 14 sep** | **ISO 27001 cláusula 6** — Planificación: tratamiento de riesgos, objetivos de seguridad, criterios de aceptación del riesgo. Fuente: ISO27001security.com cláusula 6 + NIST SP 800-30 §1. |
| 2 | **[L]** | **Mar 15 sep** | **LAB-01 · `sgsi_objectives.py`** — Lee un archivo YAML con objetivos de seguridad y valida que cada uno tenga: métrica cuantificable, umbral de aceptación, plazo y responsable. Falla con mensaje claro si falta algún campo. Salida: reporte en consola + archivo `validation_report.txt`. Concepto: un objetivo sin métrica no es un objetivo — es una intención. |
| 3 | **[T]** | **Mié 16 sep** | **ISO 27001 cláusulas 7–8** — Soporte: recursos, competencia, concienciación, comunicación, información documentada. Operación: planificación y control operacional. Fuente: ISO27001security.com cláusulas 7–8. |
| 4 | **[T]** | **Jue 17 sep** | **ISO 27001 cláusulas 9–10 + ciclo PDCA** — Evaluación del desempeño: seguimiento, auditoría interna, revisión por la dirección. Mejora: no conformidades, acciones correctivas. Cómo el PDCA estructura todo el SGSI. Fuente: ISO27001security.com cláusulas 9–10 + Advisera (PDCA). |

### ISO 27002 / Anexo A

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 5 | **[T]** | **Vie 18 sep** | **Anexo A — panorama** — Estructura de la versión 2022: 4 temas (organizativos, personas, físicos, tecnológicos), 93 controles. Diferencias clave con la versión 2013. Fuente: ISO27001security.com mapeo 2013→2022. |
| 6 | **[L]** | **Lun 21 sep** | **LAB-04 · `annex_a_parser.py`** — Carga los 93 controles del Anexo A desde un CSV estructurado (ID, tema, nombre, tipo: preventivo/detectivo/correctivo). Genera: conteo por tema, lista filtrable por tipo de control, exportación a Markdown. Librerías: `pandas`, `tabulate`. Concepto: tener el Anexo A como dato consultable es la base para construir el SoA del entregable. |
| 7 | **[T]** | **Mar 22 sep** | **Controles organizativos (tema 5)** — Los ~37 controles más numerosos: políticas, roles, gestión de activos, clasificación, relaciones con proveedores. Fuente: ISO27001security.com tema 5 + CIS Controls v8 (mapeo). |
| 8 | **[L]** | **Mié 23 sep** | **LAB-05 · `checklist_generator.py`** — Filtra el CSV del LAB-04 por tema y genera un checklist Markdown con columnas: control, descripción, estado (implementado/parcial/no aplica), evidencia requerida. Parámetro de entrada: número de tema. Salida: `checklist_tema_5.md`. Concepto: automatizar la generación de checklists es la base del SoA — lo que hoy haces para el tema 5 lo reutilizas para los 4 temas. |
| 9 | **[T]** | **Jue 24 sep** | **Controles de personas (tema 6)** — Selección, términos de empleo, concienciación, formación, proceso disciplinario, cese o cambio de empleo, trabajo remoto. Fuente: ISO27001security.com tema 6. |
| 10 | **[L]** | **Vie 25 sep** | **LAB-06 · Flujo n8n — onboarding seguro** — Flujo que modela el alta de un empleado como proceso de seguridad: (1) trigger manual con datos del empleado, (2) nodo que genera checklist de accesos mínimos según rol, (3) nodo que registra la fecha de firma del NDA, (4) notificación al responsable de seguridad. Exportar el flujo como JSON y documentar en README qué controles del tema 6 implementa. Concepto: un control de personas es un proceso — modelarlo en n8n obliga a definir cada paso y su responsable. |
| 11 | **[T]** | **Lun 28 sep** | **Controles físicos (tema 7)** — Perímetros físicos, controles de entrada, seguridad de oficinas y salas, trabajo en áreas seguras, escritorio y pantalla limpios, equipos desatendidos, política de dispositivos. Fuente: ISO27001security.com tema 7. |
| 12 | **[L]** | **Mar 29 sep** | **LAB-07 · `physical_access_monitor.py`** — Parsea un log CSV de accesos físicos (timestamp, empleado, zona, tipo: entrada/salida). Detecta y reporta: entradas sin salida registrada en el mismo día, accesos fuera del horario laboral definido (configurable), accesos a zonas restringidas por empleados sin autorización. Salida: reporte estructurado en consola + `access_anomalies.csv`. Librerías: `pandas`, `datetime`. Concepto: los controles físicos generan logs — analizarlos es exactamente lo mismo que analizar logs de red. |

---

## Reglas de laboratorio

1. Todo script se ejecuta en un entorno virtual Python (`venv`) — nunca en el sistema base.
2. Cada script tiene su propio directorio con `requirements.txt` y `README.md`.
3. El README explica en 3–5 líneas qué concepto de seguridad ilustra el script y cómo ejecutarlo.
4. Todo va a GitHub al terminar la unidad — el portfolio se construye desde el día 1.
5. Laboratorios con VMs: siempre en red **Solo anfitrión**, snapshot limpio antes de cada sesión.

---

## Registro de progreso

- [ ] Lun 14 sep — **[T]** ISO 27001 cláusula 6
- [ ] Mar 15 sep — **[L]** LAB-01 `sgsi_objectives.py`
- [ ] Mié 16 sep — **[T]** ISO 27001 cláusulas 7–8
- [ ] Jue 17 sep — **[T]** ISO 27001 cláusulas 9–10 + PDCA
- [ ] Vie 18 sep — **[T]** Anexo A panorama
- [ ] Lun 21 sep — **[L]** LAB-04 `annex_a_parser.py`
- [ ] Mar 22 sep — **[T]** Controles organizativos (tema 5)
- [ ] Mié 23 sep — **[L]** LAB-05 `checklist_generator.py`
- [ ] Jue 24 sep — **[T]** Controles de personas (tema 6)
- [ ] Vie 25 sep — **[L]** LAB-06 n8n onboarding seguro
- [ ] Lun 28 sep — **[T]** Controles físicos (tema 7)
- [ ] Mar 29 sep — **[L]** LAB-07 `physical_access_monitor.py` → **continúa en Unidad-1b**

---

*Continúa en [Unidad-1b-Riesgo-Cripto-Auditoria.md](Unidad-1b-Riesgo-Cripto-Auditoria.md) — desde el miércoles 30 de septiembre.*
