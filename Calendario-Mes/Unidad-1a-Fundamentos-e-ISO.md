# Mes 1 — Calendario diario, fuentes y prácticas

> Complemento operativo de [Plan-4-Meses-Ciberseguridad.md](../Plan-4-Meses-Ciberseguridad.md).
> El plan dice *qué* hay que saber. Este documento dice *qué toca hoy, de dónde sacarlo y qué código escribir*.
> **Unidad 1** de la pista de teoría — índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Replanteado el 2026-08-25:**
> - **Ritmo: 1 h/día · lunes a sábado · domingo descanso fijo.** Este documento es la pista de **teoría**; la práctica va en paralelo lun–vie a 2 h/día en [HTB-Plan](../HTB-Plan/HTB-Plan-Overview.md).
> - Todas las fechas verificadas contra el calendario real.
> - **Retirada la extensión de Cloud Security** que este documento tenía: ahora la cubre el HTB-Plan (Fases 3 y 4) con laboratorios reales, y mantenerla aquí duplicaba ~70% del contenido.
>
> ISO 27001, ISO 27002/Anexo A y Auditoría/certificación tienen **5 días cada uno** — son los temas más densos de la unidad.
>
> Este tramo: **25 ago – 1 sep** · Cierre de la Unidad 1: **29 de septiembre** → la [Unidad 2](Unidad-2-SOC-y-DFIR.md) arranca el **30 de septiembre**.

---

## PARTE 1 — Recordatorio: qué pide el Mes 1

### Unidad 1: Fundamentos de Seguridad de Sistemas + ISO/IEC 27001, 27002, 27005 y 27032

**Teoría — fundamentos**
- Tríada **CIA** (confidencialidad, integridad, disponibilidad) + autenticidad, no repudio, trazabilidad
- **AAA**: autenticación, autorización, accounting
- **Riesgo = Amenaza × Vulnerabilidad × Impacto**
- Defensa en profundidad, mínimo privilegio, Zero Trust, superficie de ataque

**Teoría — las cuatro ISO (no confundirlas: cae seguro)**

| Norma | Qué cubre | Frase para recordarla |
|---|---|---|
| **27001** | Requisitos del **SGSI**. Es la **certificable** | "El *qué*: qué exige un SGSI" |
| **27002** | Catálogo de **controles** y guía de implementación | "El *cómo*: cómo aplicar cada control" |
| **27005** | Metodología de **gestión de riesgos** | "El *riesgo*: identificar, analizar, tratar" |
| **27032** | Ciberseguridad en el **ciberespacio** | "El *ciberespacio*: más allá de la organización" |

**También obligatorio**
- Ciclo **PDCA** (Planificar–Hacer–Verificar–Actuar) que estructura el 27001
- Estructura del **Anexo A** (~93 controles en la versión 2022)
- Proceso 27005: activos → amenazas → vulnerabilidades → probabilidad × impacto → tratamiento (mitigar / aceptar / transferir / evitar)
- **SoA** (Declaración de Aplicabilidad)

**Laboratorio (montaje inicial)**
- VirtualBox + Extension Pack · Kali Linux (atacante) · Windows 10 (víctima)
- Red **"Solo anfitrión"** — aislada, nunca en puente
- **Snapshot limpio** de cada VM

**Caso real:** Equifax (2017) — falta de gestión de parches, 147 M de registros. Analizarlo con lente ISO.

**Lectura del mes:** *Security Engineering* (Ross Anderson), capítulos 1–5 — gratis.

### ENTREGABLE DEL MES
**Análisis de riesgos según ISO 27005** de una empresa ficticia pequeña:
tabla de **10 activos** → amenazas → vulnerabilidades → valoración de riesgo → tratamiento
\+ una **mini Declaración de Aplicabilidad**.

### Prácticas del mes (catálogo del plan)

| Práctica | Qué se aprende |
|---|---|
| Escaneo de tu propia máquina (`nmap`) | Qué es la superficie de ataque |
| Escáner de puertos en Python (`socket`) | Cómo funciona por dentro una herramienta de recon |
| Hashing de contraseñas, efecto avalancha | Por qué se guardan hashes, qué es el *salt* |
| Simétrico vs asimétrico (César/XOR, GPG) | Confidencialidad frente a integridad |
| Mini análisis de riesgos 27005 | Traducir activo → amenaza → vulnerabilidad → riesgo |

---

## PARTE 2 — El método: triangular cada tema con tres fuentes

El error de leer solo IBM es que te da **una** capa: la definición. Un tema no está estudiado hasta que lo has visto en tres niveles distintos.

