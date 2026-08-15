# Plan de 4 Meses — Diplomado de Seguridad de Sistemas y Ciberseguridad

> Plan alineado al temario del diplomado. Un mes por unidad, en orden.
> Excepción: el laboratorio (Unidad 3) se empieza a montar en el Mes 1 porque se necesita para practicar todo lo demás.
> Ritmo objetivo: **12–15 h/semana**.

**Temario del diplomado**
- **Unidad 1:** Fundamentos de Seguridad de Sistemas y las ISO/IEC 27001, 27002, 27005 y 27032
- **Unidad 2:** Roles de la ciberseguridad (Analista SOC, DFIR)
- **Unidad 3:** Laboratorio de ciberseguridad
- **Unidad 4:** Prácticas de Pentesting y OSINT (Ethical Hacking)

Para cada unidad: **Teoría → Laboratorio con VMs → Caso real ("testimonio") → Entregable**.

---

## MES 1 — Unidad 1: Fundamentos + ISO/IEC 27001, 27002, 27005, 27032

### Teoría a dominar

**Fundamentos**
- Tríada CIA + autenticidad, no repudio, trazabilidad
- AAA (Autenticación, Autorización, Accounting)
- Riesgo = Amenaza × Vulnerabilidad × Impacto
- Defensa en profundidad, mínimo privilegio, Zero Trust, superficie de ataque

**Las cuatro ISO — qué es cada una (no las confundas, cae seguro):**

| Norma | Qué cubre | Frase para recordarla |
|---|---|---|
| **27001** | Requisitos del **SGSI** (Sistema de Gestión de Seguridad de la Información). Es **certificable**. | "El *qué*: qué exige un SGSI" |
| **27002** | Catálogo de **controles** y buenas prácticas (guía de implementación del Anexo A) | "El *cómo*: cómo aplicar cada control" |
| **27005** | Metodología de **gestión de riesgos** de seguridad | "El *riesgo*: identificar, analizar, tratar" |
| **27032** | Ciberseguridad en el **ciberespacio** (protección de internet, colaboración entre actores) | "El *ciberespacio*: más allá de la organización" |

Dominar también:
- **Ciclo PDCA** (Planificar-Hacer-Verificar-Actuar) que estructura el 27001
- Estructura del **Anexo A** del 27001 (~93 controles en la versión 2022)
- Proceso de gestión de riesgo del 27005: activos → amenazas → vulnerabilidades → probabilidad × impacto → tratamiento (mitigar / aceptar / transferir / evitar)
- **SoA** (Statement of Applicability / Declaración de Aplicabilidad)

### Laboratorio (montaje inicial, se amplía en el Mes 3)
- Instalar **VirtualBox** + Extension Pack
- Importar **Kali Linux** (atacante) y un **Windows 10** (víctima)
- Configurar red **"Solo anfitrión"** — aislada, nunca en puente
- Tomar un snapshot limpio de cada VM

### Testimonio / caso real
- **Equifax (2017):** falta de gestión de parches → 147 millones de datos filtrados. Analizarlo con la lente ISO: ¿qué control del Anexo A falló? ¿qué habría dicho un análisis de riesgo 27005?
- Leer un **informe de auditoría ISO 27001** de ejemplo (hay públicos).

### Entregable del mes
**Análisis de riesgos según ISO 27005** de una empresa ficticia pequeña: tabla de 10 activos, amenazas, vulnerabilidades, valoración de riesgo y tratamiento, más una mini-**Declaración de Aplicabilidad**.

**Lectura del mes:** *Security Engineering* (Ross Anderson) — gratis en su web, capítulos 1–5.

---

## MES 2 — Unidad 2: Roles de ciberseguridad (Analista SOC, DFIR)

### Teoría a dominar

**Analista SOC**
- Estructura del SOC: niveles **L1 (triaje) / L2 (investigación) / L3 (hunting/experto)**
- **SIEM**: qué es y cómo correlaciona eventos (Splunk, ELK, Wazuh, Microsoft Sentinel)
- **EDR/XDR**, gestión de alertas, falsos positivos, *tuning* de reglas
- **MITRE ATT&CK** como lenguaje común: táctica → técnica → procedimiento
- Métricas: MTTD (tiempo de detección), MTTR (tiempo de respuesta)

