# Unidad 3 — Amenazas y ataques: malware, phishing e ingeniería social (23 oct – 21 nov 2026)

> Continuación de [Unidad 2](Unidad-2-SOC-y-DFIR.md). Índice completo en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Ritmo: 1 h/día · lunes a sábado · domingo descanso fijo.** Fechas verificadas contra el calendario real.
> Cada día trae un **laboratorio corto** (15–30 min) en la columna 🧪. Leyenda de iconos en [Mes-1, Parte 4](Unidad-1a-Fundamentos-e-ISO.md#cómo-leer-la-columna--laboratorio).
> Paralelo lun–vie: 2 h/día en HTB-Plan — [Fase 2](<../HTB-Plan/Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>) el 23 oct, y [Fase 3](<../HTB-Plan/Fase3_Cloud_Security_Fundamentos+Laboratorios_AWS_(26_oct–26_nov_2026).md>) desde el 26 oct hasta el cierre de esta unidad.
>
> Creado: **2026-08-25**.

---

## Objetivo de la unidad

Entender **cómo atacan de verdad**: qué es cada tipo de malware, cómo funciona el ransomware por dentro, y por qué la ingeniería social sigue siendo el vector nº1. Las unidades 1 y 2 dieron el marco (normas) y la detección (SOC); esta da el lado del atacante desde la teoría, sin necesidad de atacar nada real.

Al terminar tendrás **3 scripts de análisis** (hashes, cabeceras de correo, dominios) y un **flujo n8n de triaje antiphishing**, todos funcionando y en GitHub.

---

## Bloque A — Malware (23 oct – 31 oct, 8 días)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 52 | **Vie 23 oct** | Panorama de amenazas: actores (APT, crimen organizado, hacktivistas, insiders) y **Cyber Kill Chain** | 📊 **LAB-51 · Kill Chain de un caso real** — toma una brecha pública y ubica cada acción del atacante en las 7 fases | Lockheed Martin Cyber Kill Chain · ENISA Threat Landscape | Ver un ataque como una cadena que se puede cortar en cualquier eslabón |
| 53 | **Sáb 24 oct** | Malware: taxonomía — virus, gusano, troyano, rootkit, spyware, botnet, cryptominer | 📊 **LAB-52 · Tabla de comportamiento** — clasifica 8 familias por qué hacen (propagación, persistencia, objetivo), no por nombre | MITRE ATT&CK · glosario IBM/CrowdStrike | Distinguir malware por comportamiento, no por marca |
| — | *Dom 25 oct* | 🛌 Descanso | — | — | — |
| 54 | **Lun 26 oct** | **Ransomware**: cifrado, doble y triple extorsión, modelo RaaS | 📊 **LAB-53 · Anatomía de un RaaS** — diagrama del flujo de dinero y roles (afiliado, operador, broker de accesos) | CISA Ransomware Guide · caso real | Entender el negocio detrás, no solo la técnica |
| 55 | **Mar 27 oct** | Ransomware: prevención (regla **3-2-1**) y respuesta (¿pagar o no?) | 🐧 **LAB-54 · Backup 3-2-1 real** — script que hace backup de una carpeta en 3 copias, 2 medios, verifica el hash | CISA #StopRansomware · NIST SP 800-61 | Un backup que no se verifica no cuenta |
| 56 | **Mié 28 oct** | Indicadores de compromiso: hashes, y por qué VirusTotal | 🐍 **LAB-55 · `hash_ioc.py`** — consulta hashes sospechosos contra la API de VirusTotal y clasifica por nº de detecciones | VirusTotal API (free) · `requests` | Tu primera herramienta de triaje de IoC |
| 57 | **Jue 29 oct** | Análisis estático básico: `strings`, cabeceras PE, entropía | 🐍🐧 **LAB-56 · Triaje estático** — extrae strings y calcula entropía de un binario inocuo para detectar empaquetado | `pefile` · muestras inocuas | Sacar indicios de un binario sin ejecutarlo |
| 58 | **Vie 30 oct** | Análisis dinámico básico: qué observar en un sandbox (red, registro, procesos) | 🔧 **LAB-57 · Lectura de sandbox** — sube una muestra inocua a ANY.RUN y saca 3 conclusiones del informe | ANY.RUN (free tier) | Leer un informe de sandbox con criterio propio |
| 59 | **Sáb 31 oct** | Malware *fileless* y **LOLBins**: PowerShell, WMI, certutil | 🐧 **LAB-58 · Cazar un LOLBin** — ejecuta un LOLBin inocuo (certutil descargando un archivo) y detéctalo en los logs | LOLBAS Project · MITRE ATT&CK T1218 | Por qué el antivirus clásico no ve esto — conecta con EDR (Unidad 2) |
| — | *Dom 1 nov* | 🛌 Descanso | — | — | — |

---

## Bloque B — Ingeniería social y phishing (2–12 nov, 10 días)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 60 | **Lun 2 nov** | **Ingeniería social**: por qué funciona — urgencia, autoridad, prueba social, reciprocidad, miedo | 📊 **LAB-59 · Disección de un caso** — toma un phishing real de tu bandeja y marca qué palanca psicológica usa cada frase | INCIBE · glosario IBM | Reconocer el mecanismo, no memorizar tipos |
| 61 | **Mar 3 nov** | **Phishing**: tipos — masivo, *spear*, *whaling*, *smishing*, *vishing*, QR phishing | 📊 **LAB-60 · Matriz de phishing** — tabla que cruza tipo × canal × objetivo × señal de alerta | APWG Phishing Activity Trends Report | Saber qué distingue un dirigido de uno masivo |
| 62 | **Mié 4 nov** | Anatomía de un correo: cabeceras, **SPF, DKIM, DMARC** | 🐧 **LAB-61 · Leer cabeceras a mano** — descarga la cabecera cruda de un correo y verifica SPF/DKIM manualmente | RFC 7208 · DMARC.org | Decir si un remitente es legítimo leyendo la cabecera |
| 63 | **Jue 5 nov** | Automatizar el análisis de cabeceras | 🐍 **LAB-62 · `phish_headers.py`** — parsea cabeceras y puntúa el riesgo (SPF fail, dominio nuevo, reply-to distinto) | `email` (stdlib) | Automatizar lo que ayer hiciste a mano |
| 64 | **Vie 6 nov** | Cerrar el ciclo: la herramienta que avisa | 📧 **LAB-63 · Envío por Gmail** — configura SMTP con contraseña de aplicación y haz que `phish_headers.py` mande el reporte. Contraseña en `.env`, nunca en el código | `smtplib` · [guía Gmail](Overview-Teoria.md#cómo-enviar-por-gmail-se-configura-una-vez-en-la-unidad-3) | La herramienta no solo analiza: **notifica** |
| 65 | **Sáb 7 nov** | Otras técnicas: *pretexting*, *baiting*, *tailgating*, *quid pro quo* | 📊 **LAB-64 · Guion de pretexto** — escribe (para entender, no para usar) el guion que usaría un atacante para un pretexto telefónico | INCIBE · casos de red team | Entender que la ingeniería social no vive solo en el correo |
| — | *Dom 8 nov* | 🛌 Descanso | — | — | — |
| 66 | **Lun 9 nov** | **BEC** (Business Email Compromise) — el fraude más caro del mundo | 📊 **LAB-65 · Flujo de un BEC** — diagrama de las 5 etapas de un fraude del CEO, con el punto de detección de cada una | FBI IC3 Internet Crime Report | Por qué un ataque sin malware pierde más dinero que el ransomware |
| 67 | **Mar 10 nov** | Deepfakes e IA generativa en ingeniería social | 🔧 **LAB-66 · Prueba de voz clonada** — usa una herramienta pública de TTS para ver lo fácil que es, y define un control de verificación | ENISA (sección IA) · casos públicos | "Reconocer la voz del jefe" ya no es un control válido |
| 68 | **Mié 11 nov** | **Amenazas internas**: maliciosas vs negligentes, indicadores de comportamiento | 🐍 **LAB-67 · Detector de exfiltración** — script que marca descargas anómalas en un log (volumen, horario, destino) | CISA Insider Threat Mitigation Guide | El vector que ningún firewall detiene |
| 69 | **Jue 12 nov** | Dominios maliciosos: typosquatting, homoglyph, dominios recién registrados | 🐍 **LAB-68 · `domain_check.py`** — detecta typosquatting comparando contra una lista de dominios legítimos + WHOIS de antigüedad | `dnspython` · WHOIS | Detectar el dominio falso antes de que llegue el correo |

---

## Bloque C — Defensa, inteligencia y cierre (13–21 nov, 8 días)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 70 | **Vie 13 nov** | Concientización: cómo se diseña un programa antiphishing que **de verdad** funcione | 📊 **LAB-69 · Métricas de un programa** — define qué se mide (tasa de clic, tasa de reporte) y la meta trimestral | SANS Security Awareness · INCIBE | Por qué la formación anual obligatoria no reduce el riesgo |
| 71 | **Sáb 14 nov** | Simulación de phishing con **GoPhish** — montar una campaña de prueba | 🔧 **LAB-70 · Campaña GoPhish** — monta una campaña **solo contra tu propio correo** y mide el resultado | GoPhish (free) | Ver el ataque desde el lado del que lo lanza, legal y controlado |
| — | *Dom 15 nov* | 🛌 Descanso | — | — | — |
| 72 | **Lun 16 nov** | Automatizar el triaje: unir los scripts en un proceso | 🔁 **LAB-71 · Flujo n8n antiphishing** — correo sospechoso → `phish_headers.py` + `domain_check.py` → veredicto → alerta | n8n + tus scripts | Convertir dos scripts sueltos en un proceso real |
| 73 | **Mar 17 nov** | **Threat intelligence**: IoC feeds, MISP, OpenCTI | 🔧 **LAB-72 · Consumir un feed** — conecta a AlienVault OTX y trae los IoC de una campaña reciente | MISP Project · AlienVault OTX (free) | De dónde salen los indicadores que usa un SOC |
| 74 | **Mié 18 nov** | Vulnerabilidades explotadas: día cero, N-day, catálogo **KEV** de CISA | 🐍 **LAB-73 · Cruce con KEV** — script que cruza tu inventario de activos (Unidad 1) con el catálogo KEV de CISA | CISA Known Exploited Vulnerabilities | Priorizar parches por lo que se explota, no por CVSS solo |
| 75 | **Jue 19 nov** | Integración: mapa de amenazas de una pyme | 📊 **LAB-74 · Mapa de amenazas** — para cada activo del entregable de la Unidad 1, qué amenaza aplica y por qué vector | Todo lo de la unidad + ENISA | Conectar amenazas concretas con activos concretos |
| 76 | **Vie 20 nov** | 🎯 **Examen de Unidad 3** | — | Apuntes propios | Examen sin apuntes: malware, ransomware, phishing, ingeniería social, insiders |
| 77 | **Sáb 21 nov** | Cierre + portfolio | 📊 **LAB-75 · Portfolio Unidad 3** — sube los 3 scripts + el flujo n8n a GitHub con README | GitHub | **Cierre de la Unidad 3** |

---

## Registro de progreso

**Bloque A — Malware**
- [ ] Vie 23 oct — Panorama + Cyber Kill Chain · **LAB-51**
- [ ] Sáb 24 oct — Taxonomía de malware · **LAB-52**
- [ ] Lun 26 oct — Ransomware: cómo funciona · **LAB-53**
- [ ] Mar 27 oct — Ransomware: prevención · **LAB-54** backup 3-2-1
- [ ] Mié 28 oct — IoC + VirusTotal · **LAB-55** `hash_ioc.py`
- [ ] Jue 29 oct — Análisis estático · **LAB-56**
- [ ] Vie 30 oct — Análisis dinámico (sandbox) · **LAB-57**
- [ ] Sáb 31 oct — Fileless / LOLBins · **LAB-58**

**Bloque B — Ingeniería social y phishing**
- [ ] Lun 2 nov — Ingeniería social: por qué funciona · **LAB-59**
- [ ] Mar 3 nov — Tipos de phishing · **LAB-60**
- [ ] Mié 4 nov — SPF/DKIM/DMARC · **LAB-61**
- [ ] Jue 5 nov — `phish_headers.py` · **LAB-62**
- [ ] Vie 6 nov — 📧 Envío por Gmail · **LAB-63**
- [ ] Sáb 7 nov — Pretexting, baiting, tailgating · **LAB-64**
- [ ] Lun 9 nov — BEC · **LAB-65**
- [ ] Mar 10 nov — Deepfakes e IA · **LAB-66**
- [ ] Mié 11 nov — Amenazas internas · **LAB-67**
- [ ] Jue 12 nov — `domain_check.py` · **LAB-68**

**Bloque C — Defensa y cierre**
- [ ] Vie 13 nov — Programas de concientización · **LAB-69**
- [ ] Sáb 14 nov — GoPhish · **LAB-70**
- [ ] Lun 16 nov — 🔁 Flujo n8n antiphishing · **LAB-71**
- [ ] Mar 17 nov — Threat intelligence · **LAB-72**
- [ ] Mié 18 nov — Día cero / KEV · **LAB-73**
- [ ] Jue 19 nov — Mapa de amenazas · **LAB-74**
- [ ] Vie 20 nov — 🎯 **Examen de Unidad 3**
- [ ] Sáb 21 nov — Portfolio · **LAB-75** → **Unidad 3 completa**

---

## Nota legal

**GoPhish y los laboratorios de phishing se usan únicamente contra tu propio correo y tus propios dominios.** Lanzar una campaña contra terceros —incluidos compañeros de Tigo— sin autorización escrita de la organización es un delito, no una práctica. Si quieres hacerlo en Tigo, se pide por escrito al área de seguridad primero. Lo mismo aplica al LAB-66 (voz clonada): es para entender el riesgo, nunca para suplantar a nadie.

---

*Continúa en [Unidad-4-Proteccion-Datos-y-Endpoints.md](Unidad-4-Proteccion-Datos-y-Endpoints.md) — protección de datos, endpoints e identidad, desde el 23 de noviembre.*
