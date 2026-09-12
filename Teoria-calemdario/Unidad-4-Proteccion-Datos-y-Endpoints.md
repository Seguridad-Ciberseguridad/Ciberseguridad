# Unidad 4 — Protección: datos, endpoints e identidad (11 feb – 13 mar 2027)

> Continuación de [Unidad-3](Unidad-3-Amenazas-y-Ataques.md). Índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Ritmo: 1 h/día · lunes a viernes · sábado y domingo descanso fijo.**
> `[T]` = día de teoría y apuntes · `[L]` = día de laboratorio, hora completa al artefacto.
>
> **Última unidad de la pista de teoría.** Cierra el **vie 13 mar 2027**.

---

## Temario

**Protección de datos**
- Clasificación, ciclo de vida del dato, borrado seguro
- DLP, cifrado en reposo y en tránsito, gestión de claves y secretos
- Backup y recuperación, RGPD/DPIA, anonimización

**Gestión de vulnerabilidades**
- Ciclo completo: descubrir → priorizar → remediar → verificar
- Escaneo con Trivy y Nmap NSE

**Endpoints**
- Evolución AV → EPP → EDR → XDR
- Reglas de detección en Wazuh, auditoría de postura, hardening CIS, gestión de parches

**Identidad y acceso**
- IAM fundamentos, MFA/SSO/federación, PAM y mínimo privilegio
- Credenciales comprometidas, Zero Trust

**Cierre**
- BCP/DRP/BIA, dashboard de seguridad automatizado

---

## Fuentes

| Fuente | Uso |
|---|---|
| **ISO 27002** | Controles de protección de datos (5.12, 5.13, 8.10) |
| **NIST SP 800-88** | Borrado seguro de medios |
| **NIST SP 800-34** | Continuidad y recuperación |
| **NIST SP 800-63B** | Autenticación y gestión de credenciales |
| **NIST SP 800-207** | Zero Trust Architecture |
| **HashiCorp Vault** | Gestión de secretos — documentación oficial |
| **CIS Benchmarks Windows** | Hardening — free tier |
| **Wazuh Documentation** | Reglas de detección EDR |
| **Trivy** | Escaneo de vulnerabilidades en contenedores |
| **HIBP API** | Have I Been Pwned — free con k-anonymity |
| **AEPD** | Guías RGPD y herramienta EIPD |

---

## Calendario (11 feb – 13 mar)

