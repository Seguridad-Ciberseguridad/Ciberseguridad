# Unidad 3 — Amenazas y ataques (31 dic 2026 – 18 feb 2027)

> Continuación de [Unidad-2](Unidad-2-SOC-y-DFIR.md). Índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Ritmo: 1 h/día · lunes a viernes · sábado y domingo descanso fijo.**
> `[T]` = día de teoría y apuntes · `[L]` = día de laboratorio, hora completa al artefacto.
>
> Cierre: **mié 18 feb** → Unidad 4 arranca el **jue 19 feb**.
>
> ⚠️ Los días 1 ene (Año Nuevo) y 2 ene están marcados en el calendario. Si los observas como festivos, el plan se arrastra sin problema.

---

## Temario

**Malware**
- Taxonomía: virus, gusano, troyano, rootkit, spyware, botnet, cryptominer
- Ransomware: cifrado, doble extorsión, modelo RaaS, prevención 3-2-1
- Análisis estático y dinámico básico, malware fileless y LOLBins

**Ingeniería social y phishing**
- Mecanismos psicológicos, tipos de phishing, SPF/DKIM/DMARC
- BEC, deepfakes, amenazas internas, dominios maliciosos

**Defensa e inteligencia**
- Programas de concientización, GoPhish, flujos de triaje automatizado
- Threat intelligence, KEV de CISA

---

## Fuentes

| Fuente | Uso |
|---|---|
| **MITRE ATT&CK** | Técnicas de malware y LOLBins |
| **CISA Ransomware Guide** | Prevención y respuesta |
| **LOLBAS Project** | Catálogo de LOLBins |
| **ANY.RUN** | Sandbox gratuito para análisis dinámico |
| **VirusTotal API** | Consulta de hashes — free tier |
| **APWG Phishing Activity Trends** | Estadísticas de phishing |
| **RFC 7208 + DMARC.org** | SPF y DMARC |
| **CISA Known Exploited Vulnerabilities** | Catálogo KEV |
| **AlienVault OTX** | Feed de threat intelligence — free |
| **GoPhish** | Simulación de phishing — free |
| **INCIBE** | Guías en español |

---

## Calendario (31 dic – 18 feb)

