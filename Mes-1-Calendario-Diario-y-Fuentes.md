# Mes 1 — Calendario diario, fuentes y prácticas

> Complemento operativo de [Plan-4-Meses-Ciberseguridad.md](Plan-4-Meses-Ciberseguridad.md).
> El plan dice *qué* hay que saber. Este documento dice *qué toca hoy, de dónde sacarlo y qué código escribir*.
>
> Inicio del plan: **2026-08-11 (martes)** · Este documento: **2026-08-20 (jueves)** · Cierre del Mes 1: **2026-09-10**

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

## PARTE 4 — Calendario diario hasta el 10 de septiembre

> **Formato de cada día:** 1 tema · 2–3 fuentes · 1 práctica.
> Si un día se cae, **no lo recuperes acumulando**: sáltalo y sigue el calendario. Perder un tema es mejor que perder el ritmo.

### SEMANA 2 (resto) — Fundamentos y las cuatro ISO

| Día | Tema | Fuentes | Práctica / código |
|---|---|---|---|
| **Jue 20 ago** | Tríada CIA + autenticidad, no repudio, trazabilidad. AAA | Anderson cap. 1 · INCIBE "Glosario de términos" · IBM (10 min) | Para cada propiedad, escribe **un incidente real** que la rompió. Ejemplo: disponibilidad → DDoS a Dyn 2016 |
| **Vie 21 ago** | Vocabulario del riesgo: activo, amenaza, vulnerabilidad, impacto, riesgo, riesgo residual, control | NIST SP 800-30 §2 · MAGERIT v3 Libro I, cap. 3 | Clasifica 20 elementos de tu propia casa/PC en las 6 categorías. Es el ejercicio que más se falla |
| **Sáb 22 ago** | Principios: defensa en profundidad, mínimo privilegio, Zero Trust, superficie de ataque | Anderson cap. 1 · NIST CSF 2.0 (visión general) | **Laboratorio:** instalar VirtualBox + Extension Pack, importar **Kali**, red *Solo anfitrión*, **snapshot limpio** |
| **Dom 23 ago** | ISO 27001: qué es un SGSI, estructura de la norma, cláusulas 4–10, ciclo PDCA | ISO27001security.com (sección 27001) · Advisera "ISO 27001 explained" | Dibuja el PDCA con **2 actividades reales por fase**. A mano, sin copiar |
| **Lun 24 ago** | ISO 27002: Anexo A, los 4 temas de controles (organizativos, personas, físicos, tecnológicos), 93 controles | ISO27001security.com (mapeo 2013→2022) · CIS Controls v8 para comparar | Elige **5 controles** del Anexo A y escribe cómo se implementarían en una pyme de 15 personas |

### SEMANA 3 — Riesgo y criptografía

| Día | Tema | Fuentes | Práctica / código |
|---|---|---|---|
| **Mar 25 ago** | ISO 27005: el proceso completo de gestión del riesgo | ISO27001security.com (27005) · NIST SP 800-30 §3 | Dibuja el flujo: contexto → identificación → análisis → evaluación → tratamiento → aceptación → comunicación → seguimiento |
| **Mié 26 ago** | ISO 27032 + panorama de marcos: dónde encaja cada uno (ISO, NIST, CIS, ENS) | ISO.org (resumen 27032) · CCN-STIC 800 (ENS) | Tabla comparativa de 4 marcos: alcance, certificable, obligatorio, país |
| **Jue 27 ago** | Riesgo cualitativo vs cuantitativo. **SLE, ARO, ALE**. Matrices de calor | NIST SP 800-30 apéndices · MAGERIT Libro II (catálogo) | 🐍 **`riesgo.py`** — lee un CSV de activos y calcula el nivel de riesgo; genera un mapa de calor con `pandas` + `matplotlib` |
| **Vie 28 ago** | Hashing: funciones resumen, efecto avalancha, colisiones, **salt**, bcrypt/argon2 | Anderson cap. 5 (Cryptography) · CryptoHack sección *Hashes* | 🐍 **`hash_lab.py`** — `hashlib` para el efecto avalancha; compara tiempo de verificación SHA-256 vs bcrypt vs argon2 |
| **Sáb 29 ago** | Cifrado simétrico vs asimétrico. AES, RSA, intercambio de claves, firma digital | Anderson cap. 5 · Cloudflare Learning Center (TLS/PKI) | 🐍 **`crypto_lab.py`** — César y XOR a mano, luego AES-GCM con `pycryptodome`. Y en Kali: generar par de claves **GPG**, cifrar y firmar un fichero |
| **Dom 30 ago** | Vulnerabilidades: **CVE, CWE, CVSS, NVD**, ciclo de vida de un parche | nvd.nist.gov · first.org/cvss/calculator | 🐍 **`cve_watch.py`** — consulta la **API de NVD** por producto y filtra CVE con CVSS ≥ 7.0 |
| **Lun 31 ago** | **Repaso de la semana** + ampliación de laboratorio | Tus propios apuntes | **Laboratorio:** añadir **Windows 10** víctima (ISO oficial, 90 días), red aislada, snapshot. Ejecutar `nmap -sV` desde Kali contra ella |

### SEMANA 4 — Controles, auditoría y arranque del entregable