### Bloque A — Protección de datos (11 feb – 25 feb)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 1 | **[T]** | **Mié 11 feb** | **Clasificación de datos + DLP** — Niveles de clasificación: público, interno, confidencial, restringido. Cómo asignar el nivel correcto (criterio: impacto si se divulga). DLP (Data Loss Prevention): dónde se aplica (endpoint, red, cloud), qué puede y qué no puede detectar, falsos positivos. Fuente: ISO 27002 control 5.12 + Microsoft Purview DLP (conceptos). |
| 2 | **[T]** | **Jue 12 feb** | **Ciclo de vida del dato y borrado seguro** — ILM/DLM: creación, uso, almacenamiento, archivo, destrucción. Borrado seguro: por qué `delete` no borra (el sistema de archivos solo elimina el puntero). Métodos: sobreescritura (DoD 5220.22-M), destrucción física, desmagnetización. `shred` en Linux. NIST SP 800-88: categorías de sanitización (Clear, Purge, Destroy). Fuente: ISO 27002 5.13/8.10 + NIST SP 800-88. |
| 3 | **[L]** | **Vie 14 feb** | **LAB-77 · Borrado verificable** — En la VM Linux: crea un archivo con datos sensibles ficticios, bórralo con `shred -vzu -n 3 archivo.txt` (3 pasadas, verifica, elimina). Intenta recuperarlo con `photorec` o `testdisk`. Documenta en README: qué encontró la herramienta de recuperación y qué conclusión se extrae sobre la efectividad del borrado seguro. |
| 4 | **[T]** | **Lun 17 feb** | **Descubrimiento de datos sensibles** — Qué es un DLP basado en contenido: busca patrones (regex) en archivos para encontrar datos sensibles donde no deberían estar. Patrones comunes: números de tarjeta (Luhn), CI boliviana, emails, teléfonos, contraseñas hardcodeadas. Fuente: OWASP Sensitive Data Exposure. |
| 5 | **[L]** | **Mar 18 feb** | **LAB-78 · `data_classifier.py`** — Escanea recursivamente un directorio. Para cada archivo de texto detecta: números de tarjeta de crédito (regex + validación Luhn), CI boliviana (7–8 dígitos), emails, contraseñas hardcodeadas (patrones: `password=`, `secret=`, `api_key=`). Genera `sensitive_data_report.csv` con: archivo, línea, tipo de dato, fragmento anonimizado (muestra solo los primeros 4 caracteres). Librerías: `re`, `pathlib`, `pandas`. |
| 6 | **[T]** | **Mié 19 feb** | **Cifrado en reposo y en tránsito** — En reposo: cifrado de disco completo (BitLocker, LUKS), cifrado de columnas en BBDD, cifrado de archivos. En tránsito: TLS 1.3 (por qué 1.2 ya no es suficiente), certificados, HSTS. Gestión de claves: KMS, rotación, separación de claves y datos. Fuente: Cloudflare (TLS) + apuntes de `crypto_lab.py`. |
| 7 | **[L]** | **Jue 20 feb** | **LAB-80 · `column_encryption.py`** — Cifra un campo sensible (ej: número de tarjeta) en una base de datos SQLite. La clave de cifrado se gestiona separada de los datos (almacenada en variable de entorno). Usa AES-256-GCM con `pycryptodome`. Implementa: cifrar al insertar, descifrar al consultar, rotación de clave (re-cifra todos los registros con la nueva clave). Demuestra que sin la clave los datos son ilegibles. |
| 8 | **[T]** | **Vie 21 feb** | **Gestión de claves y secretos** — Por qué el `.env` no basta: está en el repositorio, en texto plano, sin rotación. HashiCorp Vault: arquitectura (secrets engine, auth methods, policies), modo dev para laboratorio. KMS en cloud: AWS KMS, Azure Key Vault. Rotación de secretos: por qué y con qué frecuencia. Fuente: HashiCorp Vault documentation + OWASP Secrets Management Cheat Sheet. |
| 9 | **[L]** | **Lun 24 feb** | **LAB-81 · Vault en modo dev** — Instala Vault en local (modo dev). Almacena un secreto (API key ficticia) en el path `secret/myapp/api`. Desde un script Python lee el secreto usando el SDK de Vault (`hvac`): autentica con token, lee el secreto, lo usa en una llamada HTTP ficticia. Demuestra que el secreto nunca aparece en el código ni en logs. Librerías: `hvac`, `requests`. |
| 10 | **[T]** | **Mar 25 feb** | **Backup, RTO/RPO + RGPD y anonimización** — Backup: regla 3-2-1 revisitada, backups inmutables (WORM), prueba de restauración. RTO (Recovery Time Objective) y RPO (Recovery Point Objective): cómo se definen y qué implican para la arquitectura. RGPD: principios clave (minimización, limitación de finalidad, exactitud). DPIA: cuándo es obligatoria. Anonimización vs seudonimización: diferencia legal y técnica. Fuente: NIST SP 800-34 + AEPD (guía DPIA). |
| 11 | **[L]** | **Mié 26 feb** | **LAB-84 · `data_classifier.py` → Gmail** — Extiende el `data_classifier.py` del LAB-78: añade un modo `--report-email` que envía el reporte por Gmail cuando encuentra datos sensibles. Usa `smtplib` con TLS y contraseña de aplicación en `.env`. El correo incluye: resumen ejecutivo (N archivos escaneados, M hallazgos por tipo), el CSV adjunto. Maneja el caso de 0 hallazgos (no envía correo innecesario). |

### Bloque B — Gestión de vulnerabilidades (27 feb – 4 mar)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 12 | **[T]** | **Jue 27 feb** | **Ciclo de gestión de vulnerabilidades + escaneo** — El ciclo completo: descubrir (escaneo), priorizar (CVSS + KEV + contexto de negocio), remediar (parche, mitigación, aceptación), verificar (re-escaneo). SLAs por severidad: crítica 24h, alta 7 días, media 30 días, baja 90 días. Cómo funciona un scanner: Trivy (contenedores/IaC), Nmap NSE (red). Fuente: NIST SP 800-40 + CISA VM guidance. |
| 13 | **[L]** | **Vie 28 feb** | **LAB-87 · Escaneo con Trivy y Nmap** — Parte 1: escanea una imagen Docker pública con `trivy image <imagen>`, exporta el reporte en JSON, filtra los 5 hallazgos de mayor severidad con un script Python y genera `vuln_priority.csv` con: CVE, severidad, paquete afectado, versión fija disponible. Parte 2: desde Kali lanza `nmap --script vuln <IP_Windows>` contra la VM víctima y documenta los hallazgos. Librerías: `json`, `pandas`. |

