# Unidad 1b — ISO 27005, Criptografía y Auditoría (30 sep – 18 nov 2026)

> Continuación de [Unidad-1a](Unidad-1a-Fundamentos-e-ISO.md). Índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Ritmo: 1 h/día · lunes a viernes · sábado y domingo descanso fijo.**
> `[T]` = día de teoría y apuntes · `[L]` = día de laboratorio, hora completa al artefacto.
>
> Cierre: **mié 18 nov** → Unidad 2 arranca el **jue 19 nov**.

---

## Calendario (30 sep – 18 nov)

### Cierre del Anexo A + ISO 27005/27032 + Criptografía (30 sep – 19 oct)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 13 | **[T]** | **Mié 30 sep** | **Controles tecnológicos (tema 8)** — ~34 controles: gestión de identidades, control de acceso lógico, criptografía, seguridad física de sistemas, gestión de vulnerabilidades técnicas, logging, monitorización. Fuente: ISO27001security.com tema 8 + CIS Controls v8. |
| 14 | **[T]** | **Jue 1 oct** | **ISO 27005 — proceso completo de gestión del riesgo** — Las 8 fases: establecimiento del contexto, identificación, análisis, evaluación, tratamiento, aceptación, comunicación, monitorización. Diferencia entre riesgo residual y riesgo aceptado. Fuente: ISO27001security.com + NIST SP 800-30 §3. |
| 15 | **[L]** | **Vie 2 oct** | **LAB-09 · Flujo n8n — proceso ISO 27005** — Modela las 8 fases del proceso como un workflow ejecutable: cada nodo representa una fase con sus entradas, salidas y criterio de decisión. El nodo de tratamiento bifurca en mitigar/aceptar/transferir/evitar según el nivel de riesgo calculado. Exportar como JSON + README con el mapeo fase→nodo. Concepto: un proceso modelado como flujo es auditable — puedes demostrar que lo seguiste. |
| 16 | **[T]** | **Lun 5 oct** | **ISO 27032 + panorama de marcos** — Qué cubre el 27032 (ciberespacio, partes interesadas, coordinación). Comparativa de marcos: ISO 27001 vs NIST CSF 2.0 vs CIS Controls v8 vs ENS. Cuándo aplicar cada uno. Fuente: ISO.org resumen 27032 + CCN-STIC 800. |
| 17 | **[T]** | **Mar 6 oct** | **Riesgo cuantitativo** — SLE (Single Loss Expectancy), ARO (Annualized Rate of Occurrence), ALE (Annualized Loss Expectancy). Matrices de calor: cómo se construyen y sus limitaciones. Diferencia entre análisis cualitativo y cuantitativo. Fuente: NIST SP 800-30 apéndices + MAGERIT Libro II. |
| 18 | **[L]** | **Mié 7 oct** | **LAB-11 · `risk_matrix.py`** — Lee un CSV de activos con columnas: activo, tipo, probabilidad (1–5), impacto_C, impacto_I, impacto_D. Calcula: riesgo por activo (probabilidad × impacto máximo), nivel de riesgo (crítico/alto/medio/bajo). Genera: heatmap con `matplotlib` (probabilidad vs impacto, coloreado por nivel), tabla ordenada por riesgo descendente, exportación a `risk_report.csv`. Librerías: `pandas`, `matplotlib`. Este script alimenta el entregable de la unidad. |
| 19 | **[T]** | **Jue 8 oct** | **Hashing** — Propiedades de una función hash segura. Efecto avalancha. Colisiones y por qué MD5/SHA-1 están rotos. Salt y su función. Coste computacional: bcrypt vs argon2 vs SHA-256 para contraseñas. Fuente: Anderson cap. 5 + CryptoHack (sección Hashes). |
| 20 | **[L]** | **Vie 9 oct** | **LAB-12 · `hash_lab.py`** — Demuestra con datos medibles: (1) efecto avalancha — cambia 1 bit en la entrada y mide cuántos bits cambian en el hash, (2) velocidad de SHA-256 vs bcrypt vs argon2 para 1000 verificaciones con `timeit`, (3) demostración de por qué un hash sin salt es vulnerable a tablas rainbow — genera 100 hashes de contraseñas comunes y muestra cuántos colisionan. Salida: reporte con métricas numéricas. Librerías: `hashlib`, `bcrypt`, `argon2-cffi`, `timeit`. |
| 21 | **[T]** | **Lun 12 oct** | **Cifrado simétrico y asimétrico** — AES-GCM: por qué GCM sobre CBC. RSA: cómo funciona el par de claves, por qué no se usa para datos grandes. Firma digital: qué garantiza y qué no. TLS: el handshake en 4 pasos. Fuente: Anderson cap. 5 + Cloudflare (TLS/PKI). |
| 22 | **[L]** | **Mar 13 oct** | **LAB-13 · `crypto_lab.py` + GPG** — Parte 1 (Python): implementa César y XOR para mostrar sus debilidades, luego cifra y descifra un mensaje con AES-256-GCM usando `pycryptodome` — el nonce y el tag de autenticación son obligatorios. Parte 2 (Kali): genera un par de claves GPG, cifra un archivo con la clave pública, fírmalo con la privada, verifica la firma. Documenta en README la diferencia entre confidencialidad (AES) e integridad+autenticidad (firma). Librerías: `pycryptodome`. |
| 23 | **[T]** | **Mié 14 oct** | **CVE, CWE, CVSS y NVD** — Qué es un CVE y quién lo asigna. CWE: debilidades vs vulnerabilidades. CVSS 3.1: métricas base (AV, AC, PR, UI, S, C, I, A) y cómo se calcula la puntuación. NVD como fuente de datos. Ciclo de vida de un parche: desde el descubrimiento hasta el cierre. Fuente: nvd.nist.gov + first.org/cvss. |
| 24 | **[L]** | **Jue 15 oct** | **LAB-14 · `cve_watch.py`** — Consulta la API REST de NVD (v2.0) por nombre de producto/versión. Filtra CVEs con CVSS ≥ 7.0. Para cada CVE devuelve: ID, puntuación CVSS, vector, descripción, fecha de publicación, URL de referencia. Guarda los resultados en `cve_report_YYYYMMDD.json`. Acepta lista de productos desde un archivo de configuración YAML. Librerías: `requests`, `pyyaml`. Este script es la base del flujo n8n de vigilancia de la Unidad 4. |
| 25 | **[T]** | **Vie 16 oct** | **Repaso integrador** — Conectar los conceptos: cómo el Anexo A cubre la gestión de vulnerabilidades (control 8.8), cómo el CVSS alimenta el análisis de riesgo del 27005, cómo el hashing y el cifrado implementan controles del tema 8. Fuente: apuntes propios. |
| 26 | **[L]** | **Lun 19 oct** | **LAB-15 · Entorno de laboratorio** — Monta el entorno que usarás en la Unidad 2: (1) Windows 10 (ISO oficial, 90 días) en VirtualBox, red Solo anfitrión, snapshot limpio, (2) desde Kali lanza `nmap -sV -sC <IP_victima>` y documenta cada puerto abierto con su servicio y versión, (3) exporta el resultado con `nmap -oN scan_inicial.txt`. Documenta en README la superficie de ataque identificada. |

