# Fase 2 — Linux Profundo + DevSecOps Profundo + SOC Básico (8 sep – 23 oct 2026)

> Continuación de [Fase 1](<Fase1_Linux Fundamentos + DevSecOps-Intro-(25-ago–7-sep-2026).md>).
> Ritmo: 2 h/día · **Sábados y domingos descanso fijo**.
> Paralelo: 1 h/día en [Unidad-1b-Riesgo-Cripto-Auditoria.md](../Calendario-Mes/Unidad-1b-Riesgo-Cripto-Auditoria.md) hasta el 28 sep, y en [Unidad-2-SOC-y-DFIR.md](../Calendario-Mes/Unidad-2-SOC-y-DFIR.md) desde el 29 sep. El Bloque C (SOC básico, 20–23 oct) cae justo al cierre de la Unidad 2 — teoría y práctica de SOC coinciden en el tiempo.
>
> Fechas verificadas contra el calendario real 2026 (corregidas el 2026-08-25).
>
> **Ampliada el 2026-08-26:** el Bloque B pasa de 10 a **20 días** para cerrar los huecos frente al temario SDLC de capacitación de Millicom (OWASP Top 10 con las manos, Mobile Top 10, redes/VPN/IPsec, modelado de amenazas completo y privacidad para desarrolladores). La fase pasa de 24 a **34 días** y todo el plan posterior se desplaza 10 días hábiles — ver el [mapeo al final de este documento](#cobertura-del-temario-sdlc-de-millicom).

---

## Objetivo de la fase

Profundizar Linux hasta el nivel que exige un rol de seguridad real (hardening, análisis forense básico, scripting de seguridad). Dominar DevSecOps con pipeline completo: SAST, SCA, IaC scanning, contenedores seguros, seguridad de aplicación web y móvil, y modelado de amenazas aplicado. Cerrar con una semana de SOC básico para entender detección y respuesta antes de entrar a Cloud.

---

## Bloque A — Linux profundo (8–21 sep, 10 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 11 | **Mar 8 sep** | Linux hardening: deshabilitar servicios innecesarios, firewall con ufw/iptables | TryHackMe: Linux Server Hardening (free) | Reducir la superficie de ataque de un servidor Linux desde cero |
| 12 | **Mié 9 sep** | Linux: gestión de paquetes, actualizaciones de seguridad, apt/yum | OverTheWire: Natas niveles 0–3 | Entender por qué los parches son el control más efectivo contra vulnerabilidades conocidas |
| 13 | **Jue 10 sep** | Linux: análisis de logs con grep/awk/sed — detectar intentos de login fallidos | Laboratorio propio: parsear `/var/log/auth.log` en Kali | Leer evidencia de un ataque directamente desde los logs del sistema |
| 14 | **Vie 11 sep** | Linux: scripting de seguridad — script que detecta puertos abiertos y usuarios con sudo | Escribir `audit_linux.sh` en Kali | Automatizar una auditoría básica de seguridad con bash |
| — | *Sáb 12 sep* | 🛌 Descanso | — | — |
| — | *Dom 13 sep* | 🛌 Descanso | — | — |
| 15 | **Lun 14 sep** | Linux: permisos especiales (SUID, SGID, sticky bit) y escalada de privilegios básica | TryHackMe: Linux PrivEsc (free) — primeras salas | Entender cómo un atacante escala privilegios y cómo prevenirlo |
| 16 | **Mar 15 sep** | Linux: variables de entorno, PATH hijacking, crontab inseguro | TryHackMe: Linux PrivEsc (free) — continuación | Identificar vectores de escalada de privilegios comunes en entornos reales |
| 17 | **Mié 16 sep** | Linux: análisis de procesos sospechosos — ps, lsof, netstat, /proc | Laboratorio propio: lanzar un proceso en background y detectarlo | Saber qué corre en el sistema y detectar anomalías sin herramientas externas |
| 18 | **Jue 17 sep** | Linux: cifrado de discos y archivos — GPG, openssl, LUKS básico | Laboratorio propio: cifrar y descifrar un archivo con GPG y openssl | Aplicar confidencialidad a nivel de sistema de archivos |
| 19 | **Vie 18 sep** | Linux: SSH hardening — deshabilitar root, cambiar puerto, fail2ban | Laboratorio propio en Kali: configurar `sshd_config` + instalar fail2ban | Endurecer el servicio más expuesto de cualquier servidor Linux |
| — | *Sáb 19 sep* | 🛌 Descanso | — | — |
| — | *Dom 20 sep* | 🛌 Descanso | — | — |
| 20 | **Lun 21 sep** | Repaso Linux: mini-auditoría completa de la VM Kali con `audit_linux.sh` | Script propio + checklist CIS Benchmarks Linux (free, cisecurity.org) | Consolidar todo lo aprendido en una auditoría real documentada |

---

## Bloque B — DevSecOps profundo (22 sep – 19 oct, 20 días)

> Ampliado de 10 a 20 días el 2026-08-26. Se organiza en cuatro sub-bloques temáticos.

### B1 — Seguridad de aplicación web con las manos (22–25 sep, 4 días)

> Hasta ahora el OWASP Top 10 estaba delegado entre planes y no aterrizaba en ningún día concreto: se tocaba solo como *hallazgo de herramienta* (ZAP, SonarQube). Estos cuatro días lo convierten en explotación manual.

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 21 | **Mar 22 sep** | OWASP Top 10 (2021): panorama de las 10 categorías y cómo se relacionan entre sí | owasp.org/Top10 + crear cuenta en **PortSwigger Web Security Academy** (gratis, íntegro) | Tener el mapa completo antes de explotar nada — saber qué busca cada categoría |
| 22 | **Mié 23 sep** | Inyección SQL: `UNION`, ciega basada en booleanos, ciega temporizada | PortSwigger Web Security Academy — labs de SQL injection (apprentice + practitioner) | Explotar SQLi a mano, no leerla en un informe de SonarQube |
| 23 | **Jue 24 sep** | XSS: reflejado, almacenado y DOM-based. Por qué el escape depende del contexto | PortSwigger — labs de Cross-site scripting | Entender que "sanitizar la entrada" no es la respuesta: el contexto de salida manda |
| 24 | **Vie 25 sep** | Control de acceso roto, IDOR, CSRF y SSRF | PortSwigger — labs de Access control, CSRF y SSRF | El fallo #1 del Top 10 y el que ninguna herramienta automática detecta — enlaza con **BOLA** del plan de 3 meses |
| — | *Sáb 26 sep* | 🛌 Descanso | — | — |
| — | *Dom 27 sep* | 🛌 Descanso | — | — |

### B2 — Cadena de suministro y contenedores (28 sep – 1 oct, 4 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 25 | **Lun 28 sep** | DevSecOps: SCA — análisis de dependencias vulnerables con OWASP Dependency-Check | OWASP Dependency-Check (free, owasp.org/www-project-dependency-check) | Detectar librerías con CVEs conocidos antes de desplegar |
| 26 | **Mar 29 sep** | DevSecOps: contenedores seguros — Dockerfile best practices, usuario no-root, imagen mínima | Laboratorio propio: construir una imagen Docker segura vs insegura y comparar | Entender por qué un contenedor mal configurado es una vulnerabilidad |
| 27 | **Mié 30 sep** | DevSecOps: escaneo de contenedores con Trivy | Trivy (aquasecurity.github.io/trivy) — escanear la imagen Docker del día anterior | Detectar CVEs en imágenes de contenedor antes de subirlas a producción |
| 28 | **Jue 1 oct** | DevSecOps: IaC security — escanear Terraform/CloudFormation con Checkov | Checkov (checkov.io, free) — escanear una plantilla IaC de ejemplo | Detectar configuraciones inseguras en infraestructura antes de desplegarla |

### B3 — Redes, pipeline y política (2–9 oct, 6 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 29 | **Vie 2 oct** | Redes para AppSec: TCP vs UDP, puertos, firewalls con estado, segmentación de red | Nmap Book cap. 4 (nmap.org/book, free) + laboratorio propio con `iptables` — retoma el día 11 | Saber qué protege un firewall y qué se le escapa — prerequisito del día siguiente |
| — | *Sáb 3 oct* | 🛌 Descanso | — | — |
| — | *Dom 4 oct* | 🛌 Descanso | — | — |
| 30 | **Lun 5 oct** | VPN e IPsec: túneles, modo transporte vs túnel, AH vs ESP, IKEv2. WireGuard como alternativa moderna | Laboratorio propio: túnel WireGuard entre dos VMs (wireguard.com) + strongSwan para ver IPsec clásico | Entender qué garantiza realmente un túnel cifrado y qué no — el tema de red que más aparece en Security+ |
| 31 | **Mar 6 oct** | DevSecOps: pipeline CI/CD completo — GitHub Actions con Semgrep + gitleaks + Trivy en secuencia | Laboratorio propio: repo GitHub con pipeline de seguridad completo | Tener un pipeline DevSecOps real funcionando que pueda mostrarse en el portfolio |
| 32 | **Mié 7 oct** | DevSecOps: DAST — OWASP ZAP contra WebGoat (app vulnerable local) | OWASP ZAP (free) + OWASP WebGoat (free, github.com/WebGoat/WebGoat) | Ahora que sabes explotar SQLi y XSS a mano, ver qué encuentra ZAP **y qué se le escapa** |
| 33 | **Jue 8 oct** | DevSecOps: gestión de secretos — HashiCorp Vault básico | Vault dev mode (developer.hashicorp.com/vault, free) | Entender por qué las variables de entorno no son suficientes para gestionar secretos |
| 34 | **Vie 9 oct** | DevSecOps: política de seguridad como código — Open Policy Agent (OPA) básico | OPA (openpolicyagent.org, free) — escribir una política simple | Automatizar decisiones de seguridad con código, no con procesos manuales |
| — | *Sáb 10 oct* | 🛌 Descanso | — | — |
| — | *Dom 11 oct* | 🛌 Descanso | — | — |

### B4 — Móvil, diseño y privacidad (12–19 oct, 6 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 35 | **Lun 12 oct** | OWASP Mobile Top 10 (2024): panorama + el estándar MASVS | mas.owasp.org — Mobile Top 10 y MASVS | Qué cambia en móvil: el binario está en manos del atacante, no en tu servidor |
| 36 | **Mar 13 oct** | Móvil: análisis estático de un APK — secretos embebidos, permisos, almacenamiento inseguro | MobSF (github.com/MobSF/Mobile-Security-Framework-MobSF, free) sobre un APK de prueba de OWASP MASTG | Ver con las manos por qué "hardcodear la API key en la app" es una vulnerabilidad, no un atajo |
| 37 | **Mié 14 oct** | Modelado de amenazas I: STRIDE aplicado a un microservicio, diagrama de flujo de datos | OWASP Threat Dragon (free, owasp.org) | Identificar amenazas en el diseño antes de escribir código |
| 38 | **Jue 15 oct** | Modelado de amenazas II: implicaciones de diseño del modelo y **restricciones de codificación** derivadas de él | Continuar el modelo del día anterior + OWASP Threat Modeling Cheat Sheet | Cerrar el ciclo: un modelo de amenazas que no cambia el código no sirve de nada |
| 39 | **Vie 16 oct** | Privacidad para desarrolladores: tipos de dato sensible, privacidad desde el diseño, pruebas de privacidad | AEPD — guía de privacidad desde el diseño + OWASP Top 10 Privacy Risks · Laboratorio: clasificar los campos de la BBDD de `Modulo_Policial` | La privacidad es una competencia de desarrollo, no solo un trámite legal — enlaza con el LAB-83 (Mini-DPIA) de la Unidad 4 |
| — | *Sáb 17 oct* | 🛌 Descanso | — | — |
| — | *Dom 18 oct* | 🛌 Descanso | — | — |
| 40 | **Lun 19 oct** | Repaso DevSecOps: documentar el pipeline completo, conectarlo con controles del Anexo A ISO 27002 y con el temario SDLC de Millicom | Pipeline propio en GitHub + tabla de controles | Demostrar que cada herramienta del pipeline implementa un control de seguridad real |

---

## Bloque C — SOC básico (20–23 oct, 4 días)

> Solo fundamentos y una práctica real — SOC es puerta de entrada conceptual, no el foco del plan.

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 41 | **Mar 20 oct** | SOC: estructura L1/L2/L3, ciclo de vida de una alerta, SIEM básico | TryHackMe: SOC Level 1 — sala "Security Operations" (free) | Entender el rol del analista SOC y cómo se triajan alertas |
| 42 | **Mié 21 oct** | SOC: MITRE ATT&CK — táctica, técnica, procedimiento | attack.mitre.org + TryHackMe: sala "MITRE" (free) | Hablar el lenguaje común de detección de amenazas |
| 43 | **Jue 22 oct** | SOC: EDR básico — qué detecta Wazuh que un antivirus no detecta | LetsDefend (free tier) + documentación Wazuh | Entender qué telemetría genera un EDR y por qué importa |
| 44 | **Vie 23 oct** | SOC: práctica de triaje — resolver 1 caso real completo | LetsDefend (free tier) o CyberDefenders (free tier) — 1 caso completo | Aplicar el ciclo de triaje en un caso real con evidencia, no en teoría |

---

## Cobertura del temario SDLC de Millicom

La capacitación general de SDLC de Millicom exige los temas de la columna izquierda. Con el Bloque B ampliado, esto es lo que los cubre:

| Tema exigido | Dónde se cubre |
|---|---|
| OWASP Top 10 | **Días 21–24** (panorama + SQLi + XSS + control de acceso) |
| OWASP Mobile Top 10 | **Días 35–36** |
| Reducción de la superficie de ataque | Día 11 · Unidad 1a (principios) |
| Defensa en profundidad · Privilegio mínimo · Valores predeterminados seguros | Unidad 1a · Fase 1 día 2 · Día 26 (Docker) |
| Redes básicas (VPN, IPsec, TCP/UDP, firewalls) | **Días 29–30** |
| Modelado de amenazas: panorama, implicaciones de diseño, restricciones de codificación | **Días 37–38** |
| Protección de datos | Unidad 4 · Día 33 (secretos) |
| Autenticación y autorización | Unidad 1a (AAA) · Día 24 (control de acceso) · plan DevSecOps semanas 5–7 |
| Codificación segura: XSS | **Día 23** |
| Codificación segura: inyección SQL | **Día 22** |
| Codificación segura: criptografía (SSL/TLS) | Unidad 1b día 13 · Unidad 4 (27 nov) · **Día 30** (túneles) |
| Pruebas de seguridad: diferencia con las funcionales, métodos, evaluación de riesgos | Bloque B completo (SAST/DAST/SCA/IaC) · ISO 27005 en Unidad 1b |
| Privacidad: datos sensibles, diseño, pruebas | **Día 39** · LAB-83 Mini-DPIA (Unidad 4) |
| Desbordamientos de búfer · aritmética de enteros | **No aplica** — el propio temario los limita a aplicaciones en C y C++; el stack es NestJS/TypeScript |

Los cuatro temas "avanzados" del final del documento de Millicom (arquitectura de seguridad avanzada, interfaces de usuario confiables, vulnerabilidades en detalle, mitigaciones personalizadas) quedan fuera de alcance — el propio documento los condiciona a "cuando el tiempo y los recursos lo permitan".

---

## Registro de progreso

**Bloque A — Linux profundo**
- [ ] Mar 8 sep — Linux hardening · THM Linux Server Hardening
- [ ] Mié 9 sep — Gestión de paquetes · Natas 0–3
- [ ] Jue 10 sep — Análisis de logs · /var/log/auth.log
- [ ] Vie 11 sep — Script `audit_linux.sh`
- [ ] Lun 14 sep — SUID/SGID · THM Linux PrivEsc
- [ ] Mar 15 sep — PATH hijacking · THM Linux PrivEsc continuación
- [ ] Mié 16 sep — Procesos sospechosos · ps/lsof/netstat
- [ ] Jue 17 sep — Cifrado GPG/openssl
- [ ] Vie 18 sep — SSH hardening + fail2ban
- [ ] Lun 21 sep — Mini-auditoría Linux completa

**Bloque B1 — Seguridad de aplicación web**
- [ ] Mar 22 sep — OWASP Top 10: panorama + PortSwigger
- [ ] Mié 23 sep — Inyección SQL con las manos
- [ ] Jue 24 sep — XSS con las manos
- [ ] Vie 25 sep — Control de acceso roto, IDOR, CSRF, SSRF

**Bloque B2 — Cadena de suministro y contenedores**
- [ ] Lun 28 sep — SCA · OWASP Dependency-Check
- [ ] Mar 29 sep — Docker seguro vs inseguro
- [ ] Mié 30 sep — Trivy en contenedores
- [ ] Jue 1 oct — IaC security · Checkov

**Bloque B3 — Redes, pipeline y política**
- [ ] Vie 2 oct — Redes para AppSec · TCP/UDP, firewalls, segmentación
- [ ] Lun 5 oct — VPN e IPsec · WireGuard + strongSwan
- [ ] Mar 6 oct — Pipeline CI/CD completo en GitHub Actions
- [ ] Mié 7 oct — DAST · OWASP ZAP + WebGoat
- [ ] Jue 8 oct — Gestión de secretos · Vault
- [ ] Vie 9 oct — OPA básico

**Bloque B4 — Móvil, diseño y privacidad**
- [ ] Lun 12 oct — OWASP Mobile Top 10 + MASVS
- [ ] Mar 13 oct — Análisis estático de APK · MobSF
- [ ] Mié 14 oct — Threat modeling I · STRIDE + Threat Dragon
- [ ] Jue 15 oct — Threat modeling II · restricciones de codificación
- [ ] Vie 16 oct — Privacidad para desarrolladores
- [ ] Lun 19 oct — Repaso DevSecOps + tabla controles ISO 27002 + mapeo SDLC

**Bloque C — SOC básico**
- [ ] Mar 20 oct — SOC estructura + SIEM · THM SOC Level 1
- [ ] Mié 21 oct — MITRE ATT&CK · THM MITRE room
- [ ] Jue 22 oct — EDR · LetsDefend + Wazuh
- [ ] Vie 23 oct — Triaje caso real · LetsDefend o CyberDefenders

---

*Continúa en [Fase 3](<Fase3_Cloud_Security_Fundamentos+Laboratorios_AWS_(26_oct–26_nov_2026).md>) — Cloud Security.*