### Bloque A — Malware (31 dic – 15 ene)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 1 | **[T]** | **Jue 31 dic** | **Kill Chain + taxonomía de malware** — Cyber Kill Chain de Lockheed Martin: 7 fases y cómo cada una es una oportunidad de detección. Taxonomía de malware por comportamiento: virus (necesita huésped), gusano (se propaga solo), troyano (se disfraza), rootkit (oculta su presencia), spyware (exfiltra datos), botnet (mando y control), cryptominer (consume recursos). Fuente: Lockheed Martin Kill Chain + MITRE ATT&CK. |
| 2 | **[T]** | **Vie 1 ene** | **Ransomware** — Cómo funciona: cifrado asimétrico de la clave de sesión, doble extorsión (cifrado + exfiltración), triple extorsión (+ DDoS o contacto a clientes). Modelo RaaS: roles de afiliado, operador y broker de accesos. Prevención: regla 3-2-1 (3 copias, 2 medios, 1 offsite), segmentación de red, backups inmutables. ¿Pagar o no pagar? Fuente: CISA Ransomware Guide + NIST SP 800-61. |
| 3 | **[L]** | **Lun 4 ene** | **LAB-54 · `backup_321.sh`** — Script bash que implementa la regla 3-2-1: (1) crea una copia local comprimida con timestamp (`tar -czf`), (2) copia a un segundo directorio simulando un segundo medio, (3) calcula el hash SHA-256 de cada copia y los compara para verificar integridad, (4) registra el resultado en `backup_log.txt` con timestamp. Falla con código de error si algún hash no coincide. Concepto: un backup sin verificación de integridad no es un backup. |
| 4 | **[T]** | **Mar 5 ene** | **IoC y análisis de hashes** — Qué es un IoC (Indicator of Compromise). Tipos: hash de archivo, IP, dominio, URL, firma de red. Por qué los hashes son el IoC más frágil (pirámide del dolor). VirusTotal: cómo funciona, qué significa el ratio de detecciones, limitaciones del free tier. Fuente: VirusTotal documentation + pirámide del dolor. |
| 5 | **[L]** | **Mié 6 ene** | **LAB-55 · `hash_ioc.py`** — Acepta una lista de hashes (MD5/SHA-1/SHA-256) desde un archivo de texto. Para cada hash consulta la API de VirusTotal (v3): obtiene el ratio de detecciones, nombre del malware si está clasificado, fecha de primera detección, familias identificadas. Clasifica: limpio (<3 detecciones), sospechoso (3–10), malicioso (>10). Exporta `ioc_report.csv`. Maneja rate limiting del free tier (4 req/min). Librerías: `requests`, `time`, `pandas`. |
| 6 | **[T]** | **Jue 7 ene** | **Análisis estático básico** — Qué se puede saber de un binario sin ejecutarlo: strings embebidas (rutas, URLs, claves hardcodeadas), cabeceras PE (secciones, imports, exports), entropía (alta entropía = posible empaquetado o cifrado). Herramientas: `strings`, `pefile`, `die` (Detect It Easy). Fuente: MITRE ATT&CK T1027 (Obfuscated Files). |
| 7 | **[T]** | **Vie 8 ene** | **Análisis dinámico y sandbox** — Qué observar en un sandbox: procesos creados, conexiones de red, claves de registro modificadas, archivos creados/modificados, llamadas a APIs del sistema. Diferencia entre sandbox automatizado (ANY.RUN, Hybrid Analysis) y análisis manual. Limitaciones: malware que detecta sandboxes. Fuente: ANY.RUN documentation. |
| 8 | **[L]** | **Lun 11 ene** | **LAB-57 · Análisis en ANY.RUN** — Sube una muestra inocua (ej: un script PowerShell que hace ping) a ANY.RUN (free tier). Del informe generado extrae y documenta: árbol de procesos, conexiones de red iniciadas, modificaciones de registro, veredicto. Compara el comportamiento observado con lo que predijiste en el análisis estático. Documenta en README cómo leer un informe de sandbox con criterio propio. |
| 9 | **[T]** | **Mar 12 ene** | **Malware fileless y LOLBins** — Malware fileless: vive en memoria, no escribe en disco, evade antivirus basados en firma. LOLBins (Living Off the Land Binaries): binarios legítimos de Windows usados para fines maliciosos. Ejemplos: `certutil` (descarga), `mshta` (ejecución de scripts), `regsvr32` (bypass de AppLocker), `wmic` (ejecución remota). Fuente: LOLBAS Project + MITRE ATT&CK T1218. |
| 10 | **[L]** | **Mié 13 ene** | **LAB-58 · Cazar un LOLBin** — En la VM Windows: ejecuta `certutil -urlcache -split -f http://<IP_Kali>/test.txt test.txt` (descarga un archivo inocuo desde Kali). En Wazuh/Sysmon identifica el Event ID 1 (creación de proceso certutil) y el Event ID 3 (conexión de red). Documenta: qué técnica ATT&CK es (T1105 Ingress Tool Transfer), qué regla de detección escribirías para alertar sobre este comportamiento. |

