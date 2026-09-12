# Unidad 2 — SOC y DFIR (19 nov – 30 dic 2026)

> Continuación de [Unidad-1b](Unidad-1b-Riesgo-Cripto-Auditoria.md). Índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Ritmo: 1 h/día · lunes a viernes · sábado y domingo descanso fijo.**
> `[T]` = día de teoría y apuntes · `[L]` = día de laboratorio, hora completa al artefacto.
>
> Cierre: **mié 30 dic** → Unidad 3 arranca el **jue 31 dic**.

---

## Temario

**Analista SOC**
- Estructura del SOC: niveles L1 (triaje) / L2 (investigación) / L3 (hunting/experto)
- SIEM: correlación de eventos, Splunk/ELK/Wazuh/Sentinel
- EDR/XDR, gestión de alertas, falsos positivos, tuning de reglas
- MITRE ATT&CK: táctica → técnica → procedimiento
- Métricas: MTTD y MTTR

**DFIR**
- Ciclo NIST SP 800-61: Preparación → Detección → Contención → Erradicación → Recuperación → Lecciones
- Orden de volatilidad (RFC 3227), cadena de custodia
- IoC vs TTP, pirámide del dolor (David Bianco)

**Entregable:** informe de respuesta a incidente NIST 800-61 sobre el ataque que detectes en tu propio SIEM — timeline, técnicas mapeadas a ATT&CK, contención, lecciones aprendidas.

---

## Fuentes

| Fuente | Uso |
|---|---|
| **NIST SP 800-61 Rev. 2** | Ciclo completo de respuesta a incidentes — gratis (csrc.nist.gov) |
| **RFC 3227** | Orden de volatilidad, cadena de custodia — gratis |
| **MITRE ATT&CK** | Matriz de tácticas y técnicas — attack.mitre.org |
| **SANS Incident Handler's Handbook** | Versión práctica del ciclo NIST 800-61 — gratis (PDF) |
| **The Pyramid of Pain** (David Bianco) | IoC vs TTP — detect-respond.blogspot.com |
| **Wazuh Documentation** | Instalación, agentes, reglas, dashboards |
| **SwiftOnSecurity/sysmon-config** | Config de Sysmon lista para producción — GitHub |
| **TryHackMe** ruta SOC Level 1 | Práctica guiada — free tier |
| **CyberDefenders** | Retos Blue Team con evidencia real — free tier |

---

## Calendario (19 nov – 30 dic)

### Bloque A — Rol SOC: estructura, SIEM, EDR (19–27 nov)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 1 | **[T]** | **Jue 19 nov** | **Qué es un SOC** — Niveles L1/L2/L3 y qué hace cada uno. Ciclo de vida de una alerta: sensor → SIEM → triaje L1 → escalado → cierre. Métricas clave: MTTD (tiempo hasta detectar) y MTTR (tiempo hasta resolver). Fuente: SANS Incident Handler's Handbook. |
| 2 | **[T]** | **Vie 20 nov** | **SIEM** — Qué es y cómo correlaciona eventos: ingesta, normalización, reglas de correlación, alertas. Comparativa Splunk/ELK/Wazuh/Microsoft Sentinel: cuándo usar cada uno. Falsos positivos y fatiga de alertas. Fuente: Wazuh Documentation (arquitectura) + Elastic docs. |
| 3 | **[L]** | **Lun 23 nov** | **LAB-31 · `correlation_engine.py`** — Motor de correlación mínimo: lee 3 archivos de log en formato JSON (auth.log, firewall.log, dns.log), aplica una regla configurable (ej: mismo IP con ≥5 fallos de autenticación seguidos de 1 éxito en <60s = alerta de fuerza bruta), genera una alerta estructurada con: timestamp, IP, regla disparada, eventos que la soportan. Librerías: `pandas`, `json`, `datetime`. Concepto: entender por dentro qué hace un SIEM antes de usar uno. |
| 4 | **[T]** | **Mar 24 nov** | **EDR y XDR** — Diferencia con antivirus tradicional: detección por comportamiento vs por firma. Telemetría de endpoint: qué eventos captura un EDR que un antivirus no ve (creación de proceso, conexión de red, carga de DLL, modificación de registro). XDR: correlación entre endpoint, red y cloud. Fuente: Wazuh (módulo EDR) + CrowdStrike glosario. |
| 5 | **[T]** | **Mié 25 nov** | **Gestión de alertas** — Falsos positivos: por qué ocurren y cómo reducirlos (tuning de reglas). Fatiga de alertas: el problema de Target (2013). Priorización: severidad × confianza × contexto. Fuente: SANS Reading Room (alert fatigue). |
| 6 | **[T]** | **Jue 26 nov** | **MITRE ATT&CK** — Estructura de la matriz Enterprise: 14 tácticas, técnicas, sub-técnicas. Cómo leer una técnica: descripción, procedimientos de grupos APT, detecciones, mitigaciones. Diferencia entre táctica (el qué) y técnica (el cómo). Fuente: attack.mitre.org (matriz Enterprise). |
| 7 | **[L]** | **Vie 27 nov** | **LAB-34 · `attck_query.py`** — Consulta la API TAXII de MITRE ATT&CK. Dado el nombre de una táctica (ej: "Lateral Movement"), devuelve todas las técnicas asociadas con: ID, nombre, descripción resumida, plataformas afectadas, grupos APT que la usan. Exporta a `attck_techniques.json` y genera un resumen en Markdown. Librerías: `requests`, `json`. Concepto: tener ATT&CK como dato consultable permite mapear incidentes reales a técnicas en segundos. |