### Aplicación práctica de controles (20–21 oct)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 27 | **[T]** | **Mar 20 oct** | **Controles en un caso real** — Toma una empresa ficticia de 20 personas (define sector, activos principales, 3 amenazas relevantes). Identifica qué controles del Anexo A aplican a cada amenaza. Fuente: INCIBE "Políticas de seguridad para la pyme". |
| 28 | **[L]** | **Mié 21 oct** | **LAB-16 · Política de seguridad versionada** — Redacta una política de contraseñas de 1 página siguiendo la estructura de INCIBE: objetivo, alcance, requisitos (longitud, complejidad, caducidad, reutilización), excepciones, sanciones. Versiona el documento en Git con un commit inicial y un segundo commit con una revisión menor. El historial de Git es la evidencia de control de versiones. Concepto: una política sin historial de versiones no es auditable. |
| 29 | **[T]** | **Jue 22 oct** | **Controles preventivos, detectivos y correctivos** — Clasificación de los 93 controles del Anexo A en las 3 categorías. Casos ambiguos (ej: backup — ¿es preventivo o correctivo?). Por qué un SGSI necesita los 3 tipos. Fuente: CIS Controls v8 + apuntes propios. |

### Auditoría y certificación (23 oct – 3 nov)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 30 | **[T]** | **Vie 23 oct** | **Fases de certificación ISO 27001** — Auditoría fase 1 (documental): qué revisa el auditor, qué documentos son obligatorios. Auditoría fase 2 (implementación): cómo se verifica que los controles funcionan. Qué pasa si hay no conformidades en fase 2. Fuente: Advisera (proceso de certificación). |
| 31 | **[L]** | **Lun 26 oct** | **LAB-18 · `audit_checklist.py`** — Extiende el `checklist_generator.py` del LAB-05: añade una columna "evidencia requerida" por control (qué documento o registro demuestra que el control está implementado). Lee las evidencias desde un archivo YAML de configuración. Genera el checklist completo en Markdown listo para una auditoría fase 1. Concepto: saber qué evidencia pedir antes de que te la pidan es la diferencia entre pasar y no pasar una auditoría. |
| 32 | **[T]** | **Mar 27 oct** | **No conformidades** — Diferencia entre no conformidad mayor y menor. Criterios para clasificarlas (sistematicidad, impacto en el SGSI). Proceso de cierre: acción correctiva, causa raíz, verificación de eficacia. Fuente: Advisera + informe de auditoría público. |
| 33 | **[T]** | **Mié 28 oct** | **Ciclo de certificación de 3 años** — Auditoría inicial, auditorías de seguimiento (años 1 y 2), recertificación (año 3). Qué cambia en cada auditoría. Coste real de mantener la certificación. Fuente: Advisera. |
| 34 | **[T]** | **Jue 29 oct** | **Auditoría interna** — Quién la puede hacer (independencia requerida). Frecuencia mínima según el 27001. Diferencia con la auditoría externa. Cómo se documenta el programa de auditoría interna. Fuente: ISO27001security.com cláusula 9.2. |
| 35 | **[L]** | **Vie 30 oct** | **LAB-21 · Flujo n8n — programa de auditoría interna** — Flujo que gestiona el ciclo de auditorías internas: (1) trigger por fecha programada, (2) nodo que selecciona el área a auditar según un plan anual en JSON, (3) nodo que genera el checklist del área (llama al LAB-18), (4) notificación al responsable del área con 2 semanas de antelación, (5) recordatorio 3 días antes. Exportar como JSON + README. Concepto: automatizar el control 9.2 del propio SGSI. |
| 36 | **[T]** | **Lun 2 nov** | **Leer un informe de auditoría real** — Analiza un informe de auditoría ISO 27001 público (hay varios de organismos públicos españoles). Identifica: estructura del informe, cómo se redactan los hallazgos, qué evidencias se citan, cómo se formulan las no conformidades. Fuente: informe público + Advisera. |
| 37 | **[L]** | **Mar 3 nov** | **LAB-22 · `findings_extractor.py`** — Parsea un informe de auditoría en texto plano o PDF (con `pdfplumber`). Extrae los hallazgos usando patrones regex (secciones que contienen "no conformidad", "observación", "hallazgo"). Clasifica cada hallazgo como mayor/menor/observación según palabras clave configurables. Exporta a `findings_structured.csv` con columnas: tipo, descripción, cláusula_afectada, acción_requerida. Librerías: `pdfplumber`, `re`, `pandas`. |