### Bloque C — Protección de endpoints (3 mar – 7 mar)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 14 | **[T]** | **Lun 3 mar** | **Evolución AV → EDR + EDR a fondo** — Antivirus: detección por firma, reactivo. EPP: añade heurística y sandbox. EDR: telemetría continua, detección por comportamiento, respuesta automatizada (aislamiento, rollback). XDR: correlación entre endpoint, red y cloud. EDR a fondo: cómo escribe una regla de detección, qué es el rollback de procesos, cómo funciona la respuesta automatizada. Fuente: Wazuh (EDR) + CrowdStrike glosario. |
| 15 | **[L]** | **Mar 4 mar** | **LAB-89 · Regla de detección en Wazuh** — Escribe una regla XML personalizada en Wazuh que alerte cuando: se crea un proceso `cmd.exe` o `powershell.exe` como hijo de `winword.exe` o `excel.exe` (técnica de macro maliciosa, ATT&CK T1204.002). Prueba la regla ejecutando el escenario en la VM Windows. Documenta en README: la regla XML, el Event ID que la dispara, la técnica ATT&CK y la acción de respuesta recomendada. |
| 16 | **[T]** | **Mié 5 mar** | **Auditoría de postura de endpoint** — Qué es la postura de seguridad de un endpoint: Defender activo, firewall habilitado, actualizaciones al día, BitLocker activo, usuarios sin privilegios innecesarios. Cómo auditarla programáticamente con PowerShell + Python. Fuente: CIS Controls v8 (control 4 y 7). |
| 17 | **[L]** | **Jue 6 mar** | **LAB-90 · `endpoint_audit.py`** — Audita la postura de seguridad de la VM Windows vía PowerShell ejecutado desde Python con `subprocess`. Verifica: estado de Windows Defender (activo/inactivo, última actualización de firmas), estado del firewall (los 3 perfiles), actualizaciones pendientes (Get-WindowsUpdate), usuarios con privilegios de administrador. Genera `endpoint_posture_report.json` con estado (OK/WARNING/CRITICAL) por cada control. Librerías: `subprocess`, `json`. |
| 18 | **[T]** | **Vie 7 mar** | **Hardening CIS + gestión de parches** — CIS Benchmarks: qué son, cómo se estructuran (Level 1 y Level 2), cómo se aplican a Windows. Gestión de parches: por qué es el control más efectivo (Equifax, WannaCry, Log4Shell — todos eran parches disponibles). Ciclo: inventario → escaneo → priorización (KEV primero) → prueba → despliegue → verificación. Fuente: CIS Benchmarks Windows + CISA KEV. |

### Bloque D — Identidad y acceso (10 mar – 11 mar)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 19 | **[T]** | **Lun 10 mar** | **IAM fundamentos + Zero Trust** — IAM: identidad (quién eres), autenticación (demuestras quién eres), autorización (qué puedes hacer), accounting (qué hiciste). Modelos de control de acceso: RBAC, ABAC, PBAC. MFA: factores (algo que sabes/tienes/eres), TOTP vs FIDO2. SSO y federación: OAuth 2.0, OIDC, SAML. PAM: cuentas privilegiadas, just-in-time access, grabación de sesiones. Zero Trust: "nunca confíes, siempre verifica" — los 7 principios del NIST SP 800-207. Fuente: NIST SP 800-63 + NIST SP 800-207. |
| 20 | **[L]** | **Mar 11 mar** | **LAB-95 + LAB-96 · MFA real + Auditor de privilegios** — Parte 1: activa MFA TOTP en una cuenta (GitHub o similar), documenta el flujo completo: generación del secreto TOTP, QR, verificación del código, códigos de recuperación. Parte 2: `privilege_auditor.py` — lista todos los usuarios del sistema Linux con `subprocess` + `getent`, identifica los que tienen sudo, cruza contra una lista de usuarios autorizados en YAML, genera `privilege_report.csv` marcando los que exceden su rol. Librerías: `subprocess`, `pyyaml`, `pandas`. |

### Bloque E — Integración y cierre (12–13 mar)