### Bloque B — Montaje del laboratorio SIEM (30 nov – 11 dic)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 8 | **[T]** | **Lun 30 nov** | **Telemetría de endpoint con Sysmon** — Qué es Sysmon y por qué la config de SwiftOnSecurity es el estándar de facto. Event IDs clave: 1 (creación de proceso), 3 (conexión de red), 7 (carga de imagen/DLL), 11 (creación de archivo), 13 (modificación de registro). Fuente: GitHub SwiftOnSecurity/sysmon-config. |
| 9 | **[L]** | **Mar 1 dic** | **LAB-36 · Sysmon desplegado** — En la VM Windows del LAB-15: descarga Sysmon v15+, instala con la config de SwiftOnSecurity (`sysmon64 -accepteula -i sysmonconfig.xml`). Verifica en el Visor de eventos que los Event ID 1, 3 y 11 se generan al abrir un navegador. Documenta en README: qué genera cada Event ID y por qué es relevante para detección. |
| 10 | **[T]** | **Mié 2 dic** | **Arquitectura de Wazuh** — Componentes: manager (indexer + server), agente, dashboard. Flujo de un evento: agente captura → envía al manager → decoder normaliza → regla evalúa → alerta si coincide. Fuente: Wazuh Documentation (arquitectura). |
| 11 | **[L]** | **Jue 3 dic** | **LAB-37 · Wazuh desplegado (1/2)** — Instala Wazuh manager en una VM Linux (Ubuntu 22.04) usando el script oficial de instalación rápida. Verifica que el dashboard es accesible. Instala el agente Wazuh en la VM Windows y regístralo contra el manager. Este lab puede ocupar toda la hora — si no termina, continúa el día siguiente. |
| 12 | **[L]** | **Vie 4 dic** | **LAB-38 · Wazuh desplegado (2/2)** — Confirma que los eventos de Sysmon llegan al dashboard de Wazuh. Abre un evento crudo en el dashboard y compáralo con el evento normalizado (campos extraídos por el decoder). Documenta en README: qué transformación hace Wazuh entre el log crudo y el evento indexado. |
| 13 | **[T]** | **Lun 7 dic** | **Detección de reconocimiento** — Qué deja un escaneo de red en los logs: conexiones TCP SYN sin completar, múltiples puertos desde la misma IP en poco tiempo, respuestas ICMP. Qué reglas de Wazuh detectan esto por defecto. Fuente: Wazuh (reglas de detección de escaneo). |
| 14 | **[L]** | **Mar 8 dic** | **LAB-39 · Cazar tu propio nmap** — Desde Kali lanza `nmap -sV -sC <IP_Windows>` contra la VM víctima. En el dashboard de Wazuh identifica: qué alerta saltó, qué regla la disparó, qué eventos la soportan. Documenta el hallazgo como lo haría un analista L1: timestamp, IP origen, técnica ATT&CK (T1046 Network Service Discovery), severidad, acción recomendada. |
| 15 | **[T]** | **Mié 9 dic** | **Detección de fuerza bruta** — Patrones en los logs: múltiples Event ID 4625 (login fallido) seguidos de un 4624 (login exitoso). Umbral típico para disparar alerta. Diferencia entre fuerza bruta online y offline. Fuente: documentación de Windows Event IDs. |
| 16 | **[L]** | **Jue 10 dic** | **LAB-40 · Cazar fuerza bruta SSH** — Desde Kali lanza `hydra -l administrator -P /usr/share/wordlists/rockyou.txt ssh://<IP_Windows>`. En Wazuh identifica la alerta de fuerza bruta. Documenta el triaje como analista L1: ¿es un verdadero positivo?, ¿qué evidencia lo confirma?, ¿qué acción de contención tomarías? Este incidente alimenta el entregable. |