### Documentación del SGSI y entregables (4–13 nov)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 38 | **[T]** | **Mié 4 nov** | **Documentación obligatoria del SGSI** — Qué documentos exige el 27001 (alcance, política, objetivos, inventario de activos, análisis de riesgos, SoA, plan de tratamiento). Qué es la SoA y por qué es el documento más importante de una auditoría. Fuente: ISO27001security.com (plantilla SoA). |
| 39 | **[L]** | **Jue 5 nov** | **LAB-23 · `soa_validator.py`** — Lee una SoA en formato CSV (control, aplicable: sí/no, justificación_exclusión, estado_implementación, evidencia). Valida: (1) todo control excluido tiene justificación escrita no vacía, (2) todo control aplicable tiene estado de implementación definido, (3) todo control implementado tiene evidencia referenciada. Falla con mensaje específico por cada violación. Salida: `soa_validation_report.txt`. Concepto: la exclusión sin justificar es la no conformidad más común en auditoría ISO 27001. |
| 40 | **[T]** | **Vie 6 nov** | **📦 Entregable 1/4 — Inventario de activos** — Construye el CSV de activos de tu empresa ficticia: 10 activos mínimo, con columnas: ID, nombre, tipo (según MAGERIT), propietario, valoración_C (1–5), valoración_I (1–5), valoración_D (1–5). Fuente: MAGERIT Libro II (catálogo de tipos de activo). |
| 41 | **[T]** | **Lun 9 nov** | **📦 Entregable 2/4 — Amenazas y vulnerabilidades** — Para cada activo del inventario: identifica 2–3 amenazas aplicables (usando el catálogo MAGERIT) y 1–2 vulnerabilidades que las hacen posibles. Fuente: MAGERIT Libro II + ENISA Threat Landscape. |
| 42 | **[L]** | **Mar 10 nov** | **LAB-25 · `threat_catalog.py`** — Lee el inventario de activos (CSV del entregable 1/4) y el catálogo de amenazas MAGERIT en JSON. Para cada activo, sugiere automáticamente las amenazas aplicables según el tipo de activo. Genera `threat_mapping.csv` con: activo, amenaza, probabilidad_sugerida, fuente. Librerías: `pandas`, `json`. Concepto: automatizar el paso más tedioso del 27005 — el cruce activo × amenaza. |
| 43 | **[T]** | **Mié 11 nov** | **📦 Entregable 3/4 — Matriz de riesgo** — Usa el `risk_matrix.py` del LAB-11 sobre tu inventario real. Completa las columnas de probabilidad e impacto para cada activo × amenaza. Genera el heatmap del entregable. Documenta las decisiones de tratamiento (mitigar/aceptar/transferir/evitar) para los 5 riesgos más altos. |
| 44 | **[T]** | **Jue 12 nov** | **📦 Entregable 4/4 — mini SoA** — Selecciona 20 controles del Anexo A relevantes para tu empresa ficticia. Para cada uno: aplicable (sí/no), justificación si no aplica, estado de implementación, evidencia. Pasa el CSV por el `soa_validator.py` del LAB-23 hasta que no falle ninguna validación. |
| 45 | **[T]** | **Vie 13 nov** | **Caso Equifax (2017)** — Timeline del incidente: vulnerabilidad en Apache Struts (CVE-2017-5638), 78 días sin parchear, 147M de registros. Qué controles del Anexo A habrían cortado la cadena: 8.8 (gestión de vulnerabilidades técnicas), 8.19 (gestión de parches), 5.24 (planificación de respuesta a incidentes). Fuente: cobertura pública del caso + CISA KEV. |