```
   ┌─ NIVEL 1 · DEFINICIÓN ───────────────────────────────┐
   │  Glosario de fabricante (IBM, Cloudflare, Fortinet)  │
   │  10 min · "¿de qué me están hablando?"               │
   └──────────────────────┬───────────────────────────────┘
                          ▼
   ┌─ NIVEL 2 · AUTORIDAD ────────────────────────────────┐
   │  La norma, el NIST, INCIBE, la AEPD, Ross Anderson   │
   │  30 min · "¿qué dice la fuente que manda?"           │
   └──────────────────────┬───────────────────────────────┘
                          ▼
   ┌─ NIVEL 3 · PRÁCTICA ─────────────────────────────────┐
   │  Comando, script en Python, laboratorio, plataforma  │
   │  40 min · "¿lo he tocado con las manos?"             │
   └──────────────────────┬───────────────────────────────┘
                          ▼
   ┌─ NIVEL 4 · SALIDA (innegociable) ────────────────────┐
   │  Tus apuntes SIN mirar la fuente + Claude te examina │
   │  20 min · "¿sé explicarlo?"                          │
   └──────────────────────────────────────────────────────┘
```

**Regla:** si un día solo tienes 1 hora, sacrifica el Nivel 1, nunca el Nivel 4.

**Por qué el Nivel 1 es el prescindible:** los glosarios de fabricante (IBM Think incluido) son contenido de marketing. Correctos pero superficiales, sin citas, sin ejercicios, y sesgados a "esto se resuelve comprando una solución". Además son estadounidenses: te hablan de *PII*, *HIPAA* y *CCPA* cuando tu marco es **dato personal, RGPD, LOPDGDD y ENS**. Sirven para orientarte en 10 minutos, no para estudiar.

---

## PARTE 3 — Catálogo maestro de fuentes

### A. Normas y marcos (Nivel 2 — autoridad)

| Fuente | Qué te da | Coste |
|---|---|---|
| **ISO.org** — páginas de 27001/27002 | Índice oficial y alcance de cada norma | Resumen gratis, texto completo de pago (~120 €) |
| **ISO27001security.com** (ISO27k Toolkit, Gary Hinson) | Plantillas, mapas de controles, explicaciones de cada cláusula | **Gratis** — la mejor fuente libre sobre ISO 27k |
| **Advisera** — recursos gratuitos ISO 27001 | Diagramas, checklists, comparativa 2013 vs 2022 | Gratis con registro |
| **NIST SP 800-30 Rev.1** — *Guide for Conducting Risk Assessments* | Metodología de riesgo, tablas de probabilidad e impacto | **Gratis** (csrc.nist.gov) |
| **NIST CSF 2.0** | Marco de funciones: Govern, Identify, Protect, Detect, Respond, Recover | Gratis |
| **CIS Controls v8** | 18 controles priorizados, muy prácticos | Gratis con registro |
| **MAGERIT v3** (administracionelectronica.gob.es) | Metodología española de análisis de riesgos, con catálogo de activos y amenazas | **Gratis** — úsala para el entregable |
| **CCN-STIC** (ccn-cert.cni.es) | Guías del Centro Criptológico Nacional, ENS | Gratis |
| **INCIBE** (incibe.es) | Guías en español para pymes: gestión de riesgos, políticas de seguridad | **Gratis** — nivel de entrada ideal |
| **AEPD** (aepd.es) | Guías RGPD, herramientas *Facilita* y *Gestiona EIPD* | Gratis |
| **ENISA** (enisa.europa.eu) | Informes de amenazas de la UE, *Threat Landscape* anual | Gratis |

### B. Académico y de referencia

| Fuente | Uso |
|---|---|
| **Ross Anderson — *Security Engineering* 3ª ed.** (cl.cam.ac.uk/~rja14/book.html) | **Gratis en PDF.** El libro de la asignatura. Caps. 1–5 este mes |
| **MITRE ATT&CK** (attack.mitre.org) | Lenguaje común de tácticas y técnicas. Lo usarás a fondo el Mes 2 |
| **NVD / CVE** (nvd.nist.gov) | Base de datos de vulnerabilidades, con API pública |
| **FIRST — calculadora CVSS 3.1/4.0** (first.org/cvss) | Puntuar severidad de una vulnerabilidad |
| **OWASP** (owasp.org) | Top 10, ASVS, Testing Guide. Ya tienes apuntes en `Seguridad_de_Sistemas/herramientas/` |

### C. Glosarios de fabricante (Nivel 1 — usar 10 min y salir)

