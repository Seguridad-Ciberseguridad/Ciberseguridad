# Fase 2 — Bloque A: Linux Profundo + Herramientas de Análisis (24 sep – en curso)

> Parte de [Fase 2 Overview](<Fase2_Overview.md>).
> Ritmo: 1–2 h/día · **Sábados y domingos descanso fijo**.
> Prioridad máxima: dominar Linux y las herramientas de análisis antes de pasar a DevSecOps.

---

## Objetivo del bloque

Profundizar Linux hasta el nivel que exige un rol de seguridad real y dominar las herramientas de análisis de red y forense más usadas en la industria. Al cerrar este bloque puedes auditar un sistema Linux, capturar y analizar tráfico de red, detectar anomalías y hacer forense básico — todo desde la terminal.

---

## Calendario

### Linux profundo (24 sep – 7 oct, 10 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 11 | **Jue 24 sep** | Linux hardening I: deshabilitar servicios innecesarios, firewall con ufw | TryHackMe: Linux Server Hardening (free) — primera mitad | Reducir la superficie de ataque de un servidor Linux |
| 12 | **Vie 25 sep** | Linux hardening II: iptables, reglas de firewall, persistencia | TryHackMe: Linux Server Hardening — segunda mitad + laboratorio propio con iptables | Escribir y persistir reglas de firewall desde cero |
| — | *Sáb 26 sep* | 🛌 Descanso | — | — |
| — | *Dom 27 sep* | 🛌 Descanso | — | — |
| 13 | **Lun 28 sep** | Linux: análisis de logs I — grep/awk/sed para detectar intentos de login fallidos | Laboratorio propio: parsear `/var/log/auth.log` en Kali | Leer evidencia de un ataque directamente desde los logs |
| 14 | **Mar 29 sep** | Linux: análisis de logs II — scripting de seguridad con `audit_linux.sh` | Escribir `audit_linux.sh`: detecta puertos abiertos, usuarios con sudo, servicios activos | Automatizar una auditoría básica de seguridad con bash |
| 15 | **Mié 30 sep** | Linux: permisos especiales I — SUID, SGID, sticky bit | TryHackMe: Linux PrivEsc (free) — primeras salas | Entender cómo un atacante escala privilegios |
| 16 | **Jue 1 oct** | Linux: permisos especiales II — PATH hijacking, crontab inseguro, variables de entorno | TryHackMe: Linux PrivEsc — continuación | Identificar y explotar vectores de escalada comunes |
| 17 | **Vie 2 oct** | Linux: procesos sospechosos — ps, lsof, netstat, /proc | Laboratorio propio: lanzar proceso en background y detectarlo con ps/lsof | Detectar anomalías en el sistema sin herramientas externas |
| — | *Sáb 3 oct* | 🛌 Descanso | — | — |
| — | *Dom 4 oct* | 🛌 Descanso | — | — |
| 18 | **Lun 5 oct** | Linux: cifrado — GPG, openssl, LUKS básico | Laboratorio propio: cifrar/descifrar archivos con GPG y openssl | Aplicar confidencialidad a nivel de sistema de archivos |
| 19 | **Mar 6 oct** | Linux: SSH hardening — deshabilitar root, cambiar puerto, fail2ban | Laboratorio propio: configurar `sshd_config` + instalar y probar fail2ban | Endurecer el servicio más expuesto de cualquier servidor |
| 20 | **Mié 7 oct** | Linux: gestión de paquetes y actualizaciones de seguridad | OverTheWire: Natas niveles 0–3 + apt/yum en Kali | Entender por qué los parches son el control más efectivo |

---

### Docker básico (8–9 oct, 2 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 21 | **Jue 8 oct** | Docker I: imágenes, contenedores, comandos básicos — run, exec, ps, stop, rm | Laboratorio propio: correr, inspeccionar y destruir contenedores en Kali | Entender qué es un contenedor antes de hablar de seguridad en contenedores |
| 22 | **Vie 9 oct** | Docker II: volúmenes, redes, docker-compose básico | Laboratorio propio: levantar una app multi-contenedor con docker-compose | Base para los labs de DevSecOps con contenedores |