### Cierre de la Unidad 1 (16–18 nov)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 46 | **[T]** | **Lun 16 nov** | **🎯 Examen de Unidad 1** — Sin apuntes: (1) explica el proceso ISO 27005 de memoria, (2) clasifica 5 controles del Anexo A por tema y tipo, (3) calcula el ALE de un activo dado SLE y ARO, (4) describe qué documentos pediría un auditor en fase 1. |
| 47 | **[L]** | **Mar 17 nov** | **LAB-29 · Portfolio Unidad 1 en GitHub** — Crea el repositorio `sgsi-portfolio` con estructura: `README.md` (descripción del proyecto y conceptos cubiertos), carpeta por lab con su propio `README.md` y `requirements.txt`, el entregable completo (inventario + matriz de riesgo + SoA) en `entregable/`. El README principal debe poder leerse como una demostración de competencia en ISO 27001/27005. |
| 48 | **[T]** | **Mié 18 nov** | **Buffer — repaso libre** — Revisa los apuntes de toda la unidad. Identifica los 3 conceptos que menos claros quedaron y búscalos en la fuente autoritativa. **Cierre de la Unidad 1.** |

---

## Registro de progreso

**Anexo A + ISO 27005/27032 + Criptografía**
- [ ] Mié 30 sep — **[T]** Controles tecnológicos (tema 8)
- [ ] Jue 1 oct — **[T]** ISO 27005 proceso completo
- [ ] Vie 2 oct — **[L]** LAB-09 n8n flujo 27005
- [ ] Lun 5 oct — **[T]** ISO 27032 + panorama de marcos
- [ ] Mar 6 oct — **[T]** Riesgo cuantitativo (SLE/ARO/ALE)
- [ ] Mié 7 oct — **[L]** LAB-11 `risk_matrix.py`
- [ ] Jue 8 oct — **[T]** Hashing
- [ ] Vie 9 oct — **[L]** LAB-12 `hash_lab.py`
- [ ] Lun 12 oct — **[T]** Cifrado simétrico y asimétrico
- [ ] Mar 13 oct — **[L]** LAB-13 `crypto_lab.py` + GPG
- [ ] Mié 14 oct — **[T]** CVE/CWE/CVSS/NVD
- [ ] Jue 15 oct — **[L]** LAB-14 `cve_watch.py`
- [ ] Vie 16 oct — **[T]** Repaso integrador
- [ ] Lun 19 oct — **[L]** LAB-15 Entorno de laboratorio (VM + nmap)