IBM Think · Cloudflare Learning Center · Fortinet Cyberglossary · CrowdStrike Cybersecurity 101 · Palo Alto Cyberpedia

> **Truco de triangulación:** lee el **mismo** término en IBM y en Cloudflare. Donde ambos coinciden, es consenso del sector. Donde uno insiste y el otro ignora, suele ser posicionamiento de producto.

### D. Fuentes en español (para el marco legal y el día a día)

| Fuente | Qué es |
|---|---|
| **INCIBE — blog y avisos de seguridad** | Alertas y guías, lenguaje llano |
| **Hispasec — "Una al día"** | Boletín diario, lleva desde 1998 |
| **Security Art Work** (S2 Grupo) | Blog técnico español de calidad |
| **Un informático en el lado del mal** (Chema Alonso) | Divulgación y ofensiva |
| **Hack4u / S4vitar** (YouTube) | Pentesting práctico en español |

### E. Plataformas de práctica

| Plataforma | Para qué mes | Coste |
|---|---|---|
| **TryHackMe** — ruta *Pre Security* y *Cyber Security 101* | Mes 1 (fundamentos) | Free tier amplio |
| **CryptoHack** | Reto 1.A (criptografía) | Gratis |
| **PortSwigger Web Security Academy** | Mes 4 | **Gratis, íntegro** |
| **CyberDefenders / LetsDefend** | Mes 2 | Free tier |
| **Nmap Book** (nmap.org/book) | Todo el plan | Gratis |
| **Shodan** | Mes 4 (OSINT) | Cuenta gratuita |

### F. Audio (para el transporte, no cuenta como estudio)

**Darknet Diaries** (en inglés, con transcripciones) · **Tierra de Hackers** (español) · **Securízame** (español)

---

## PARTE 4 — Calendario diario (tramo 25 ago – 1 sep)

> **Formato de cada día:** 1 tema · 1 laboratorio corto · **1 hora**.
> **Lunes a sábado · domingo descanso fijo.**
> Si un día se cae, **no lo recuperes acumulando**: sáltalo y sigue el calendario.
>
> Los días del 20 al 24 de agosto (CIA/AAA, vocabulario del riesgo, principios de diseño + montaje de Kali, y las cláusulas 4–5 de ISO 27001) se dan por cubiertos. Este calendario retoma desde el 25.

### Cómo leer la columna 🧪 Laboratorio

Cada día trae un laboratorio **corto y aplicable** (15–30 min) que hace tangible la teoría del día. Son de nivel medio-profesional, no ejercicios de juguete — pero tampoco son los laboratorios pesados del [HTB-Plan](../HTB-Plan/HTB-Plan-Overview.md), que van aparte a 2 h/día.

| Icono | Tipo |
|---|---|
| 🐍 | Python |
| 🔁 | Automatización con n8n |
| 🐧 | Linux / terminal |
| 📊 | Datos, documento estructurado o diagrama como código |
| 📧 | Envío por Gmail |
| 🔧 | Herramienta / laboratorio con VMs |

### ISO 27001 a fondo — tramo restante (25–27 ago)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 1 | **Mar 25 ago** | Planificación: tratamiento de riesgos y objetivos de seguridad (cláusula 6) | 📊🐍 **LAB-01 · Objetivos SMART validados** — define 3 objetivos en un YAML y escribe un validador que compruebe que cada uno tenga métrica, umbral y plazo | ISO27001security.com · NIST SP 800-30 §1 | Un objetivo sin métrica no es un objetivo — el validador te obliga a verlo |
| 2 | **Mié 26 ago** | Soporte y operación: recursos, competencia, control operacional (cláusulas 7–8) | 📊 **LAB-02 · Matriz de competencias** — CSV de roles × competencias de seguridad requeridas, con nivel exigido por rol | ISO27001security.com | Traducir "competencia" (cláusula 7.2) a algo medible y auditable |
| 3 | **Jue 27 ago** | Evaluación del desempeño y mejora: auditoría interna, revisión por la dirección (cláusulas 9–10) + ciclo PDCA | 📊 **LAB-03 · PDCA como código** — diagrama Mermaid del ciclo con 2 actividades reales por fase, versionado en Git | ISO27001security.com · Advisera | Documentación versionada, no un dibujo suelto — así se gestiona un SGSI real |