**DFIR (Digital Forensics & Incident Response)**
- Ciclo de respuesta a incidentes **NIST SP 800-61**: Preparación → Detección/Análisis → Contención → Erradicación → Recuperación → Lecciones aprendidas
- Orden de volatilidad (RFC 3227), cadena de custodia, adquisición de evidencia
- IoC vs TTP y la **pirámide del dolor**

### Laboratorio con VMs
1. Instalar **Sysmon** en la VM Windows (config de SwiftOnSecurity)
2. Desplegar **Wazuh** (SIEM/EDR gratuito) o un **ELK** — recibir los logs de la víctima
3. Lanzar un ataque simple desde Kali (escaneo, fuerza bruta SSH)
4. **Encontrarlo en el SIEM** ← ejercicio central: pensar como analista L1 haciendo triaje

### Práctica guiada
- **TryHackMe** ruta *SOC Level 1*
- **CyberDefenders** — 2 retos Blue Team
- **LetsDefend** (nivel gratuito) — alertas reales de SOC

### Testimonio / caso real
- **Target (2013):** el SOC **sí** recibió las alertas y las ignoró. Estudiar el fallo humano, no solo el técnico.
- **Darknet Diaries** — un episodio sobre respuesta a incidentes (p. ej. ransomware).

### Entregable del mes
**Informe de respuesta a incidente** (NIST 800-61) sobre el ataque detectado en el SIEM: timeline, técnicas ATT&CK, contención y lecciones aprendidas.

---

## MES 3 — Unidad 3: Laboratorio de ciberseguridad (ampliación completa)

Convertir el laboratorio básico en un **entorno de ataque-defensa completo**, base de la Unidad 4 y del proyecto final.

### Teoría a dominar
- Arquitectura de red segura: **DMZ, segmentación, VLAN**
- Defensas: **firewall (iptables/UFW), IDS/IPS (Suricata/Snort), WAF**
- Bastionado (*hardening*) según **CIS Benchmarks**
- Diseño de un *cyber range*: atacante, víctima, sensor, colector

### Laboratorio — el entorno definitivo

```
[ Kali - atacante ]───┐
                      ├──[ Red aislada: Solo anfitrión ]
[ Windows + Sysmon ]──┤          │
[ Metasploitable2 /   │     [ Suricata: sensor IDS ]
  VulnHub / DVWA ]─────┘          │
                            [ Wazuh/ELK: colector ]
```

Máquinas vulnerables gratis:
- **Metasploitable 2** — Linux deliberadamente vulnerable
- **DVWA / OWASP Juice Shop** — apps web vulnerables
- **VulnHub** — máquinas descargables tipo CTF
- Máquinas de **TryHackMe/HTB** cuando se quiera algo servido

### Práctica
- Configurar Suricata y **generar la primera alerta** atacándose a uno mismo
- Aplicar *hardening* CIS a la VM Windows y medir qué cambia
- Documentar la topología con un diagrama

### Testimonio / caso real
- Estudiar *home labs* profesionales: canal **13Cubed** y writeups de **TryHackMe**. Comparar con el propio.

### Entregable del mes
**Documento de arquitectura del laboratorio**: diagrama de red, inventario de VMs, controles defensivos instalados y flujo de telemetría.

---

## MES 4 — Unidad 4: Pentesting y OSINT (Ethical Hacking)

### Teoría a dominar

**Metodología (en orden):**
```
Reconocimiento → Enumeración → Análisis de vulnerabilidades →
Explotación → Post-explotación → Escalada de privilegios →
Movimiento lateral → Persistencia → Exfiltración → Borrado → Informe
```
Marcos: **PTES, OWASP Testing Guide, Cyber Kill Chain, MITRE ATT&CK**

**Lo legal (crítico):** alcance, *rules of engagement*, autorización escrita. Sin permiso no es ethical hacking, es delito.

**OSINT**
- Reconocimiento pasivo vs activo
- Fuentes: Google Dorks, **Shodan**, Whois, DNS, redes sociales, metadatos, brechas filtradas
- Herramientas: **theHarvester, Maltego, recon-ng, SpiderFoot**

