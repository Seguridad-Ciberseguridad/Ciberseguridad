# Unidad 4 — Protección: datos, vulnerabilidades, endpoints e identidad (23 nov – 23 dic 2026)

> Continuación de [Unidad 3](Unidad-3-Amenazas-y-Ataques.md). Índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Ritmo: 1 h/día · lunes a sábado · domingo descanso fijo.** Fechas verificadas contra el calendario real.
> Cada día trae un **laboratorio corto** en la columna 🧪. Leyenda en [Mes-1, Parte 4](Unidad-1a-Fundamentos-e-ISO.md#cómo-leer-la-columna--laboratorio).
> Paralelo lun–vie: 2 h/día en HTB-Plan — [Fase 3](<../HTB-Plan/Fase3_Cloud_Security_Fundamentos+Laboratorios_AWS_(26_oct–26_nov_2026).md>) hasta el 26 nov, y [Fase 4](<../HTB-Plan/Fase4_Cloud_Security_Especialización+Certificaciones_(27_nov_2026–19_feb_2027).md>) desde el 27 nov.
>
> **Última unidad de la pista de teoría.** Cierra el **23 de diciembre**, antes de la pausa de fin de año.
> Ampliada el 2026-08-25 (Opción B): **+2 días de gestión de vulnerabilidades** y **+3 días de identidad/IAM** (de 1 a 4 días), porque IAM es la habilidad nº1 de Cloud Security y todo el HTB-Plan gira en torno a ella.
>
> Creado: **2026-08-25**.

---

## Objetivo de la unidad

Cerrar el círculo. La Unidad 1 dio el marco, la 2 la detección, la 3 las amenazas — esta da la **protección**: datos, vulnerabilidades, endpoints e identidad, que es donde ocurre el 90% del trabajo real de seguridad.

Es la unidad con más automatización: al terminar tendrás un **dashboard de seguridad semanal** que corre solo y te llega por Gmail, hecho con los scripts de esta unidad y de la anterior.

---

## Bloque A — Protección de datos (23 nov – 3 dic, 10 días)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 78 | **Lun 23 nov** | **Clasificación de datos**: público, interno, confidencial, restringido | 📊 **LAB-76 · Clasificar tu inventario** — asigna nivel a los 10 activos del entregable de la Unidad 1 | ISO 27002 control 5.12 · INCIBE | Sin clasificación no hay protección posible |
| 79 | **Mar 24 nov** | **Ciclo de vida del dato (ILM/DLM)** y **borrado seguro** | 🐧 **LAB-77 · Borrado verificable** — borra un archivo con `shred` y demuestra que no se recupera con `photorec` | ISO 27002 5.13/8.10 · NIST SP 800-88 | "Borrar" no es borrar — verlo con las manos |
| 80 | **Mié 25 nov** | Descubrimiento de datos sensibles (base de un DLP) | 🐍 **LAB-78 · `data_classifier.py`** — busca patrones (CI, tarjeta, email, teléfono) en archivos con regex | `re` + patrones bolivianos | DLP casero: encontrar datos sensibles donde no deberían |
| 81 | **Jue 26 nov** | **DLP** (Data Loss Prevention): dónde se aplica (endpoint, red, cloud) y sus límites | 📊 **LAB-79 · Puntos de fuga** — mapa de por dónde puede salir un dato (USB, email, cloud, print) y qué DLP cubre cada uno | Microsoft Purview DLP (conceptos) | Qué puede y qué **no** puede un DLP comercial |
| 82 | **Vie 27 nov** | **Cifrado en reposo vs en tránsito**: TLS, disco, columnas en BBDD | 🐍 **LAB-80 · Cifrado de columna** — cifra un campo sensible en SQLite con una clave gestionada aparte | Cloudflare (TLS) · apuntes de `crypto_lab.py` | Qué protege cada capa — y qué **no** protege el cifrado de disco |
| 83 | **Sáb 28 nov** | **Gestión de claves y secretos**: KMS, Vault, rotación | 🐍 **LAB-81 · Migrar `.env` a Vault** — mueve un secreto de un `.env` a Vault dev mode y léelo desde un script | HashiCorp Vault · OWASP Secrets Mgmt Cheat Sheet | Por qué el `.env` no basta — conecta con gitleaks del HTB-Plan |
| — | *Dom 29 nov* | 🛌 Descanso | — | — | — |
| 84 | **Lun 30 nov** | **Backup y recuperación**: 3-2-1, RTO/RPO, la prueba de restauración | 🐧 **LAB-82 · Restauración probada** — restaura el backup del LAB-54 en otra ubicación y verifica integridad | NIST SP 800-34 · CISA backup guidance | Un backup no probado no es un backup |
| 85 | **Mar 1 dic** | Privacidad y cumplimiento: RGPD, ley boliviana de protección de datos, **DPIA** | 📊 **LAB-83 · Mini-DPIA** — evaluación de impacto de un tratamiento de datos ficticio, con medidas | AEPD · normativa boliviana vigente | Qué obligaciones legales aplican a los datos que clasificaste |
| 86 | **Mié 2 dic** | La herramienta que reporta | 📧 **LAB-84 · `data_classifier.py` → Gmail** — extiende el script para enviar su informe por correo | `smtplib` + envío de la Unidad 3 | Segunda herramienta que analiza **y** notifica |
| 87 | **Jue 3 dic** | Anonimización, seudonimización y datos sintéticos | 🐍 **LAB-85 · Datos sintéticos** — genera un dataset de prueba con Faker que respete el formato pero sin datos reales | AEPD (anonimización) · Faker (`Seguridad_de_Sistemas/herramientas/`) | Resolver el problema real ya documentado: pruebas sin datos reales |

---

## Bloque B — Gestión de vulnerabilidades (4–5 dic, 2 días · *Opción B*)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 88 | **Vie 4 dic** | El **ciclo de gestión de vulnerabilidades**: descubrir → priorizar (CVSS + KEV + contexto) → remediar → verificar | 📊 **LAB-86 · Flujo de remediación** — diagrama del ciclo con SLAs por severidad (crítica 24 h, alta 7 días...) | NIST SP 800-40 · CISA VM guidance | Un proceso continuo, no un escaneo suelto — cierra el hilo de Equifax |
| 89 | **Sáb 5 dic** | Escaneo de vulnerabilidades: cómo funciona un scanner y cómo se leen sus resultados | 🐧🔧 **LAB-87 · Escaneo con Trivy/Nmap** — escanea la VM de laboratorio (o una imagen Docker) y prioriza los 5 hallazgos top | Trivy · Nmap NSE (vuln) | Traducir una lista de CVEs en un plan de acción priorizado |
| — | *Dom 6 dic* | 🛌 Descanso | — | — | — |

---

## Bloque C — Protección de endpoints (7–12 dic, 6 días)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 90 | **Lun 7 dic** | Evolución: antivirus → EPP → **EDR** → XDR | 📊 **LAB-88 · Línea de tiempo de defensa** — qué problema resolvió cada generación y cuál dejó abierto | Glosario CrowdStrike/Microsoft · Wazuh | Entender qué aporta un EDR sobre un antivirus |
| 91 | **Mar 8 dic** | **EDR a fondo**: telemetría, detección por comportamiento, respuesta automatizada, *rollback* | 🔧 **LAB-89 · Regla de detección en Wazuh** — escribe una regla que alerte ante la creación de un proceso sospechoso | Wazuh (EDR) · Defender for Endpoint | Administrar un EDR, no solo consumir sus alertas |
| 92 | **Mié 9 dic** | Auditoría de postura de endpoint | 🐍🐧 **LAB-90 · `endpoint_audit.py`** — audita Defender, firewall y actualizaciones de Windows vía PowerShell + `subprocess` | PowerShell + Python | Verificar la postura real de un endpoint como lo hace un EDR a escala |
| 93 | **Jue 10 dic** | **Hardening**: CIS Benchmarks aplicados a Windows | 🔧 **LAB-91 · Medir CIS** — corre el CIS-CAT Lite (o checklist manual) contra tu máquina y cuenta el % de cumplimiento | CIS Benchmarks Windows (free) | Cuántos controles CIS cumple tu propia máquina |
| 94 | **Vie 11 dic** | **Gestión de parches**: el control más efectivo que existe | 📊 **LAB-92 · Cierre de Equifax** — reconstruye qué parche faltó y en qué punto del ciclo de VM se rompió | Caso Equifax (Unidad 1) · CISA KEV | Cerrar el hilo que arrancó el día 28 del plan |
| 95 | **Sáb 12 dic** | Automatizar la vigilancia | 🔁 **LAB-93 · Flujo n8n de CVEs** — cron diario → API de NVD → filtra tu stack (NestJS, PostgreSQL, Docker) → alerta por Gmail si CVSS ≥ 7 | n8n + API de NVD + `cve_watch.py` | El control detectivo que le faltó a Equifax, en tu propio entorno |
| — | *Dom 13 dic* | 🛌 Descanso | — | — | — |

---

## Bloque D — Gestión de identidad y acceso (14–18 dic, 5 días · *Opción B: IAM ampliado*)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 96 | **Lun 14 dic** | **IAM fundamentos**: identidad, autenticación, autorización, el modelo AAA aplicado | 📊 **LAB-94 · Modelo de identidad** — diagrama de cómo se autentica y autoriza un usuario en un sistema con roles | NIST SP 800-63 · apuntes IAM del HTB-Plan | La base de la identidad, que sostiene todo el IAM de AWS que ya practicas |
| 97 | **Mar 15 dic** | **MFA, SSO y federación**: factores, OAuth/OIDC, SAML | 🔧 **LAB-95 · MFA en una cuenta real** — activa MFA (TOTP) en una cuenta y entiende el flujo del código | NIST SP 800-63B | Por qué MFA corta el 99% del abuso de credenciales |
| 98 | **Mié 16 dic** | **PAM y mínimo privilegio**: cuentas privilegiadas, escalada, separación de deberes | 🐍 **LAB-96 · Auditor de privilegios** — script que lista usuarios con sudo/admin y marca los que exceden su rol | Documentación PAM · CIS Controls v8 | El principio de mínimo privilegio hecho verificable — núcleo del IAM cloud |
| 99 | **Jue 17 dic** | Credenciales comprometidas: cómo se filtran y cómo se detectan | 🐍 **LAB-97 · `password_audit.py`** — consulta la API de Have I Been Pwned (con k-anonymity) para ver si tus credenciales están filtradas | HIBP API · `hashlib` | Comprobar exposición real sin enviar la contraseña |
| 100 | **Vie 18 dic** | **Zero Trust**: los principios y qué significa implementarlo de verdad | 📊 **LAB-98 · Zero Trust vs perímetro** — tabla que contrasta un control clásico de perímetro con su equivalente Zero Trust | NIST SP 800-207 | Separar el concepto real del término de marketing |

---

## Bloque E — Integración y cierre (19–23 dic, 4 días)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 101 | **Sáb 19 dic** | **Continuidad de negocio**: BCP, DRP, análisis de impacto (BIA) | 📊 **LAB-99 · BIA de un servicio** — para 1 servicio, define RTO/RPO y el plan de recuperación | ISO 22301 (resumen) · NIST SP 800-34 | La seguridad no evita todo — hay que planificar el fallo |
| — | *Dom 20 dic* | 🛌 Descanso | — | — | — |
| 102 | **Lun 21 dic** | Integración de todo el track | 📧 **LAB-100 · Dashboard semanal** — flujo n8n que junta `endpoint_audit.py` + `cve_watch.py` + `data_classifier.py` + `password_audit.py` en un reporte por email | n8n + los 4 scripts | La pieza estrella del portfolio: seguridad automatizada de punta a punta |
| 103 | **Mar 22 dic** | 🎯 **Examen final del track de teoría** | — | Apuntes de las 4 unidades | Examen integrador de las 4 unidades |
| 104 | **Mié 23 dic** | Cierre + portfolio | 📊 **LAB-101 · Portfolio completo** — README maestro en GitHub con las 4 unidades, los 2 entregables y todos los scripts | GitHub + LinkedIn | **Fin de la pista de teoría** |

---

## Registro de progreso

**Bloque A — Protección de datos**
- [ ] Lun 23 nov — Clasificación de datos · **LAB-76**
- [ ] Mar 24 nov — ILM/DLM + borrado seguro · **LAB-77**
- [ ] Mié 25 nov — `data_classifier.py` · **LAB-78**
- [ ] Jue 26 nov — DLP: alcance y límites · **LAB-79**
- [ ] Vie 27 nov — Cifrado reposo vs tránsito · **LAB-80**
- [ ] Sáb 28 nov — Gestión de claves y secretos · **LAB-81**
- [ ] Lun 30 nov — Backup 3-2-1 + restauración · **LAB-82**
- [ ] Mar 1 dic — RGPD, ley boliviana, DPIA · **LAB-83**
- [ ] Mié 2 dic — 📧 `data_classifier.py` → Gmail · **LAB-84**
- [ ] Jue 3 dic — Anonimización y datos sintéticos · **LAB-85**

**Bloque B — Gestión de vulnerabilidades** *(Opción B)*
- [ ] Vie 4 dic — Ciclo de gestión de vulnerabilidades · **LAB-86**
- [ ] Sáb 5 dic — Escaneo con Trivy/Nmap · **LAB-87**

**Bloque C — Endpoints**
- [ ] Lun 7 dic — Antivirus → EPP → EDR → XDR · **LAB-88**
- [ ] Mar 8 dic — EDR a fondo + regla Wazuh · **LAB-89**
- [ ] Mié 9 dic — `endpoint_audit.py` · **LAB-90**
- [ ] Jue 10 dic — Hardening CIS · **LAB-91**
- [ ] Vie 11 dic — Gestión de parches (cierre Equifax) · **LAB-92**
- [ ] Sáb 12 dic — 🔁 Flujo n8n de CVEs · **LAB-93**

**Bloque D — Identidad y acceso** *(Opción B: IAM ampliado)*
- [ ] Lun 14 dic — IAM fundamentos · **LAB-94**
- [ ] Mar 15 dic — MFA, SSO, federación · **LAB-95**
- [ ] Mié 16 dic — PAM y mínimo privilegio · **LAB-96**
- [ ] Jue 17 dic — `password_audit.py` (HIBP) · **LAB-97**
- [ ] Vie 18 dic — Zero Trust · **LAB-98**

**Bloque E — Cierre**
- [ ] Sáb 19 dic — Continuidad de negocio (BCP/DRP/BIA) · **LAB-99**
- [ ] Lun 21 dic — 📧 **Dashboard semanal** · **LAB-100**
- [ ] Mar 22 dic — 🎯 **Examen final del track**
- [ ] Mié 23 dic — Portfolio completo · **LAB-101** → **pista de teoría completa**

---

## Qué queda al terminar (23 dic)

| Resultado | Detalle |
|---|---|
| **2 entregables formales** | Análisis de riesgo ISO 27005 (U1) · Informe de incidente NIST 800-61 (U2) |
| **~15 scripts propios** | riesgo, hash_lab, crypto_lab, cve_watch, evtx_parser, timeline_builder, hash_ioc, phish_headers, domain_check, data_classifier, endpoint_audit, password_audit + varios utilitarios |
| **3 flujos n8n** | Triaje antiphishing · vigilancia de CVEs · dashboard semanal |
| **101 laboratorios** | Uno por día, todos aplicables y en GitHub |
| **4 exámenes aprobados** | Uno por unidad |

No es "estudié ciberseguridad" — es **un portfolio de herramientas funcionando**, que es exactamente lo que diferencia a un desarrollador que pivota a seguridad de alguien que solo tiene certificados.

---

*Fin de la pista de teoría (23 dic). La pista de práctica ([HTB-Plan](../HTB-Plan/HTB-Plan-Overview.md)) continúa hasta el 5 de febrero de 2027 con la especialización en Cloud Security y las certificaciones.*