---

### Nmap (12–14 oct, 3 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| — | *Sáb 10 oct* | 🛌 Descanso | — | — |
| — | *Dom 11 oct* | 🛌 Descanso | — | — |
| 23 | **Lun 12 oct** | Nmap I: tipos de escaneo — SYN, TCP connect, UDP, ping sweep | Nmap Book cap. 1–3 (nmap.org/book, free) + escanear la red local | Entender qué información revela cada tipo de escaneo |
| 24 | **Mar 13 oct** | Nmap II: detección de servicios, versiones y OS fingerprinting | Nmap Book cap. 4–5 + laboratorio: escanear una VM vulnerable (Metasploitable) | Identificar qué corre en cada puerto y qué versión |
| 25 | **Mié 14 oct** | Nmap III: scripts NSE — detección de vulnerabilidades conocidas | Nmap Book cap. 9 + laboratorio: correr scripts vuln y safe contra la VM | Usar Nmap como herramienta de auditoría, no solo de descubrimiento |

---

### Wireshark (15–17 oct, 3 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 26 | **Jue 15 oct** | Wireshark I: interfaz, captura en vivo, filtros de visualización, protocolos básicos (TCP, UDP, HTTP, DNS) | Wireshark docs (wireshark.org/docs) + capturar tráfico propio en Kali | Navegar una captura y encontrar lo que buscas sin perderte |
| 27 | **Vie 16 oct** | Wireshark II: análisis de TLS, seguir streams TCP/HTTP, exportar objetos | Laboratorio: capturar tráfico HTTP de WebGoat y extraer credenciales en claro | Entender qué expone el tráfico no cifrado y qué oculta TLS |
| — | *Sáb 17 oct* | 🛌 Descanso | — | — |
| — | *Dom 18 oct* | 🛌 Descanso | — | — |
| 28 | **Lun 19 oct** | Wireshark III: detectar escaneos Nmap, fuerza bruta SSH y tráfico anómalo en capturas reales | Capturas pcap de maltrail-samples o pcapng-test-captures (GitHub, free) | Reconocer patrones de ataque en tráfico de red real |

---

### tcpdump (20–21 oct, 2 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 29 | **Mar 20 oct** | tcpdump I: captura desde terminal, filtros BPF básicos — host, port, proto | Laboratorio propio: capturar tráfico SSH y HTTP con tcpdump en Kali | Capturar tráfico sin interfaz gráfica — habilidad clave en servidores remotos |
| 30 | **Mié 21 oct** | tcpdump II: filtros BPF avanzados, exportar a pcap, abrir en Wireshark | Laboratorio: capturar un ataque de fuerza bruta con tcpdump y analizarlo en Wireshark | Combinar tcpdump y Wireshark en un flujo de análisis real |

---

### Zeek (22–23 oct, 2 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 31 | **Jue 22 oct** | Zeek I: qué es, diferencia con Wireshark, logs que genera (conn.log, dns.log, http.log) | Zeek docs (docs.zeek.org, free) + TryHackMe: sala Zeek (free) | Entender por qué Zeek es la herramienta de análisis de red que usan los SOC |
| 32 | **Vie 23 oct** | Zeek II: analizar una captura pcap con Zeek, correlacionar logs, detectar anomalías | Laboratorio: pasar una captura con tráfico malicioso por Zeek y leer los logs | Extraer inteligencia de red de una captura sin revisar paquete a paquete |

---