**Vulnerabilidades web — OWASP Top 10:** SQLi, XSS, CSRF, SSRF, IDOR, control de acceso roto, deserialización insegura

### Laboratorio con VMs
1. **OSINT**: perfil completo de un dominio autorizado con theHarvester + Shodan + Google Dorks
2. **Pentest completo** contra Metasploitable/DVWA en la red aislada, recorriendo toda la metodología
3. **Escalada de privilegios** en Linux y Windows
4. **Doble vista**: mientras se ataca, revisar qué se ve desde el SIEM del Mes 2 — unir ofensiva y defensiva

### Práctica guiada
- **PortSwigger Web Security Academy** (gratis) — mínimo 25 labs del OWASP Top 10
- **TryHackMe** ruta *Jr Penetration Tester*
- **Nmap a fondo**

### Aprovechar Python (ventaja competitiva)
- Escáner de puertos con `socket`
- Script OSINT que consulte la API de Shodan/VirusTotal
- Fuzzer de directorios web básico
- Parser de logs que detecte el ataque en el lado defensivo

### Testimonio / caso real
- Leer un **informe de pentest público** (plantillas de TCM Security, ejemplos anonimizados) para ver cómo se redacta el entregable profesional.

### Entregable final — proyecto integrador
Ejecutar una cadena de ataque completa contra el laboratorio, mapearla a MITRE ATT&CK, detectarla desde el lado defensivo, y escribir **dos informes del mismo evento**:
1. **Informe de pentesting** (hallazgos, CVSS, remediación)
2. **Informe de respuesta a incidente** (timeline, contención, lecciones)

---

## Resumen del plan

| Mes | Unidad | Foco | Entregable |
|---|---|---|---|
| **1** | U1 — Fundamentos + ISO | Teoría, riesgo, las 4 normas | Análisis de riesgos ISO 27005 + SoA |
| **2** | U2 — Roles SOC/DFIR | SIEM, triaje, respuesta a incidentes | Informe de incidente NIST 800-61 |
| **3** | U3 — Laboratorio | Cyber range ataque-defensa completo | Documento de arquitectura |
| **4** | U4 — Pentesting + OSINT | Metodología ofensiva, ethical hacking | Doble informe: pentest + respuesta |

## Plataformas por unidad

- **U1:** documentación ISO (resúmenes públicos), *Security Engineering* (Ross Anderson, gratis)
- **U2:** TryHackMe *SOC Level 1*, CyberDefenders, LetsDefend, Wazuh
- **U3:** VirtualBox, Metasploitable, VulnHub, DVWA, Suricata
- **U4:** PortSwigger Academy (gratis), TryHackMe *Jr Penetration Tester*, scripts propios en Python

## Ritmo semanal (12–15 h)

| Bloque | Horas |
|---|---|
| Teoría + apuntes propios | 4 h |
| Práctica en plataformas | 5 h |
| Laboratorio propio con VMs | 4 h |
| Documentación / portfolio | 2 h |

> **Regla de oro:** la hora de documentación es innegociable. *Si no lo escribes, no lo sabes* — y de paso construyes el portfolio que presentarás al diplomado.

---

## Catálogo de prácticas por mes

### MES 1 — Prácticas de fundamentos (con Kali)

Tocar la teoría de la Unidad 1 para que deje de ser abstracta.

| Práctica | Qué se aprende |
|---|---|
| Escaneo de tu propia máquina (`nmap`) | Qué es la *superficie de ataque* |
| Tu escáner de puertos en Python (`socket`) | Cómo funciona por dentro una herramienta de recon |
| Hashing de contraseñas (`sha256sum`, efecto avalancha) | Por qué se guardan hashes y no contraseñas, qué es el *salt* |
| Cifrado simétrico vs asimétrico (César/XOR en Python, GPG) | Diferencia real entre confidencialidad e integridad |
| Mini análisis de riesgos ISO 27005 (en hoja de cálculo) | Traducir un activo a amenaza → vulnerabilidad → riesgo |

### MES 2 — Prácticas de defensa: rol SOC / DFIR

Montar la víctima Windows y aprender a *detectar*.