### Bloque C — DFIR: respuesta a incidentes (11–18 dic)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 17 | **[T]** | **Vie 11 dic** | **Ciclo NIST SP 800-61** — Las 6 fases con detalle: Preparación (qué tener listo antes), Detección y Análisis (cómo confirmar un incidente), Contención (corta el daño sin destruir evidencia), Erradicación (elimina la causa raíz), Recuperación (restaura el servicio), Lecciones aprendidas (qué cambiar). Fuente: NIST SP 800-61 Rev. 2 cap. 3. |
| 18 | **[T]** | **Lun 14 dic** | **Orden de volatilidad y cadena de custodia** — RFC 3227: por qué la RAM se recoge antes que el disco. Cadena de custodia: qué es, por qué importa en un proceso legal, cómo se documenta. Herramientas: `volatility3`, `dd`, `FTK Imager`. Fuente: RFC 3227 (texto completo). |
| 19 | **[T]** | **Mar 15 dic** | **IoC vs TTP y la pirámide del dolor** — Los 6 niveles de la pirámide: hash de archivo (trivial de cambiar) → IP → dominio → artefacto de red → herramienta → TTP (muy difícil de cambiar). Por qué detectar TTPs es el objetivo real de un SOC maduro. Fuente: blog de David Bianco "The Pyramid of Pain". |
| 20 | **[T]** | **Mié 16 dic** | **Análisis de Windows Event Logs** — Event IDs críticos para DFIR: 4624/4625 (login), 4648 (login con credenciales explícitas), 4688 (creación de proceso), 4698 (tarea programada creada), 7045 (servicio instalado). Cómo leer un EVTX sin herramientas gráficas. Fuente: documentación de Windows Event IDs + SANS cheat sheet. |
| 21 | **[L]** | **Jue 17 dic** | **LAB-44 · `evtx_parser.py`** — Parsea un archivo `.evtx` del Security log de la VM Windows. Extrae y filtra: todos los Event ID 4625 (login fallido) con timestamp, usuario, IP origen, método de autenticación. Calcula: intentos por IP, intentos por usuario, ventana temporal del ataque. Exporta a `brute_force_timeline.csv`. Librerías: `python-evtx`, `xml.etree.ElementTree`, `pandas`. |
| 22 | **[T]** | **Vie 18 dic** | **Caso Target (2013)** — El SOC de Target recibió alertas de FireEye y las ignoró. Timeline: acceso inicial por proveedor HVAC → movimiento lateral → exfiltración de 40M de tarjetas. Qué fase NIST falló (Detección y Análisis — las alertas existían pero no se actuó). Lección: detectar sin actuar no sirve de nada. Fuente: cobertura de Krebs on Security. |