### Análisis forense básico (26–29 oct, 4 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| — | *Sáb 24 oct* | 🛌 Descanso | — | — |
| — | *Dom 25 oct* | 🛌 Descanso | — | — |
| 33 | **Lun 26 oct** | Forense I: timeline de sistema de archivos — timestamps, mactime, istat | SleuthKit (sleuthkit.org, free) + laboratorio: analizar una imagen de disco de ejemplo | Reconstruir qué pasó en un sistema a partir de los metadatos del sistema de archivos |
| 34 | **Mar 27 oct** | Forense II: recuperación de archivos borrados con Autopsy | Autopsy (sleuthkit.org/autopsy, free) + imagen de disco con archivos borrados | Recuperar evidencia que el atacante intentó eliminar |
| 35 | **Mié 28 oct** | Forense III: análisis de memoria con Volatility I — procesos, conexiones, DLLs | Volatility 3 (volatilityfoundation.org, free) + imagen de memoria de ejemplo | Extraer evidencia de la RAM — lo que no aparece en el disco |
| 36 | **Jue 29 oct** | Forense IV: Volatility II — detectar inyección de código, malfind, cmdline | Continuar con la imagen de memoria del día anterior | Identificar malware en memoria sin ejecutarlo |

---

### Repaso y mini-auditoría (30 oct, 1 día)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 37 | **Vie 30 oct** | Repaso Bloque A: mini-auditoría completa — Nmap + Wireshark + `audit_linux.sh` + checklist CIS | VM Kali + Metasploitable + script propio + CIS Benchmarks Linux | Consolidar todo el bloque en una auditoría documentada real |

---

## Registro de progreso

**Linux profundo**
- [ ] Jue 24 sep — Linux hardening I · ufw
- [ ] Vie 25 sep — Linux hardening II · iptables
- [ ] Lun 28 sep — Análisis de logs I · auth.log
- [ ] Mar 29 sep — Análisis de logs II · audit_linux.sh
- [ ] Mié 30 sep — Permisos especiales I · SUID/SGID · THM PrivEsc
- [ ] Jue 1 oct — Permisos especiales II · PATH hijacking
- [ ] Vie 2 oct — Procesos sospechosos · ps/lsof/netstat
- [ ] Lun 5 oct — Cifrado · GPG/openssl
- [ ] Mar 6 oct — SSH hardening + fail2ban
- [ ] Mié 7 oct — Gestión de paquetes · Natas 0–3

**Docker básico**
- [ ] Jue 8 oct — Docker I · imágenes y contenedores
- [ ] Vie 9 oct — Docker II · volúmenes, redes, docker-compose

**Nmap**
- [ ] Lun 12 oct — Nmap I · tipos de escaneo
- [ ] Mar 13 oct — Nmap II · detección de servicios y OS
- [ ] Mié 14 oct — Nmap III · scripts NSE

**Wireshark**
- [ ] Jue 15 oct — Wireshark I · interfaz, filtros, protocolos básicos
- [ ] Vie 16 oct — Wireshark II · TLS, streams, exportar objetos
- [ ] Lun 19 oct — Wireshark III · detectar escaneos y ataques en capturas reales

**tcpdump**
- [ ] Mar 20 oct — tcpdump I · captura y filtros BPF básicos
- [ ] Mié 21 oct — tcpdump II · filtros avanzados + exportar a Wireshark

**Zeek**
- [ ] Jue 22 oct — Zeek I · logs y diferencia con Wireshark
- [ ] Vie 23 oct — Zeek II · analizar pcap y detectar anomalías

**Forense básico**
- [ ] Lun 26 oct — Forense I · timeline con SleuthKit
- [ ] Mar 27 oct — Forense II · recuperación de archivos con Autopsy
- [ ] Mié 28 oct — Forense III · Volatility I · procesos y conexiones
- [ ] Jue 29 oct — Forense IV · Volatility II · malfind e inyección de código

**Repaso**
- [ ] Vie 30 oct — Mini-auditoría completa Bloque A

---

*Continúa en [Bloque B1 — Web Security](<Fase2_BloqueB1_Web_Security.md>).*