| Práctica | Qué se hace |
|---|---|
| Instalar Sysmon + SIEM (Wazuh) | Montar el "sistema de vigilancia" |
| Atacar y auto-detectarte | Lanzar escaneo/fuerza bruta desde Kali y **cazarlo en el SIEM** (práctica clave) |
| Triaje de alertas | Distinguir alerta real de falso positivo, como un analista L1 |
| Análisis de logs | Leer Windows Event Logs y hallar el rastro de un login sospechoso |
| Escribir informe de incidente (NIST 800-61) | Timeline, contención, lecciones aprendidas |
| Retos en CyberDefenders / LetsDefend | Casos reales de SOC servidos |

### MES 3 — Prácticas de laboratorio: montar el cyber range

Construir el entorno completo de ataque-defensa.

| Práctica | Qué se hace |
|---|---|
| Segmentar la red (host-only, VLAN) | Diseñar arquitectura segura |
| Configurar firewall (iptables/UFW) | Bloquear y permitir tráfico con criterio |
| Desplegar un IDS (Suricata) | Generar la **primera alerta de intrusión** atacándote |
| Hardening con CIS Benchmarks | Bastionar Windows y medir qué cambia |
| Añadir máquinas vulnerables (Metasploitable, DVWA) | Blancos legales para practicar |
| Diagramar la topología | Documentar el laboratorio como un profesional |

### MES 4 — Prácticas ofensivas: Pentesting y OSINT

Atacar de verdad (siempre en red aislada) recorriendo toda la metodología.

| Práctica | Qué se hace |
|---|---|
| OSINT de un dominio (theHarvester, Shodan, Google Dorks) | Recolectar información sin tocar el objetivo |
| Tu recolector OSINT en Python | Automatizar con la API de Shodan/VirusTotal |
| Enumeración con Nmap a fondo | Descubrir servicios y versiones vulnerables |
| Explotación (Metasploit contra Metasploitable) | Conseguir una shell |
| Vulnerabilidades web (SQLi, XSS en DVWA + PortSwigger) | Los OWASP Top 10 con las manos |
| Escalada de privilegios (Linux y Windows) | Pasar de usuario normal a administrador |
| Doble vista ataque/defensa | Atacar y ver el rastro en el SIEM del Mes 2 |
| Informe de pentesting (hallazgos + CVSS + remediación) | El entregable profesional |

> **El hilo que une todo:** primero entiendes (Mes 1), luego defiendes (Mes 2), montas el campo de pruebas (Mes 3) y atacas viendo las dos caras (Mes 4). El proyecto final es un mismo ataque contado desde el lado ofensivo y el defensivo.

---

## Qué necesitaremos

### Hardware (tu equipo)
- **Windows 10 Home** (el que tienes). Nota: Home no trae Hyper-V → se usa VirtualBox.
- **RAM:** 8 GB mínimo (1 VM a la vez) · 16 GB recomendado (varias VMs juntas)
- **Disco:** 60–80 GB libres para todas las VMs
- **Virtualización activada en BIOS** (`Intel VT-x` / `AMD SVM`) — comprobar en Administrador de tareas → Rendimiento → CPU → "Virtualización: Habilitada"

### Software base (host)
- **VirtualBox** + Extension Pack (`virtualbox.org`)
- **7-Zip** (para descomprimir las imágenes de VM)
- **HxD** (editor hexadecimal), **Wireshark** (análisis de tráfico)
- **Python** (ya instalado) para los scripts propios

### Máquinas virtuales (por mes)

| Mes | VMs necesarias |
|---|---|
| **1** | Kali Linux (imagen lista para VirtualBox) |
| **2** | + Windows 10 víctima (ISO oficial de Microsoft, 90 días) con Sysmon |
| **3** | + Metasploitable 2, DVWA / OWASP Juice Shop, (opcional) Suricata como sensor |
| **4** | Las anteriores; se atacan desde Kali |

### Herramientas por unidad (todas gratis salvo aviso)

- **U1 — Fundamentos/ISO:** nmap, GPG, sha256sum, hoja de cálculo para el análisis de riesgos
- **U2 — SOC/DFIR:** Sysmon, Wazuh (o ELK), CyberDefenders, LetsDefend
- **U3 — Laboratorio:** iptables/UFW, Suricata/Snort, CIS Benchmarks, Metasploitable, DVWA
- **U4 — Pentesting/OSINT:** Nmap, Metasploit, Burp Suite (Community), theHarvester, Shodan (cuenta gratuita), Maltego CE, PortSwigger Academy