### Bloque B — Ingeniería social y phishing (14 ene – 29 ene)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 11 | **[T]** | **Jue 14 ene** | **Ingeniería social + tipos de phishing** — Mecanismos psicológicos: urgencia, autoridad, prueba social, reciprocidad, miedo, escasez. Tipos de phishing: masivo (spray and pray), spear phishing (dirigido), whaling (ejecutivos), smishing (SMS), vishing (voz), QR phishing. Qué distingue un ataque dirigido de uno masivo. Fuente: INCIBE + APWG Phishing Activity Trends Report. |
| 12 | **[T]** | **Vie 15 ene** | **SPF, DKIM y DMARC** — SPF: qué servidores pueden enviar en nombre de un dominio (registro TXT en DNS). DKIM: firma criptográfica del cuerpo del correo. DMARC: política de qué hacer si SPF o DKIM fallan (none/quarantine/reject) + reporting. Por qué los 3 juntos son necesarios. Fuente: RFC 7208 (SPF) + DMARC.org. |
| 13 | **[L]** | **Lun 18 ene** | **LAB-62 · `phish_headers.py`** — Parsea las cabeceras crudas de un correo (formato RFC 2822). Extrae y evalúa: resultado SPF (pass/fail/softfail), resultado DKIM (pass/fail), política DMARC, antigüedad del dominio remitente (consulta WHOIS), discrepancia entre From y Reply-To. Calcula una puntuación de riesgo (0–100) con justificación por cada factor. Exporta `header_analysis.json`. Librerías: `email`, `dnspython`, `python-whois`. |
| 14 | **[L]** | **Mar 19 ene** | **LAB-63 · Notificación por Gmail** — Extiende `phish_headers.py` para enviar el reporte por correo cuando la puntuación de riesgo supera un umbral configurable. Usa `smtplib` con `smtp.gmail.com:587` y TLS. La contraseña de aplicación va en `.env` (nunca en el código), cargada con `python-dotenv`. El correo incluye: puntuación, factores de riesgo, cabeceras originales adjuntas. Concepto: la herramienta no solo analiza — notifica. |
| 15 | **[T]** | **Mié 20 ene** | **Pretexting, BEC y deepfakes** — Pretexting: construir una identidad falsa creíble (proveedor, auditor, soporte técnico). BEC (Business Email Compromise): las 5 etapas del fraude del CEO — reconocimiento, compromiso de cuenta o spoofing, establecimiento de confianza, solicitud de transferencia, exfiltración. Deepfakes de voz: cómo se generan y por qué "reconocer la voz del jefe" ya no es un control válido. Fuente: FBI IC3 Internet Crime Report + ENISA. |
| 16 | **[T]** | **Jue 21 ene** | **Amenazas internas** — Tipos: maliciosa (empleado descontento), negligente (error humano), comprometida (credenciales robadas). Indicadores de comportamiento: accesos fuera de horario, descargas masivas, acceso a datos fuera del rol, cambios en permisos propios. Controles: mínimo privilegio, DLP, monitorización de comportamiento (UEBA). Fuente: CISA Insider Threat Mitigation Guide. |
| 17 | **[L]** | **Vie 22 ene** | **LAB-67 · `insider_threat_detector.py`** — Parsea un log CSV de accesos a archivos (timestamp, usuario, archivo, acción, tamaño_bytes). Detecta y reporta: descargas que superan el umbral diario por usuario (configurable), accesos fuera del horario laboral definido, accesos a directorios fuera del rol del usuario (roles definidos en YAML), picos de actividad anómalos (>3σ respecto a la media del usuario). Exporta `insider_alerts.csv`. Librerías: `pandas`, `numpy`, `pyyaml`. |
| 18 | **[T]** | **Lun 25 ene** | **Dominios maliciosos** — Técnicas: typosquatting (goggle.com), homoglyph (goog1e.com con el número 1), dominios recién registrados (<30 días), subdominios de dominios legítimos (paypal.com.attacker.com). Cómo detectarlos: distancia de Levenshtein, WHOIS, reputación. Fuente: `dnspython` documentation + WHOIS. |
| 19 | **[L]** | **Mar 26 ene** | **LAB-68 · `domain_check.py`** — Acepta un dominio sospechoso y una lista de dominios legítimos de referencia. Calcula: distancia de Levenshtein contra cada dominio legítimo (alerta si <3), detección de homoglyphs (normaliza unicode y compara), antigüedad del dominio vía WHOIS (alerta si <30 días), reputación en AbuseIPDB si tiene IP asociada. Genera un veredicto: limpio/sospechoso/malicioso con justificación. Librerías: `python-Levenshtein`, `python-whois`, `dnspython`, `requests`. |