| Día | Tema | Fuentes | Práctica / código |
|---|---|---|---|
| **Mar 1 sep** | Controles organizativos y de personas (Anexo A temas 5 y 6) | ISO 27002 vía ISO27001security · INCIBE "Políticas de seguridad para la pyme" | Redacta **una política** real de 1 página (contraseñas o uso aceptable) |
| **Mié 2 sep** | Controles físicos y tecnológicos (temas 7 y 8). Preventivo / detectivo / correctivo | ISO27001security · CIS Controls v8 | Clasifica 15 controles conocidos en las 3 categorías. ¿Un backup es preventivo o correctivo? |
| **Jue 3 sep** | Certificación y auditoría: fases 1 y 2, no conformidades mayores/menores, ciclo de 3 años, auditoría interna | Advisera (proceso de certificación) · un informe de auditoría público | Lee un informe de auditoría real y lista **3 no conformidades** y su causa raíz |
| **Vie 4 sep** | Documentación del SGSI: alcance, política, inventario de activos, **SoA** | ISO27001security (plantilla de SoA) · Advisera | Descarga una plantilla de SoA y **entiende cada columna** antes de rellenar nada |
| **Sáb 5 sep** | 📦 **ENTREGABLE 1/4** — define la empresa ficticia e inventaria **10 activos** con valoración CID | MAGERIT Libro II (tipos de activo) | Tabla: activo · tipo · propietario · valoración C/I/D (1–5) |
| **Dom 6 sep** | 📦 **ENTREGABLE 2/4** — amenazas y vulnerabilidades por activo | MAGERIT Libro II (catálogo de amenazas) · ENISA Threat Landscape | 2–3 amenazas por activo, con la vulnerabilidad que las habilita |
| **Lun 7 sep** | 📦 **ENTREGABLE 3/4** — probabilidad × impacto, matriz de riesgo y tratamiento | NIST SP 800-30 · tu `riesgo.py` del 27 de agosto | Riesgo inherente → tratamiento (mitigar/aceptar/transferir/evitar) → riesgo residual |

### CIERRE — Entregable y evaluación

| Día | Tema | Práctica |
|---|---|---|
| **Mar 8 sep** | 📦 **ENTREGABLE 4/4** — mini **Declaración de Aplicabilidad** | 15–20 controles del Anexo A: aplicable sí/no, **justificación de las exclusiones**, estado |
| **Mié 9 sep** | **Caso Equifax (2017)** con lente ISO | Descompón activo/amenaza/vulnerabilidad/impacto · identifica el control del Anexo A que falló · ¿habría bastado un SGSI certificado? |
| **Jue 10 sep** | **Examen final de Unidad 1** + portfolio | Claude te examina sin apuntes · subir a GitHub el entregable y los 4 scripts con su README |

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

### Reparto de las 12–15 h semanales (del plan)

| Bloque | Horas/semana |
|---|---|
| Teoría + apuntes propios | 4 h |
| Práctica en plataformas | 5 h |
| Laboratorio propio con VMs | 4 h |
| Documentación / portfolio | 2 h |

### Sesión tipo de 2 horas

```
00:00–00:10   Repaso relámpago del tema de ayer, de memoria
00:10–00:20   Nivel 1 — definición rápida (glosario)
00:20–00:50   Nivel 2 — fuente autoritativa (norma / NIST / Anderson)
00:50–01:30   Nivel 3 — práctica: script, comando o laboratorio
01:30–01:50   Nivel 4 — apuntes propios SIN mirar nada
01:50–02:00   Nivel 4 — Claude te examina sobre lo escrito
```

### Reglas no negociables

1. **Los apuntes se escriben sin mirar la fuente.** Si copias, no estudias: transcribes.
2. **El entregable lo redactas tú.** Claude revisa como auditor, no redacta.
3. **Un día perdido no se recupera acumulando.** Sáltalo y sigue el calendario.
4. **Laboratorio siempre en red *Solo anfitrión*** y con snapshot limpio antes de cada práctica.
5. **Todo script acaba en GitHub** con un README que explique el concepto de seguridad que ilustra.

### Registro de progreso

- [ ] Jue 20 — CIA + AAA
- [ ] Vie 21 — Vocabulario del riesgo
- [ ] Sáb 22 — Principios de diseño + **VirtualBox y Kali montados**
- [ ] Dom 23 — ISO 27001 + PDCA
- [ ] Lun 24 — ISO 27002 + Anexo A
- [ ] Mar 25 — ISO 27005
- [ ] Mié 26 — ISO 27032 + panorama de marcos
- [ ] Jue 27 — Riesgo cuantitativo · 🐍 `riesgo.py`
- [ ] Vie 28 — Hashing · 🐍 `hash_lab.py`
- [ ] Sáb 29 — Cifrado · 🐍 `crypto_lab.py` + GPG
- [ ] Dom 30 — CVE/CVSS · 🐍 `cve_watch.py`
- [ ] Lun 31 — Repaso + **Windows 10 víctima montado**
- [ ] Mar 1 — Controles organizativos y de personas
- [ ] Mié 2 — Controles físicos y tecnológicos
- [ ] Jue 3 — Auditoría y certificación
- [ ] Vie 4 — Documentación del SGSI y SoA
- [ ] Sáb 5 — 📦 Entregable: inventario de activos
- [ ] Dom 6 — 📦 Entregable: amenazas y vulnerabilidades
- [ ] Lun 7 — 📦 Entregable: matriz de riesgo y tratamiento
- [ ] Mar 8 — 📦 Entregable: mini SoA
- [ ] Mié 9 — Caso Equifax
- [ ] Jue 10 — **Examen final de Unidad 1** + portfolio en GitHub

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

*Documento creado el 2026-08-20 como complemento operativo del plan de 4 meses.*