### Cuentas online a crear (gratuitas)
- TryHackMe · PortSwigger Web Security Academy · CyberDefenders · Shodan · GitHub (para el portfolio)

### Reglas de seguridad del laboratorio (no negociables)
1. VMs siempre en red **"Solo anfitrión"** (host-only) al practicar ataques — nunca en puente.
2. **Snapshot limpio** de cada VM antes de cada práctica arriesgada.
3. Malware real (si algún día se usa) **solo** en VM aislada y desechable.
4. Ataques únicamente contra **tus propias máquinas** o entornos con autorización expresa.

---

## Retos opcionales de nivel avanzado (2 por unidad)

> **Cómo usarlos:** cada reto es **opcional** y solo se aborda si el contenido base del mes ya está dominado con holgura. No inviertas el orden — algunos retos dependen de otros. Si solo puedes con uno por mes, prioriza el que desbloquea el siguiente. Los retos de las Unidades 3 y 4 (Active Directory) piden **16 GB de RAM** cómodos; con 8 GB son posibles pero muy justos.

---

### UNIDAD 1 — Fundamentos + ISO/Criptografía

**Reto 1.A — Romper criptografía mal implementada**
- **Qué harás:** resolver retos de **CryptoHack** (secciones *Symmetric Ciphers* y *RSA*): ataque de **padding oracle**, **reutilización de nonce** en AES-CTR, y **RSA con exponente pequeño** (`e=3`).
- **Herramientas:** Python (librerías `pycryptodome`), CryptoHack (gratis, online).
- **Qué se quiere lograr:** pasar de "sé qué es un cifrado" a "sé por qué una implementación concreta es insegura y la exploto". Interiorizar el **principio de Kerckhoffs**: la seguridad está en la clave, no en el secreto del algoritmo.
- **Requisitos:** teoría de criptografía del Mes 1 completada.

**Reto 1.B — Ataque a hashes de contraseñas**
- **Qué harás:** en Kali, generar hashes de una lista de contraseñas (unos con salt, otros sin él) y crackearlos con **John the Ripper** y **hashcat** usando el diccionario `rockyou.txt`. Medir el tiempo con y sin salt.
- **Herramientas:** John the Ripper, hashcat, rockyou.txt (viene en Kali).
- **Qué se quiere lograr:** demostrar con datos por qué SHA-256 "a secas" es un error, por qué el **salt** rompe las rainbow tables y por qué existen bcrypt/argon2. Sale directo al portfolio como script + informe.
- **Requisitos:** Kali funcionando (Mes 1).

---

### UNIDAD 2 — Roles SOC / DFIR

**Reto 2.A — Detection engineering (crear tu propia detección)**
- **Qué harás:** escribir **reglas Sigma** propias que detecten un ataque específico (p. ej. ejecución de PowerShell ofuscado o fuerza bruta SSH), convertirlas al formato de tu SIEM y **validar que saltan** lanzando el ataque desde Kali.
- **Herramientas:** Sigma, `sigmac`/`sigma-cli`, Wazuh o ELK, Sysmon.
- **Qué se quiere lograr:** subir de analista L1 (consumir alertas) a **detection engineer** (crear alertas). Es la habilidad más valorada y peor cubierta en los aspirantes.
- **Requisitos:** SIEM del Mes 2 desplegado.

**Reto 2.B — Forense de memoria con malware**
- **Qué harás:** con **Volatility 3** analizar un volcado de RAM infectado: identificar el **proceso oculto**, su conexión **C2**, las **DLL inyectadas** y extraer el binario malicioso de la memoria.
- **Herramientas:** Volatility 3, volcados de práctica gratuitos (samples de la comunidad Volatility, retos de CyberDefenders).
- **Qué se quiere lograr:** dominar el análisis de *malware fileless* y de la evidencia más volátil (RFC 3227). Es trabajo de analista L2/L3 y núcleo de DFIR.
- **Requisitos:** base de DFIR del Mes 2.

---

### UNIDAD 3 — Laboratorio de ciberseguridad