### Bloque C — Defensa, inteligencia y cierre (27 ene – 18 feb)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 20 | **[T]** | **Mié 27 ene** | **Programas de concientización + mapa de amenazas** — Por qué la formación anual obligatoria no reduce el riesgo: frecuencia insuficiente, sin refuerzo, sin medición. Qué sí funciona: simulaciones frecuentes, métricas (tasa de clic, tasa de reporte), feedback inmediato. Mapa de amenazas: para cada activo del entregable de la Unidad 1, qué amenaza de esta unidad aplica y por qué vector. Fuente: SANS Security Awareness + INCIBE. |
| 21 | **[T]** | **Jue 28 ene** | **GoPhish — teoría y preparación** — Qué es GoPhish y cómo funciona: servidor, campañas, plantillas de correo, páginas de captura, grupos de destinatarios, reportes. Consideraciones legales: solo contra tu propio correo o con autorización escrita. Cómo medir el resultado: tasa de apertura, tasa de clic, tasa de envío de credenciales. Fuente: GoPhish documentation. |
| 22 | **[L]** | **Vie 29 ene** | **LAB-70 · Campaña GoPhish** — Instala GoPhish en local. Configura: una plantilla de correo de phishing realista (simula una alerta de seguridad de Google), una página de captura que imita el login de Google, un grupo con solo tu propio correo. Lanza la campaña y documenta el resultado en el dashboard. Exporta el reporte. Documenta en README: qué hizo que el correo fuera creíble y qué señales de alerta tenía. |
| 23 | **[L]** | **Lun 1 feb** | **LAB-71 · Flujo n8n — triaje antiphishing** — Flujo que automatiza el triaje de correos sospechosos: (1) trigger manual con el correo sospechoso como input, (2) nodo que llama a `phish_headers.py` y obtiene la puntuación de riesgo, (3) nodo que llama a `domain_check.py` sobre el dominio del remitente, (4) nodo de decisión: si riesgo >70 → alerta inmediata por Gmail, si 40–70 → añade a cola de revisión, si <40 → descarta. Exportar como JSON + README. |
| 24 | **[T]** | **Mar 2 feb** | **Threat intelligence** — Qué es: información procesada sobre amenazas que permite tomar decisiones. Tipos: estratégica, táctica, operacional, técnica. Fuentes: feeds de IoC (AlienVault OTX, MISP), informes de grupos APT (MITRE ATT&CK, Mandiant), advisories (CISA, ENISA). Fuente: MISP Project documentation + AlienVault OTX. |
| 25 | **[L]** | **Mié 3 feb** | **LAB-72 · Consumir un feed de threat intelligence** — Conecta a la API de AlienVault OTX (free). Busca los IoC de una campaña reciente (elige un pulso activo). Extrae: hashes, IPs, dominios y URLs maliciosas. Cruza los dominios contra tu `domain_check.py`. Exporta `threat_intel_report.json`. Librerías: `OTXv2` (SDK oficial de OTX), `requests`. |
| 26 | **[T]** | **Jue 4 feb** | **Vulnerabilidades explotadas activamente — KEV de CISA** — Qué es el catálogo KEV (Known Exploited Vulnerabilities): solo incluye CVEs con explotación activa confirmada. Por qué priorizar por KEV es más efectivo que priorizar solo por CVSS. Directiva BOD 22-01: agencias federales de EE.UU. deben parchear CVEs del KEV en plazos definidos. Fuente: CISA KEV + NIST SP 800-40. |
| 27 | **[L]** | **Vie 5 feb** | **LAB-73 · `kev_crosscheck.py`** — Descarga el catálogo KEV de CISA (JSON público). Lee el inventario de activos y sus versiones de software (CSV). Cruza: para cada activo, busca CVEs del KEV que afecten al software/versión instalada. Genera `kev_alerts.csv` con: activo, CVE, CVSS, fecha_límite_parche (si aplica), descripción. Librerías: `requests`, `pandas`. |
| 28 | **[T]** | **Lun 8 feb** | **🎯 Examen de Unidad 3** — Sin apuntes: (1) explica la diferencia entre análisis estático y dinámico, (2) describe las 5 etapas de un BEC, (3) qué es un LOLBin y da 2 ejemplos con su técnica ATT&CK, (4) qué diferencia hay entre SPF, DKIM y DMARC, (5) por qué el KEV es mejor criterio de priorización que el CVSS solo. |
| 29 | **[L]** | **Mar 9 feb** | **LAB-75 · Portfolio Unidad 3 en GitHub** — Crea el repositorio `threat-analysis-portfolio` con: `README.md` (descripción de las herramientas construidas y conceptos cubiertos), carpeta por lab con README y requirements, sección de "herramientas de triaje" que muestre cómo `hash_ioc.py` + `phish_headers.py` + `domain_check.py` + el flujo n8n forman un pipeline de análisis. |
| 30 | **[T]** | **Mié 10 feb** | **Buffer — repaso libre** — Revisa los apuntes de toda la unidad. **Cierre de la Unidad 3.** |