| # | Tipo | Fecha | Contenido |
|---|---|---|---|
| 21 | **[L]** | **Mié 12 mar** | **LAB-100 · Dashboard de seguridad semanal** — Flujo n8n que integra todas las herramientas construidas en el plan: (1) trigger semanal (cron), (2) ejecuta `data_classifier.py` y obtiene el resumen de hallazgos, (3) ejecuta `endpoint_audit.py` y obtiene el estado de postura, (4) consulta `cve_watch.py` para el stack definido, (5) consulta `kev_crosscheck.py` para el inventario de activos, (6) consolida todo en un correo HTML estructurado con secciones por herramienta, enviado por Gmail. Exportar como JSON + README. |
| 22 | **[T]** | **Jue 13 mar** | **🎯 Examen final + Portfolio completo** — Sin apuntes: (1) explica el ciclo de gestión de vulnerabilidades, (2) diferencia EDR de antivirus, (3) qué es Zero Trust en 3 principios concretos, (4) qué garantiza MFA que una contraseña sola no garantiza. **LAB-101 · Portfolio completo en GitHub** — Crea el repositorio `security-portfolio` con README maestro que enlaza los 4 repositorios de unidad, lista los 2 entregables formales, describe las herramientas construidas y los conceptos demostrados. **Fin de la pista de teoría.** |

---

## Registro de progreso

**Bloque A — Protección de datos**
- [ ] Mié 11 feb — **[T]** Clasificación de datos + DLP
- [ ] Jue 12 feb — **[T]** Ciclo de vida del dato + borrado seguro
- [ ] Vie 14 feb — **[L]** LAB-77 Borrado verificable
- [ ] Lun 17 feb — **[T]** Descubrimiento de datos sensibles
- [ ] Mar 18 feb — **[L]** LAB-78 `data_classifier.py`
- [ ] Mié 19 feb — **[T]** Cifrado en reposo y en tránsito
- [ ] Jue 20 feb — **[L]** LAB-80 `column_encryption.py`
- [ ] Vie 21 feb — **[T]** Gestión de claves y secretos
- [ ] Lun 24 feb — **[L]** LAB-81 Vault dev mode
- [ ] Mar 25 feb — **[T]** Backup/RTO/RPO + RGPD + anonimización
- [ ] Mié 26 feb — **[L]** LAB-84 `data_classifier.py` → Gmail

**Bloque B — Gestión de vulnerabilidades**
- [ ] Jue 27 feb — **[T]** Ciclo de gestión de vulnerabilidades + escaneo
- [ ] Vie 28 feb — **[L]** LAB-87 Trivy + Nmap NSE

**Bloque C — Endpoints**
- [ ] Lun 3 mar — **[T]** Evolución AV→EDR + EDR a fondo
- [ ] Mar 4 mar — **[L]** LAB-89 Regla de detección en Wazuh
- [ ] Mié 5 mar — **[T]** Auditoría de postura de endpoint
- [ ] Jue 6 mar — **[L]** LAB-90 `endpoint_audit.py`
- [ ] Vie 7 mar — **[T]** Hardening CIS + gestión de parches

**Bloque D — Identidad y acceso**
- [ ] Lun 10 mar — **[T]** IAM fundamentos + Zero Trust
- [ ] Mar 11 mar — **[L]** LAB-95+96 MFA real + auditor de privilegios

**Bloque E — Cierre**
- [ ] Mié 12 mar — **[L]** LAB-100 Dashboard semanal n8n
- [ ] Jue 13 mar — **[T]** 🎯 Examen final + **[L]** LAB-101 Portfolio completo → **pista de teoría completa**

---

## Qué queda al terminar (13 mar 2027)

| Resultado | Detalle |
|---|---|
| **2 entregables formales** | Análisis de riesgo ISO 27005 (U1) · Informe de incidente NIST 800-61 (U2) |
| **~15 scripts propios** | `sgsi_objectives`, `risk_matrix`, `hash_lab`, `crypto_lab`, `cve_watch`, `evtx_parser`, `timeline_builder`, `hash_ioc`, `phish_headers`, `domain_check`, `insider_threat_detector`, `kev_crosscheck`, `data_classifier`, `column_encryption`, `endpoint_audit`, `privilege_auditor` |
| **4 flujos n8n** | Proceso ISO 27005 · Programa de auditoría · Triaje antiphishing · Dashboard semanal |
| **4 exámenes aprobados** | Uno por unidad |
| **Infraestructura de laboratorio** | Wazuh + Sysmon + Kali + Windows 10 en red aislada |

---

*Fin de la pista de teoría — 13 de marzo de 2027.*