**Reto 3.A — Montar un mini Active Directory vulnerable**
- **Qué harás:** añadir un **Windows Server como Controlador de Dominio** + 1–2 equipos unidos al dominio → tu propio entorno corporativo en miniatura. Alternativa lista para usar: desplegar **GOAD** (Game of Active Directory), un laboratorio AD deliberadamente vulnerable.
- **Herramientas:** Windows Server (evaluación 180 días), VirtualBox; o GOAD + Vagrant.
- **Qué se quiere lograr:** disponer del escenario donde ocurren el 90% de los ataques corporativos reales. Es el requisito para el reto estrella del Mes 4.
- **Requisitos:** laboratorio base del Mes 3; **16 GB de RAM recomendados**.

**Reto 3.B — Firewall perimetral + IPS en línea**
- **Qué harás:** desplegar **pfSense** como router/firewall segmentando una **DMZ**, con **Suricata en modo IPS en línea** (no solo detección: bloqueo activo). Probar reglas personalizadas y verificar que cortan un ataque real desde Kali.
- **Herramientas:** pfSense, Suricata, Kali.
- **Qué se quiere lograr:** pasar de "detecto" a "diseño arquitectura de red segura y bloqueo activamente". Cubre segmentación, DMZ y defensa en profundidad con las manos.
- **Requisitos:** laboratorio base del Mes 3.

---

### UNIDAD 4 — Pentesting y OSINT (Ethical Hacking)

**Reto 4.A — Cadena de ataque completa a Active Directory**
- **Qué harás:** sobre el AD del reto 3.A, ejecutar una cadena real: **AS-REP Roasting → Kerberoasting → Pass-the-Hash → movimiento lateral → Domain Admin**. Mapear rutas de ataque con **BloodHound** y, al terminar, **detectar toda la cadena desde tu SIEM** del Mes 2.
- **Herramientas:** BloodHound, Impacket, CrackMapExec, Rubeus, Mimikatz.
- **Qué se quiere lograr:** reproducir lo que hace un pentester profesional en un cliente real, y verlo desde ambos lados (ataque + detección). Es material de entrevista para un puesto real, no solo de admisión.
- **Requisitos:** reto 3.A (AD montado) **obligatorio**.

**Reto 4.B — Explotación web encadenada + intro a exploit development**
- **Qué harás:** dos vías, elige según te atraiga:
  - *Web:* en OWASP Juice Shop / DVWA, encadenar vulnerabilidades hasta RCE (p. ej. **IDOR → SSRF → deserialización insegura**), no fallos aislados.
  - *Binario (stretch máximo):* un **buffer overflow clásico de stack** en un binario vulnerable de laboratorio, controlando EIP y ejecutando una shell.
- **Herramientas:** Burp Suite, OWASP Juice Shop; o para binario: `gdb`+`pwndbg`, ROP Emporium, pwn.college.
- **Qué se quiere lograr:** entender que los ataques reales son **cadenas** de fallos, no un único exploit; y (vía binaria) tocar la teoría de memoria del Mes 1 en su forma explotable.
- **Requisitos:** OWASP Top 10 del Mes 4 completado.

---

## Checklist de entregables

- [ ] Mes 1 — Análisis de riesgos ISO 27005 + Declaración de Aplicabilidad
- [ ] Mes 2 — Informe de respuesta a incidente (NIST 800-61)
- [ ] Mes 3 — Documento de arquitectura del laboratorio
- [ ] Mes 4 — Doble informe: pentesting + respuesta a incidente
- [ ] Portfolio en GitHub con scripts en Python y writeups

### Retos avanzados opcionales

- [ ] 1.A — Romper criptografía mal implementada (CryptoHack)
- [ ] 1.B — Ataque a hashes de contraseñas (John/hashcat)
- [ ] 2.A — Detection engineering con reglas Sigma propias
- [ ] 2.B — Forense de memoria con Volatility 3
- [ ] 3.A — Montar mini Active Directory vulnerable (o GOAD)
- [ ] 3.B — Firewall perimetral pfSense + IPS Suricata en línea
- [ ] 4.A — Cadena de ataque completa a Active Directory
- [ ] 4.B — Explotación web encadenada / intro a exploit development

---

*Documento generado el 2026-08-11. Ajustable según el énfasis concreto de cada unidad del diplomado.*