---

## Nota legal

GoPhish y los laboratorios de phishing se usan únicamente contra tu propio correo y tus propios dominios. Lanzar una campaña contra terceros sin autorización escrita es un delito. El LAB-58 (LOLBin) se ejecuta solo en la VM de laboratorio en red aislada.

---

## Registro de progreso

**Bloque A — Malware**
- [ ] Jue 31 dic — **[T]** Kill Chain + taxonomía de malware
- [ ] Vie 1 ene — **[T]** Ransomware
- [ ] Lun 4 ene — **[L]** LAB-54 `backup_321.sh`
- [ ] Mar 5 ene — **[T]** IoC y análisis de hashes
- [ ] Mié 6 ene — **[L]** LAB-55 `hash_ioc.py`
- [ ] Jue 7 ene — **[T]** Análisis estático básico
- [ ] Vie 8 ene — **[T]** Análisis dinámico y sandbox
- [ ] Lun 11 ene — **[L]** LAB-57 ANY.RUN
- [ ] Mar 12 ene — **[T]** Malware fileless y LOLBins
- [ ] Mié 13 ene — **[L]** LAB-58 Cazar un LOLBin

**Bloque B — Ingeniería social y phishing**
- [ ] Jue 14 ene — **[T]** Ingeniería social + tipos de phishing
- [ ] Vie 15 ene — **[T]** SPF, DKIM y DMARC
- [ ] Lun 18 ene — **[L]** LAB-62 `phish_headers.py`
- [ ] Mar 19 ene — **[L]** LAB-63 Notificación por Gmail
- [ ] Mié 20 ene — **[T]** Pretexting, BEC y deepfakes
- [ ] Jue 21 ene — **[T]** Amenazas internas
- [ ] Vie 22 ene — **[L]** LAB-67 `insider_threat_detector.py`
- [ ] Lun 25 ene — **[T]** Dominios maliciosos
- [ ] Mar 26 ene — **[L]** LAB-68 `domain_check.py`

**Bloque C — Defensa y cierre**
- [ ] Mié 27 ene — **[T]** Concientización + mapa de amenazas
- [ ] Jue 28 ene — **[T]** GoPhish teoría
- [ ] Vie 29 ene — **[L]** LAB-70 Campaña GoPhish
- [ ] Lun 1 feb — **[L]** LAB-71 n8n triaje antiphishing
- [ ] Mar 2 feb — **[T]** Threat intelligence
- [ ] Mié 3 feb — **[L]** LAB-72 Feed AlienVault OTX
- [ ] Jue 4 feb — **[T]** KEV de CISA
- [ ] Vie 5 feb — **[L]** LAB-73 `kev_crosscheck.py`
- [ ] Lun 8 feb — **[T]** 🎯 Examen de Unidad 3
- [ ] Mar 9 feb — **[L]** LAB-75 Portfolio GitHub
- [ ] Mié 10 feb — **[T]** Buffer → **Unidad 3 completa**

---

*Continúa en [Unidad-4-Proteccion-Datos-y-Endpoints.md](Unidad-4-Proteccion-Datos-y-Endpoints.md) — desde el jueves 11 de febrero.*