### Bloque D — Práctica externa y entregable (21–30 dic)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 23 | **[L]** | **Lun 21 dic** | **LAB-46 · TryHackMe SOC Level 1** — Completa al menos 2 salas de la ruta SOC Level 1 (free tier): "Pyramid Of Pain" y "Cyber Kill Chain" o equivalentes. Documenta en README: qué aprendiste que no estaba en los apuntes teóricos. Concepto: triar alertas en un SIEM que no montaste tú es diferente a hacerlo en el tuyo. |
| 24 | **[L]** | **Mar 22 dic** | **LAB-47 · CyberDefenders — reto Blue Team** — Resuelve 1 reto completo de nivel principiante/intermedio (logs, PCAP o memoria). Documenta el proceso de investigación: hipótesis inicial, evidencias encontradas, conclusión, técnicas ATT&CK identificadas. Concepto: investigar un caso real de principio a fin con evidencia que no generaste tú. |
| 25 | **[T]** | **Mié 23 dic** | **📦 Entregable 1/3 — Timeline del incidente** — Construye el timeline del ataque de fuerza bruta del LAB-40: cada evento con timestamp exacto, fuente del log, descripción de la acción del atacante, fase NIST correspondiente. |
| 26 | **[L]** | **Jue 24 dic** | **LAB-48 · `timeline_builder.py`** — Combina los logs de Wazuh (exportados como JSON) con el CSV del `evtx_parser.py`. Normaliza los timestamps a UTC. Ordena todos los eventos cronológicamente. Genera `incident_timeline.csv` con columnas: timestamp_utc, fuente, evento, ip_origen, usuario, fase_nist, tecnica_attck. Librerías: `pandas`, `datetime`. |
| 27 | **[T]** | **Lun 28 dic** | **📦 Entregable 2/3 + 3/3 — Informe NIST 800-61 completo** — Usando el timeline del entregable 1/3: mapea cada acción del atacante a una técnica ATT&CK, documenta la fase de contención (qué harías para detener el ataque), erradicación (cómo eliminas la causa raíz), recuperación (cómo restauras el servicio), lecciones aprendidas (qué control habría prevenido el ataque). + **🎯 Examen de Unidad 2** — Sin apuntes: explica el ciclo NIST 800-61, la pirámide del dolor y qué es MTTD/MTTR. |
| 28 | **[L]** | **Mar 29 dic** | **LAB-50 · Portfolio Unidad 2 en GitHub** — Crea el repositorio `soc-dfir-portfolio` con: `README.md` (descripción del laboratorio montado y competencias demostradas), carpeta por lab con README y requirements, el informe NIST 800-61 completo en `entregable/incident_report.md`, el timeline en `entregable/incident_timeline.csv`. |
| 29 | **[T]** | **Mié 30 dic** | **Buffer — repaso libre** — Revisa los apuntes de toda la unidad. **Cierre de la Unidad 2.** |

---

## Registro de progreso

**Bloque A — Rol SOC**
- [ ] Jue 19 nov — **[T]** Qué es un SOC
- [ ] Vie 20 nov — **[T]** SIEM
- [ ] Lun 23 nov — **[L]** LAB-31 `correlation_engine.py`
- [ ] Mar 24 nov — **[T]** EDR y XDR
- [ ] Mié 25 nov — **[T]** Gestión de alertas
- [ ] Jue 26 nov — **[T]** MITRE ATT&CK
- [ ] Vie 27 nov — **[L]** LAB-34 `attck_query.py`

**Bloque B — Laboratorio SIEM**
- [ ] Lun 30 nov — **[T]** Telemetría con Sysmon
- [ ] Mar 1 dic — **[L]** LAB-36 Sysmon desplegado
- [ ] Mié 2 dic — **[T]** Arquitectura de Wazuh
- [ ] Jue 3 dic — **[L]** LAB-37 Wazuh 1/2
- [ ] Vie 4 dic — **[L]** LAB-38 Wazuh 2/2
- [ ] Lun 7 dic — **[T]** Detección de reconocimiento
- [ ] Mar 8 dic — **[L]** LAB-39 Cazar nmap
- [ ] Mié 9 dic — **[T]** Detección de fuerza bruta
- [ ] Jue 10 dic — **[L]** LAB-40 Cazar fuerza bruta SSH

**Bloque C — DFIR**
- [ ] Vie 11 dic — **[T]** Ciclo NIST SP 800-61
- [ ] Lun 14 dic — **[T]** Orden de volatilidad + cadena de custodia
- [ ] Mar 15 dic — **[T]** IoC vs TTP + pirámide del dolor
- [ ] Mié 16 dic — **[T]** Windows Event Logs para DFIR
- [ ] Jue 17 dic — **[L]** LAB-44 `evtx_parser.py`
- [ ] Vie 18 dic — **[T]** Caso Target (2013)

**Bloque D — Práctica y entregable**
- [ ] Lun 21 dic — **[L]** LAB-46 TryHackMe SOC L1
- [ ] Mar 22 dic — **[L]** LAB-47 CyberDefenders
- [ ] Mié 23 dic — **[T]** 📦 Entregable 1/3 timeline
- [ ] Jue 24 dic — **[L]** LAB-48 `timeline_builder.py`
- [ ] Lun 28 dic — **[T]** 📦 Entregable 2/3 + 3/3 + 🎯 Examen U2
- [ ] Mar 29 dic — **[L]** LAB-50 Portfolio GitHub
- [ ] Mié 30 dic — **[T]** Buffer → **Unidad 2 completa**

---

*Continúa en [Unidad-3-Amenazas-y-Ataques.md](Unidad-3-Amenazas-y-Ataques.md) — desde el jueves 31 de diciembre.*