**Aplicación práctica**
- [ ] Mar 20 oct — **[T]** Controles en un caso real
- [ ] Mié 21 oct — **[L]** LAB-16 Política versionada en Git
- [ ] Jue 22 oct — **[T]** Controles preventivos/detectivos/correctivos

**Auditoría y certificación**
- [ ] Vie 23 oct — **[T]** Fases de certificación ISO 27001
- [ ] Lun 26 oct — **[L]** LAB-18 `audit_checklist.py`
- [ ] Mar 27 oct — **[T]** No conformidades
- [ ] Mié 28 oct — **[T]** Ciclo de certificación de 3 años
- [ ] Jue 29 oct — **[T]** Auditoría interna
- [ ] Vie 30 oct — **[L]** LAB-21 n8n programa de auditoría
- [ ] Lun 2 nov — **[T]** Leer un informe de auditoría real
- [ ] Mar 3 nov — **[L]** LAB-22 `findings_extractor.py`

**Documentación y entregables**
- [ ] Mié 4 nov — **[T]** Documentación obligatoria del SGSI + SoA
- [ ] Jue 5 nov — **[L]** LAB-23 `soa_validator.py`
- [ ] Vie 6 nov — **[T]** 📦 Entregable 1/4 inventario de activos
- [ ] Lun 9 nov — **[T]** 📦 Entregable 2/4 amenazas y vulnerabilidades
- [ ] Mar 10 nov — **[L]** LAB-25 `threat_catalog.py`
- [ ] Mié 11 nov — **[T]** 📦 Entregable 3/4 matriz de riesgo
- [ ] Jue 12 nov — **[T]** 📦 Entregable 4/4 mini SoA
- [ ] Vie 13 nov — **[T]** Caso Equifax (2017)

**Cierre**
- [ ] Lun 16 nov — **[T]** 🎯 Examen de Unidad 1
- [ ] Mar 17 nov — **[L]** LAB-29 Portfolio GitHub
- [ ] Mié 18 nov — **[T]** Buffer → **Unidad 1 completa**

---

*Continúa en [Unidad-2-SOC-y-DFIR.md](Unidad-2-SOC-y-DFIR.md) — desde el jueves 19 de noviembre.*