### ISO 27002 / Anexo A a fondo (28 ago – 1 sep, 4 días)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 4 | **Vie 28 ago** | Panorama del Anexo A: estructura, 4 temas, 93 controles | 🐍 **LAB-04 · Parser del Anexo A** — carga los 93 controles en un CSV y genera el conteo por tema con `pandas` | ISO27001security.com (mapeo 2013→2022) | Tener el Anexo A como dato consultable, no como PDF — lo usarás toda la unidad |
| 5 | **Sáb 29 ago** | Controles organizativos (tema 5, ~37 controles — los más numerosos) | 🐍 **LAB-05 · Checklist generado** — script que filtra el CSV por tema 5 y genera un checklist Markdown con columna de estado | ISO27001security.com · CIS Controls v8 | Automatizar la generación de checklists — base del SoA del día 23 |
| — | *Dom 30 ago* | 🛌 Descanso | — | — | — |
| 6 | **Lun 31 ago** | Controles de personas (tema 6) | 🔁 **LAB-06 · Onboarding seguro en n8n** — flujo que simula el alta de un empleado: crear cuenta → asignar formación → registrar NDA → notificar | ISO27001security.com | Ver un control de personas como un **proceso automatizable**, no como un párrafo de norma |
| 7 | **Mar 1 sep** | Controles físicos (tema 7) | 🐍 **LAB-07 · Detector de accesos anómalos** — parsea un log de accesos físicos y marca entradas fuera de horario o sin salida registrada | ISO27001security.com | Un control físico también genera logs — y esos logs se analizan igual que los digitales |

---

## PARTE 5 — Ruta de Python y automatización del Mes 1

Tu plan lo señala como **ventaja competitiva**: la mayoría de aspirantes sabe usar herramientas, pocos saben construirlas.

### Los cinco scripts del mes

| # | Script | Concepto que hace tangible | Librerías |
|---|---|---|---|
| 1 | **`scanner.py`** — escáner de puertos TCP | Superficie de ataque; cómo funciona `nmap` por dentro | `socket`, `concurrent.futures` |
| 2 | **`hash_lab.py`** — efecto avalancha, salt, coste de bcrypt | Por qué SHA-256 "a secas" es un error para contraseñas | `hashlib`, `bcrypt`, `argon2-cffi`, `timeit` |
| 3 | **`crypto_lab.py`** — César/XOR → AES-GCM → RSA | Confidencialidad vs integridad vs autenticidad | `pycryptodome` |
| 4 | **`cve_watch.py`** — consulta la API de NVD y filtra por CVSS | Gestión de vulnerabilidades: el fallo de Equifax | `requests`, API de NVD |
| 5 | **`riesgo.py`** — matriz de riesgo desde CSV + heatmap | ISO 27005 aplicado; alimenta el entregable | `pandas`, `matplotlib` |

**Orden sugerido:** 2 → 3 → 1 → 4 → 5. Los de criptografía son los más autocontenidos; `riesgo.py` va al final porque ya sabes qué necesita el entregable.

### Automatización (aprovechando lo que ya tienes)

Tienes apuntes de **n8n**, **GitHub Actions** y **gitleaks** en [Seguridad_de_Sistemas/](../Seguridad_de_Sistemas/). Enlázalos con la Unidad 1:

| Automatización | Qué hace | Por qué cuenta como Unidad 1 |
|---|---|---|
| **Flujo n8n de vigilancia de CVE** | Cron diario → API de NVD → filtra tu stack (Windows, Apache, PostgreSQL) → notificación si CVSS ≥ 7 | Es un **control detectivo** del Anexo A: gestión de vulnerabilidades técnicas. Es literalmente el control que le faltó a Equifax |
| **GitHub Action con gitleaks** | En cada push, busca secretos filtrados en el repo del portfolio | Control de gestión de credenciales; te protege el propio portfolio |
| **Inventario de activos automatizado** | Script que recorre tu red de laboratorio y genera el CSV de activos | Automatiza el paso 1 del análisis de riesgos 27005 |

> El flujo de n8n es el que mejor luce en el portfolio: demuestra que entiendes un control **y** que sabes implementarlo, no solo describirlo.

---

## PARTE 6 — Rutina diaria y reglas

### Reparto del tiempo (replanteado el 2026-08-25)

| Pista | Días | Tiempo/día | Total semanal |
|---|---|---|---|
| **Teoría** (esta pista) | Lun–Sáb | **1 h** | 6 h |
| [HTB-Plan](../HTB-Plan/HTB-Plan-Overview.md) (práctica) | Lun–Vie | 2 h | 10 h |
| **Total** | | **3 h lun–vie · 1 h sáb** | **16 h/semana** |

### Sesión tipo de 1 hora

