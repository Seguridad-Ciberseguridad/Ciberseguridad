# Mes 2 — Calendario diario, fuentes y prácticas

> Complemento operativo de [Plan-4-Meses-Ciberseguridad.md](../Plan-4-Meses-Ciberseguridad.md), mismo formato que [Unidad-1a-Fundamentos-e-ISO.md](Unidad-1a-Fundamentos-e-ISO.md).
> El plan dice *qué* hay que saber. Este documento dice *qué toca hoy, de dónde sacarlo y qué código escribir*.
> **Unidad 2** de la pista de teoría — índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Replanteado el 2026-08-25:**
> - **Ritmo: 1 h/día · lunes a sábado · domingo descanso fijo.** Fechas verificadas contra el calendario real.
> - **Retirada la extensión de Cloud Security defensivo**: ahora la cubre el HTB-Plan (Fases 3 y 4) con laboratorios AWS reales. Esta unidad vuelve a su temario propio: SOC y DFIR.
>
> Corre en paralelo al HTB-Plan: mientras aquí aprendes la **teoría** de SOC/SIEM/EDR/DFIR, ahí estás en la [Fase 2](<../HTB-Plan/Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>) (DevSecOps profundo) — y el bloque de **SOC básico** del HTB (**20–23 oct**, tras el desplazamiento del 2026-08-26) cae al final de esta unidad, así que la práctica refuerza la teoría en tiempo real.
>
> Unidad 2: **29 sep – 22 oct** → la [Unidad 3](Unidad-3-Amenazas-y-Ataques.md) arranca el **23 de octubre**.
>
> Cada día trae un **laboratorio corto** (15–30 min) en la columna 🧪. Leyenda de iconos en [Mes-1, Parte 4](Unidad-1a-Fundamentos-e-ISO.md#cómo-leer-la-columna--laboratorio).

---

## PARTE 1 — Recordatorio: qué pide el Mes 2

### Unidad 2: Roles de la ciberseguridad (Analista SOC, DFIR)

**Teoría — Analista SOC**
- Estructura del SOC: niveles **L1 (triaje) / L2 (investigación) / L3 (hunting/experto)**
- **SIEM**: qué es y cómo correlaciona eventos (Splunk, ELK, Wazuh, Microsoft Sentinel)
- **EDR/XDR**, gestión de alertas, falsos positivos, *tuning* de reglas
- **MITRE ATT&CK** como lenguaje común: táctica → técnica → procedimiento
- Métricas: **MTTD** (tiempo de detección), **MTTR** (tiempo de respuesta)

**Teoría — DFIR (Digital Forensics & Incident Response)**
- Ciclo de respuesta a incidentes **NIST SP 800-61**: Preparación → Detección/Análisis → Contención → Erradicación → Recuperación → Lecciones aprendidas
- Orden de volatilidad (**RFC 3227**), cadena de custodia, adquisición de evidencia
- **IoC vs TTP** y la **pirámide del dolor** (David Bianco)

**Laboratorio (amplía el del Mes 1)**
- Instalar **Sysmon** en la VM Windows (config de SwiftOnSecurity)
- Desplegar **Wazuh** (SIEM/EDR gratuito) o un **ELK** — recibir los logs de la víctima
- Lanzar un ataque simple desde Kali (escaneo, fuerza bruta SSH)
- **Encontrarlo en el SIEM** ← ejercicio central: pensar como analista L1 haciendo triaje

**Caso real:** Target (2013) — el SOC **sí** recibió las alertas y las ignoró. Analizar el fallo humano, no solo el técnico.

**Lectura del mes:** episodio de *Darknet Diaries* sobre respuesta a incidentes/ransomware.

### ENTREGABLE DEL MES

**Informe de respuesta a incidente** (NIST 800-61) sobre el ataque que detectes en tu propio SIEM: timeline, técnicas mapeadas a MITRE ATT&CK, contención y lecciones aprendidas.

### Prácticas del mes (catálogo del plan)

| Práctica | Qué se aprende |
|---|---|
| Instalar Sysmon + SIEM (Wazuh) | Montar el "sistema de vigilancia" |
| Atacar y auto-detectarte | Lanzar escaneo/fuerza bruta desde Kali y **cazarlo en el SIEM** (práctica clave) |
| Triaje de alertas | Distinguir alerta real de falso positivo, como un analista L1 |
| Análisis de logs | Leer Windows Event Logs y hallar el rastro de un login sospechoso |
| Escribir informe de incidente (NIST 800-61) | Timeline, contención, lecciones aprendidas |
| Retos en CyberDefenders / LetsDefend | Casos reales de SOC servidos |

### Retos opcionales del Mes 2 (del plan, solo si sobra tiempo)

- **2.A — Detection engineering:** escribir reglas **Sigma** propias, convertirlas al formato de Wazuh/ELK y validar que saltan atacándote desde Kali.
- **2.B — Forense de memoria:** con **Volatility 3**, analizar un volcado de RAM infectado — proceso oculto, conexión C2, DLL inyectadas.

---

## PARTE 2 — El método (recordatorio)

Mismo método de triangulación del Mes 1 — ver [Unidad-1a-Fundamentos-e-ISO.md](Unidad-1a-Fundamentos-e-ISO.md#parte-2--el-método-triangular-cada-tema-con-tres-fuentes): Nivel 1 (definición, 10 min) → Nivel 2 (fuente autoritativa, 30 min) → Nivel 3 (práctica, 40 min) → Nivel 4 (apuntes sin mirar + examen, 20 min, innegociable).

Para el Mes 2 el Nivel 3 casi siempre es el laboratorio (Kali + Windows + Wazuh), no un glosario — la disciplina de SOC se aprende mirando alertas reales, no leyendo sobre ellas.

---

## PARTE 3 — Catálogo de fuentes del Mes 2

### A. Normas y marcos (Nivel 2 — autoridad)

| Fuente | Qué te da | Coste |
|---|---|---|
| **NIST SP 800-61 Rev. 2** — *Computer Security Incident Handling Guide* | El ciclo completo de respuesta a incidentes, con ejemplos | **Gratis** (csrc.nist.gov) |
| **RFC 3227** — *Guidelines for Evidence Collection and Archiving* | Orden de volatilidad, cadena de custodia | Gratis |
| **MITRE ATT&CK** (attack.mitre.org) | Matriz completa de tácticas y técnicas, con ejemplos reales de grupos APT | Gratis |
| **SANS Incident Handler's Handbook** | Versión resumida y práctica del ciclo NIST 800-61 | Gratis (PDF, SANS Reading Room) |
| **The Pyramid of Pain** (David Bianco, detect-respond.blogspot.com) | IoC vs TTP: por qué unos indicadores duelen más al atacante que otros | Gratis |
| **SANS Reading Room** | Papers técnicos de DFIR y SOC | Gratis con registro |

### B. Herramientas y su documentación oficial

| Fuente | Uso |
|---|---|
| **Wazuh Documentation** (documentation.wazuh.com) | Instalación, agentes, reglas de correlación, dashboards |
| **Sysmon + config de SwiftOnSecurity** (GitHub: SwiftOnSecurity/sysmon-config) | Telemetría de Windows lista para producción, sin partir de cero |
| **Elastic / ELK docs** (elastic.co/guide) | Alternativa a Wazuh si se prefiere ELK puro |
| **Sigma** (github.com/SigmaHQ/sigma) | Formato de reglas de detección agnóstico de SIEM — para el Reto 2.A |
| **Volatility 3 docs** (volatilityfoundation.org) | Análisis de memoria — para el Reto 2.B |

### C. Plataformas de práctica

| Plataforma | Para qué | Coste |
|---|---|---|
| **TryHackMe** — ruta *SOC Level 1* | Triaje, SIEM, casos guiados de nivel L1 | Free tier amplio |
| **CyberDefenders** | Retos Blue Team con evidencia real (logs, PCAPs, memoria) | Free tier |
| **LetsDefend** | Alertas reales de SOC, simulación de turno de analista | Free tier |

### D. Caso real y divulgación

| Fuente | Qué es |
|---|---|
| **Target (2013)** — cobertura de Krebs on Security | El SOC (FireEye + equipo interno) recibió las alertas y no actuó. El caso de referencia sobre fallo humano en el triaje |
| **Darknet Diaries** | Episodio de respuesta a incidentes/ransomware, con transcripción |

---

## PARTE 4 — Calendario diario (29 de septiembre al 22 de octubre)

> **Formato de cada día:** 1 tema · 1 laboratorio corto · **1 hora**.
> **Lunes a sábado · domingo descanso fijo.**
> Si un día se cae, **no lo recuperes acumulando**: sáltalo y sigue el calendario.

### Bloque A (29 sep – 3 oct) — Rol SOC: estructura, SIEM, EDR

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 31 | **Mar 29 sep** | Qué es un SOC: niveles L1/L2/L3, ciclo de vida de una alerta | 📊 **LAB-30 · Flujo de alerta en Mermaid** — diagrama del recorrido sensor → SIEM → L1 → escalado L2/L3, con los criterios de escalado en cada salto | SANS Incident Handler's Handbook | Entender dónde se toma cada decisión en un SOC real |
| 32 | **Mié 30 sep** | **SIEM**: qué es, cómo correlaciona eventos, comparativa Splunk/ELK/Wazuh/Sentinel | 🐍 **LAB-31 · Motor de correlación mínimo** — script que lee 3 logs distintos y detecta una regla simple (mismo IP + 5 fallos + 1 éxito = alerta) | Wazuh Documentation · Elastic docs | Entender por dentro qué hace un SIEM antes de usar uno |
| 33 | **Jue 1 oct** | **EDR / XDR**: diferencia con antivirus tradicional, telemetría de endpoint | 📊 **LAB-32 · Inventario de telemetría** — tabla de qué eventos genera Sysmon que un antivirus clásico no ve (creación de proceso, conexión de red, carga de DLL) | Wazuh (módulo EDR) · glosario CrowdStrike | Ver por qué el EDR detecta lo que el antivirus no |
| 34 | **Vie 2 oct** | Gestión de alertas: falsos positivos, *tuning* de reglas, fatiga de alertas | 🐍 **LAB-33 · Triaje asistido** — script que puntúa 10 alertas de ejemplo por severidad × confianza y las ordena por prioridad | SANS Reading Room (alert fatigue) | Automatizar la priorización que un L1 hace a mano todo el día |
| 35 | **Sáb 3 oct** | **MITRE ATT&CK**: táctica → técnica → procedimiento | 🐍 **LAB-34 · Consulta a ATT&CK** — script que consulta la API de MITRE y devuelve las técnicas de una táctica dada | attack.mitre.org (matriz Enterprise) | Tener ATT&CK como dato consultable, no como web que se navega |
| — | *Dom 4 oct* | 🛌 Descanso | — | — | — |

### Bloque B (5–10 oct) — Métricas y montaje del laboratorio

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 36 | **Lun 5 oct** | Métricas del SOC: MTTD, MTTR, por qué le importan al negocio | 🐍 **LAB-35 · Calculadora de MTTD/MTTR** — script que lee un CSV de incidentes y calcula ambas métricas con su tendencia | SANS Handbook · informe público de métricas SOC | Traducir seguridad a números que entiende la dirección |
| 37 | **Mar 6 oct** | Telemetría de endpoint en Windows: Sysmon y el Visor de eventos | 🔧🐧 **LAB-36 · Sysmon desplegado** — instala Sysmon con la config de SwiftOnSecurity y verifica los Event ID 1, 3 y 11 | GitHub SwiftOnSecurity/sysmon-config | La fuente de datos de todo lo que viene después |
| 38 | **Mié 7 oct** | Arquitectura de un SIEM: manager, agentes, indexador, dashboard | 🔧 **LAB-37 · Wazuh desplegado (1/2)** — instala el manager y conecta el agente de la VM Windows | Wazuh Documentation (instalación) | *Este laboratorio ocupa 2 días — está previsto* |
| 39 | **Jue 8 oct** | Ingesta y normalización: cómo llega un evento del endpoint al dashboard | 🔧 **LAB-38 · Wazuh desplegado (2/2)** — confirma eventos en vivo y explora un evento crudo vs normalizado | Wazuh Documentation (decoders) | Ver la transformación que hace un SIEM con cada log |
| 40 | **Vie 9 oct** | Detección de reconocimiento: qué deja un escaneo en los logs | 🔧 **LAB-39 · Cazar tu propio nmap** — lanza `nmap -sV` desde Kali y encuentra la alerta en Wazuh; anota qué regla saltó | Wazuh (reglas de detección de escaneo) | Primer ciclo completo ataque → detección |
| 41 | **Sáb 10 oct** | Detección de fuerza bruta: patrones de autenticación fallida | 🔧 **LAB-40 · Cazar fuerza bruta** — fuerza bruta SSH con Hydra desde Kali y triaje de la alerta como analista L1 | — | El incidente que alimentará el entregable del día 49 |
| — | *Dom 11 oct* | 🛌 Descanso | — | — | — |

### Bloque C (12–17 oct) — DFIR: respuesta a incidentes y evidencia

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 42 | **Lun 12 oct** | Ciclo **NIST SP 800-61**: Preparación → Detección → Contención → Erradicación → Recuperación → Lecciones | 📊 **LAB-41 · Ubicar el ataque en el ciclo** — mapea el incidente del sábado a cada fase en una tabla | NIST SP 800-61 Rev. 2 (cap. 3) | El marco que estructura el informe del entregable |
| 43 | **Mar 13 oct** | Orden de volatilidad (**RFC 3227**), cadena de custodia | 🐧 **LAB-42 · Adquisición ordenada** — script bash que recolecta evidencia de un Linux en el orden correcto (RAM → conexiones → disco) | RFC 3227 (texto completo) | Adquirir evidencia sin destruirla — el error nº1 en DFIR |
| 44 | **Mié 14 oct** | **IoC vs TTP** y la pirámide del dolor | 📊 **LAB-43 · Clasificar por la pirámide** — clasifica 6 indicadores (hash, IP, dominio, herramienta, TTP) según cuánto le duelen al atacante | Blog de David Bianco "The Pyramid of Pain" | Entender por qué bloquear un hash es casi inútil y detectar un TTP es oro |
| 45 | **Jue 15 oct** | Análisis de logs: Windows Event Logs y el rastro de un login sospechoso | 🐍 **LAB-44 · `evtx_parser.py`** — parsea el log de seguridad y lista intentos de login fallidos (Event ID 4625) | Documentación de Windows Event IDs | Ver el ataque *dentro* del log crudo, sin depender del SIEM |
| 46 | **Vie 16 oct** | Caso real **Target (2013)**: el SOC recibió las alertas y las ignoró | 📊 **LAB-45 · Post-mortem de Target** — identifica en qué fase NIST falló y qué habría cambiado el resultado | Cobertura de Krebs on Security | La lección de que detectar sin actuar no sirve de nada |
| 47 | **Sáb 17 oct** | Práctica guiada — triaje en un entorno real | 🔧 **LAB-46 · TryHackMe SOC L1** — completa al menos 2 salas de la ruta SOC Level 1 | TryHackMe (free tier) | Triar alertas en un SIEM que no montaste tú |
| — | *Dom 18 oct* | 🛌 Descanso | — | — | — |

### Bloque D (19–22 oct) — Entregable y cierre

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 48 | **Lun 19 oct** | Práctica guiada — reto Blue Team con evidencia real | 🔧 **LAB-47 · CyberDefenders** — resuelve 1 reto completo (logs/PCAP/memoria) | CyberDefenders (free tier) | Investigar un caso real de principio a fin |
| 49 | **Mar 20 oct** | 📦 **Entregable (1/3)** — **timeline** del incidente de tu laboratorio | 🐍 **LAB-48 · `timeline_builder.py`** — junta logs de Wazuh + `evtx_parser.py` en un timeline ordenado | Capturas de Wazuh + LAB-44 | La base de todo informe DFIR es un timeline correcto |
| 50 | **Mié 21 oct** | 📦 **Entregable (2/3)** — mapeo a **MITRE ATT&CK** + fase de contención | 📊 **LAB-49 · Tabla ATT&CK → contención** — cada técnica del incidente con su evidencia y la acción de contención | attack.mitre.org · NIST 800-61 cap. 3 | Conectar detección (ATT&CK) con respuesta (NIST) |
| 51 | **Jue 22 oct** | 📦 **Entregable (3/3)** — erradicación, recuperación, lecciones + 🎯 **Examen de Unidad 2** | 📊 **LAB-50 · Informe DFIR + portfolio** — cierra el informe NIST 800-61 completo y súbelo a GitHub | NIST 800-61 cap. 3 (fases finales) | Segundo entregable formal del plan · **cierre de la Unidad 2** |

---

## PARTE 5 — Ruta de Python del Mes 2

Igual que en el Mes 1, la ventaja competitiva es automatizar lo que otros hacen a mano.

### Los cuatro scripts del mes

| # | Script | Concepto que hace tangible | Librerías |
|---|---|---|---|
| 1 | **`evtx_parser.py`** — parsear Windows Event Logs y filtrar Event ID 4624/4625 | Cómo se ve un ataque de fuerza bruta *dentro* del propio log, sin depender del SIEM | `python-evtx`, `xml.etree` |
| 2 | **`timeline_builder.py`** — juntar logs de Wazuh + Sysmon en una línea de tiempo ordenada | Automatiza el Entregable 1/3 — la base de todo informe DFIR es un timeline correcto | `pandas`, API REST de Wazuh |
| 3 | **`sigma_tester.py`** — cargar una regla Sigma simple y probarla contra un log de muestra | Pasar de "leo alertas" a "escribo detecciones" — base del Reto 2.A opcional | `pysigma` |
| 4 | **`ioc_check.py`** — consultar el hash de un archivo sospechoso contra la API de VirusTotal | Triaje rápido de IoC, tal como lo haría un analista L1 real | `requests`, API de VirusTotal (free tier) |

**Orden sugerido:** 1 → 2 → 4 → 3. El parser de logs y el timeline alimentan directo el entregable; el chequeo de IoC es rápido y autocontenido; Sigma va al final porque es la puerta al reto opcional 2.A.

---

## PARTE 6 — Rutina diaria y reglas

Mismo reparto y misma **sesión tipo de 1 hora** que el Mes 1 (ver [Unidad-1a-Fundamentos-e-ISO.md, Parte 6](Unidad-1a-Fundamentos-e-ISO.md#parte-6--rutina-diaria-y-reglas)), con un cambio de énfasis: el laboratorio pesa más porque el Mes 2 se aprende mirando alertas reales, no leyendo sobre ellas.

**Aviso con 1 h/día:** los días de laboratorio (Sysmon el 16 oct, Wazuh el 19 oct) no caben en una hora. Trátalos como los scripts de Python: se arrancan el día marcado y se terminan en la sesión siguiente. Wazuh en particular puede llevar 2–3 sesiones — es normal y está previsto.

### Reglas no negociables (recordatorio)

1. **Los apuntes se escriben sin mirar la fuente.**
2. **El entregable lo redactas tú.** Claude revisa como auditor, no redacta.
3. **Un día perdido no se recupera acumulando.**
4. **Laboratorio siempre en red *Solo anfitrión***, con snapshot limpio antes de cada práctica — especialmente antes de la fuerza bruta SSH y los ataques de la Semana 2.
5. **Todo script acaba en GitHub** con un README que explique el concepto de seguridad que ilustra.

### Registro de progreso

**Bloque A — Rol SOC**
- [ ] Mar 29 sep — SOC: niveles L1/L2/L3 · **LAB-30**
- [ ] Mié 30 sep — SIEM y correlación · **LAB-31**
- [ ] Jue 1 oct — EDR / XDR · **LAB-32**
- [ ] Vie 2 oct — Gestión de alertas · **LAB-33**
- [ ] Sáb 3 oct — MITRE ATT&CK · **LAB-34**

**Bloque B — Métricas y laboratorio SIEM**
- [ ] Lun 5 oct — Métricas MTTD/MTTR · **LAB-35**
- [ ] Mar 6 oct — 🔧 Sysmon desplegado · **LAB-36**
- [ ] Mié 7 oct — 🔧 Wazuh (1/2) · **LAB-37**
- [ ] Jue 8 oct — 🔧 Wazuh (2/2) · **LAB-38**
- [ ] Vie 9 oct — 🔧 Cazar nmap · **LAB-39**
- [ ] Sáb 10 oct — 🔧 Cazar fuerza bruta · **LAB-40**

**Bloque C — DFIR**
- [ ] Lun 12 oct — Ciclo NIST SP 800-61 · **LAB-41**
- [ ] Mar 13 oct — Orden de volatilidad (RFC 3227) · **LAB-42**
- [ ] Mié 14 oct — IoC vs TTP · pirámide del dolor · **LAB-43**
- [ ] Jue 15 oct — Análisis de logs · **LAB-44** `evtx_parser.py`
- [ ] Vie 16 oct — Caso Target (2013) · **LAB-45**
- [ ] Sáb 17 oct — TryHackMe SOC L1 · **LAB-46**

**Bloque D — Entregable y cierre**
- [ ] Lun 19 oct — CyberDefenders · **LAB-47**
- [ ] Mar 20 oct — 📦 Entregable 1/3 · **LAB-48** `timeline_builder.py`
- [ ] Mié 21 oct — 📦 Entregable 2/3 · **LAB-49** tabla ATT&CK→contención
- [ ] Jue 22 oct — 📦 Entregable 3/3 + 🎯 **Examen de Unidad 2** · **LAB-50** → **Unidad 2 completa**

---

*Documento creado el 2026-08-23, replanteado el 2026-08-25 a 1 h/día (lun–sáb) con columna de laboratorio, fechas verificadas contra el calendario real y sin la extensión de Cloud Security (ahora cubierta por el HTB-Plan).*

*Continúa en [Unidad-3-Amenazas-y-Ataques.md](Unidad-3-Amenazas-y-Ataques.md) — malware, phishing e ingeniería social, desde el 23 de octubre.*