```
00:00–00:05   Repaso relámpago del tema de ayer, de memoria
00:05–00:30   Nivel 2 — fuente autoritativa (norma / NIST / Anderson)
00:30–00:45   Nivel 3 — práctica corta o ejercicio del día
00:45–00:57   Nivel 4 — apuntes propios SIN mirar nada
00:57–01:00   Nivel 4 — pregunta de control sobre lo escrito
```

**Qué cambió al pasar de 2 h a 1 h:** se elimina el Nivel 1 (glosario de fabricante) — ya estaba marcado como el prescindible en la Parte 2 — y la práctica se acorta, porque el laboratorio pesado ahora vive en el HTB-Plan. El Nivel 4 sigue siendo innegociable.

### Reglas no negociables

1. **Los apuntes se escriben sin mirar la fuente.** Si copias, no estudias: transcribes.
2. **El entregable lo redactas tú.** Claude revisa como auditor, no redacta.
3. **Un día perdido no se recupera acumulando.** Sáltalo y sigue el calendario.
4. **Laboratorio siempre en red *Solo anfitrión*** y con snapshot limpio antes de cada práctica.
5. **Todo script acaba en GitHub** con un README que explique el concepto de seguridad que ilustra.

### Registro de progreso (tramo 25 ago – 1 sep)

- [x] Jue 20 – Lun 24 ago — CIA/AAA, vocabulario del riesgo, principios + Kali, ISO 27001 cláusulas 4–5
- [ ] Mar 25 ago — ISO 27001 cláusula 6 · **LAB-01** Objetivos SMART validados
- [ ] Mié 26 ago — ISO 27001 cláusulas 7–8 · **LAB-02** Matriz de competencias
- [ ] Jue 27 ago — ISO 27001 cláusulas 9–10 + PDCA · **LAB-03** PDCA como código
- [ ] Vie 28 ago — Anexo A: panorama · **LAB-04** Parser del Anexo A
- [ ] Sáb 29 ago — Anexo A: organizativos · **LAB-05** Checklist generado
- [ ] Lun 31 ago — Anexo A: personas · **LAB-06** Onboarding seguro en n8n
- [ ] Mar 1 sep — Anexo A: físicos · **LAB-07** Detector de accesos anómalos → **tramo completo**

---

## Nota sobre los temas ya estudiados

Antes de este calendario cubriste, a partir del glosario de IBM: **huella digital (activa/pasiva)**, **protección vs. seguridad de datos**, **ILM/DLM** y **RGPD**. No están en el temario de la Unidad 1, pero no se pierden:

| Tema | Dónde lo reengancharás |
|---|---|
| Huella digital activa/pasiva | **Mes 4** — reconocimiento pasivo y OSINT |
| Protección vs. seguridad de datos | **Mes 1, Sáb 5** — al valorar activos que contienen datos personales |
| ILM / DLM | **Mes 1, Mié 2** — controles de retención y borrado seguro del Anexo A |
| RGPD | **Mes 1, Vie 4** — el SGSI documenta el cumplimiento legal como requisito de contexto (cláusula 4) |

---

## Progresión de calendario por mes

El día a día completo de la Unidad 1 (fundamentos + ISO + Cloud Security) quedó dividido en un archivo por mes real:

Índice completo de las 4 unidades en [Overview-Teoria.md](Overview-Teoria.md).

| Tramo | Archivo | Contenido |
|---|---|---|
| **25 ago – 1 sep** | Este documento | ISO 27001 (cláusulas 6–10 + PDCA) · Anexo A: panorama, organizativos, personas, físicos |
| **2 – 29 sep** | [Unidad 1, parte 2](Unidad-1b-Riesgo-Cripto-Auditoria.md) | Anexo A (tecnológicos) · ISO 27005/27032 · criptografía · CVE/CVSS · auditoría · los 4 entregables · examen |
| **30 sep – 24 oct** | [Unidad 2](Unidad-2-SOC-y-DFIR.md) | SOC/DFIR — SIEM, EDR, MITRE ATT&CK, NIST 800-61, informe de incidente |
| **26 oct – 24 nov** | [Unidad 3](Unidad-3-Amenazas-y-Ataques.md) | Malware, ransomware, phishing, ingeniería social, BEC, amenazas internas |
| **25 nov – 19 dic** | [Unidad 4](Unidad-4-Proteccion-Datos-y-Endpoints.md) | Protección de datos, DLP, cifrado, endpoints/EDR, identidad, Zero Trust |

---

*Documento creado el 2026-08-20, ampliado el 2026-08-23 con la extensión Cloud Security y los días de repaso/descanso, dividido el 2026-08-24 por mes real, como complemento operativo del plan de 4 meses.*
