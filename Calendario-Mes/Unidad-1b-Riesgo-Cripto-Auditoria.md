# Unidad 1 — Parte 2: cierre de fundamentos e ISO (2 – 28 sep 2026)

> Continuación de [Unidad-1a-Fundamentos-e-ISO.md](Unidad-1a-Fundamentos-e-ISO.md) — ahí están el temario, el método, el catálogo de fuentes y la leyenda de iconos de laboratorio. Índice de las 4 unidades en [Overview-Teoria.md](Overview-Teoria.md).
>
> **Ritmo: 1 h/día · lunes a sábado · domingo descanso fijo.** Fechas verificadas contra el calendario real.
> Paralelo lun–vie: 2 h/día en HTB-Plan ([Fase 1](<../HTB-Plan/Fase1_Linux Fundamentos + DevSecOps-Intro-(25-ago–7-sep-2026).md>) y [Fase 2](<../HTB-Plan/Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>)).

---

## ⚠️ Nota sobre los laboratorios largos

Los días marcados con un script completo (`riesgo.py`, `hash_lab.py`, `crypto_lab.py`, `cve_watch.py`) no caben en 15 minutos. Se **empiezan** el día marcado y se terminan en los huecos siguientes. Si alguno se atasca, `riesgo.py` es el único imprescindible porque alimenta el entregable del día 26.

---

## Cierre del Anexo A + ISO 27005/27032 + criptografía (2–10 sep)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 8 | **Mié 2 sep** | Controles tecnológicos (tema 8, ~34 controles) → **Anexo A completo** | 📊 **LAB-08 · Mapeo control → herramienta** — mapea 10 controles del tema 8 a herramientas reales de tu stack (Prisma, GitHub Actions, Docker, Wazuh) | ISO27001security.com · CIS Controls v8 | Ver que ya implementas controles ISO sin saberlo |
| 9 | **Jue 3 sep** | ISO 27005: el proceso completo de gestión del riesgo | 🔁 **LAB-09 · Flujo 27005 en n8n** — modela las 8 fases del proceso como un workflow, con nodos que representen cada decisión | ISO27001security.com · NIST SP 800-30 §3 | Un proceso modelado se entiende mejor que uno leído |
| 10 | **Vie 4 sep** | ISO 27032 + panorama de marcos (ISO, NIST, CIS, ENS) | 🐍 **LAB-10 · Comparador de marcos** — JSON con los 4 marcos y script que genera la tabla comparativa en Markdown | ISO.org (resumen 27032) · CCN-STIC 800 | Saber cuál aplicar según contexto, no memorizar los cuatro |
| 11 | **Sáb 5 sep** | Riesgo cualitativo vs cuantitativo. **SLE, ARO, ALE**. Matrices de calor | 🐍 **LAB-11 · `riesgo.py`** — CSV de activos → cálculo de riesgo → heatmap con `pandas` + `matplotlib` | NIST SP 800-30 apéndices · MAGERIT Libro II | La herramienta que usarás en el entregable del día 26 |
| — | *Dom 6 sep* | 🛌 Descanso | — | — | — |
| 12 | **Lun 7 sep** | Hashing: efecto avalancha, colisiones, **salt**, bcrypt/argon2 | 🐍 **LAB-12 · `hash_lab.py`** — demuestra el efecto avalancha y compara tiempos de verificación SHA-256 vs bcrypt vs argon2 | Anderson cap. 5 · CryptoHack (*Hashes*) | Ver con datos por qué SHA-256 "a secas" es un error para contraseñas |
| 13 | **Mar 8 sep** | Cifrado simétrico vs asimétrico. AES, RSA, firma digital | 🐍🐧 **LAB-13 · `crypto_lab.py` + GPG** — César y XOR a mano, luego AES-GCM; en Kali genera par de claves GPG, cifra y firma un fichero | Anderson cap. 5 · Cloudflare (TLS/PKI) | Distinguir confidencialidad de integridad tocándolo, no leyéndolo |
| 14 | **Mié 9 sep** | Vulnerabilidades: **CVE, CWE, CVSS, NVD**, ciclo de vida de un parche | 🐍 **LAB-14 · `cve_watch.py`** — consulta la API de NVD por producto y filtra CVE con CVSS ≥ 7.0 | nvd.nist.gov · first.org/cvss | Base del flujo n8n de vigilancia que montarás en la Unidad 4 |
| 15 | **Jue 10 sep** | **Repaso** + ampliación de laboratorio | 🔧 **LAB-15 · VM víctima + primer escaneo** — monta Windows 10 (ISO oficial, 90 días) en red aislada, snapshot, y lanza `nmap -sV` desde Kali | Apuntes propios | El laboratorio que usarás toda la Unidad 2 |

---

## Aplicación práctica de controles (11–12 sep)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 16 | **Vie 11 sep** | Controles organizativos y de personas en un caso real | 📊 **LAB-16 · Política versionada** — redacta una política de 1 página (contraseñas o uso aceptable) y versiónala en Git con historial de cambios | INCIBE "Políticas de seguridad para la pyme" | Una política es un documento vivo con control de versiones, no un PDF muerto |
| 17 | **Sáb 12 sep** | Controles físicos y tecnológicos — preventivo / detectivo / correctivo | 🐍 **LAB-17 · Clasificador de controles** — script que lee tu CSV del Anexo A y clasifica cada control en las 3 categorías, marcando los ambiguos | CIS Controls v8 | ¿Un backup es preventivo o correctivo? El script te obliga a decidir con criterio |
| — | *Dom 13 sep* | 🛌 Descanso | — | — | — |

---

## Auditoría y certificación a fondo (14–18 sep, 5 días)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 18 | **Lun 14 sep** | Fases de certificación: auditoría fase 1 (documental) y fase 2 (implementación) | 🐍 **LAB-18 · Checklist de auditoría** — genera desde el CSV del Anexo A un checklist con columna "evidencia requerida" por control | Advisera (proceso de certificación) | Saber qué te van a pedir antes de que te lo pidan |
| 19 | **Mar 15 sep** | No conformidades: mayores vs menores, cómo se gestionan y cierran | 🐍 **LAB-19 · Clasificador de hallazgos** — script que aplica criterios (impacto, sistematicidad) y clasifica 5 hallazgos en mayor/menor | Advisera · informe de auditoría público | La diferencia mayor/menor decide si te certifican o no |
| 20 | **Mié 16 sep** | Ciclo de certificación de 3 años: seguimiento y recertificación | 🐍📊 **LAB-20 · Timeline de certificación** — genera el cronograma de 3 años con `matplotlib` marcando cada hito de auditoría | Advisera | Ver el compromiso real que asume una empresa al certificarse |
| 21 | **Jue 17 sep** | Auditoría interna: quién la hace, frecuencia, diferencia con la externa | 🔁 **LAB-21 · Plan de auditoría en n8n** — flujo que agenda auditorías internas por área y notifica al responsable con antelación | ISO27001security.com | Automatizar el control 9.2 (auditoría interna) del propio SGSI |
| 22 | **Vie 18 sep** | Leer un informe de auditoría real completo — ejercicio integrador | 🐍 **LAB-22 · Extractor de no conformidades** — parsea un informe público (PDF o texto) y extrae los hallazgos a una tabla estructurada | Informe de auditoría público | Convertir un informe narrativo en datos accionables |

---

## Documentación del SGSI y entregables (19–25 sep)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 23 | **Sáb 19 sep** | Documentación del SGSI: alcance, política, inventario de activos, **SoA** | 🐍 **LAB-23 · Validador de SoA** — plantilla SoA en CSV + script que falla si alguna exclusión no tiene justificación escrita | ISO27001security (plantilla SoA) | La exclusión sin justificar es la no conformidad más común en auditoría |
| — | *Dom 20 sep* | 🛌 Descanso | — | — | — |
| 24 | **Lun 21 sep** | 📦 **ENTREGABLE 1/4** — empresa ficticia + **10 activos** con valoración CID | 📊 **LAB-24 · Inventario de activos** — CSV: activo · tipo · propietario · valoración C/I/D (1–5) | MAGERIT Libro II (tipos de activo) | El inventario es el cimiento: sin él no hay análisis de riesgo posible |
| 25 | **Mar 22 sep** | 📦 **ENTREGABLE 2/4** — amenazas y vulnerabilidades por activo | 🐍 **LAB-25 · Catálogo de amenazas** — script que cruza tu inventario con el catálogo MAGERIT y sugiere amenazas aplicables por tipo de activo | MAGERIT Libro II · ENISA Threat Landscape | Automatizar el paso más tedioso del 27005 |
| 26 | **Mié 23 sep** | 📦 **ENTREGABLE 3/4** — probabilidad × impacto, matriz de riesgo y tratamiento | 🐍 **LAB-26 · Matriz de riesgo real** — corre `riesgo.py` (LAB-11) sobre tu inventario real y genera el heatmap del entregable | NIST SP 800-30 · tu `riesgo.py` | Aquí se ve si el script del día 11 sirvió de verdad |
| 27 | **Jue 24 sep** | 📦 **ENTREGABLE 4/4** — mini **Declaración de Aplicabilidad** | 🐍 **LAB-27 · SoA completado y validado** — rellena 15–20 controles y pásale el validador del LAB-23 hasta que no falle | Tu CSV del Anexo A | Cerrar el entregable con verificación automática, no a ojo |
| 28 | **Vie 25 sep** | **Caso Equifax (2017)** con lente ISO | 📊 **LAB-28 · Post-mortem de Equifax** — reconstruye el timeline del incidente e identifica qué control del Anexo A habría cortado la cadena | Cobertura pública del caso | El hilo que se cierra en la Unidad 4 con gestión de vulnerabilidades |

---

## Cierre de la Unidad 1 (26–28 sep)

| Día | Fecha | Módulo | 🧪 Laboratorio | Fuente | Objetivo |
|---|---|---|---|---|---|
| 29 | **Sáb 26 sep** | 🎯 **Examen final de Unidad 1** | 📊 **LAB-29 · Portfolio de la Unidad 1** — sube a GitHub el entregable + los 12 scripts con un README que explique qué control ISO ilustra cada uno | Apuntes propios · GitHub | Primera pieza real de portfolio del plan |
| — | *Dom 27 sep* | 🛌 Descanso | — | — | — |
| 30 | **Lun 28 sep** | 🛌 Buffer — repaso libre | — | — | **Cierre de la Unidad 1** |

---

## Registro de progreso

**Anexo A + ISO 27005/27032 + criptografía**
- [ ] Mié 2 sep — Controles tecnológicos · **LAB-08** Mapeo control → herramienta
- [ ] Jue 3 sep — ISO 27005 · **LAB-09** Flujo 27005 en n8n
- [ ] Vie 4 sep — ISO 27032 + marcos · **LAB-10** Comparador de marcos
- [ ] Sáb 5 sep — Riesgo cuantitativo · **LAB-11** `riesgo.py`
- [ ] Lun 7 sep — Hashing · **LAB-12** `hash_lab.py`
- [ ] Mar 8 sep — Cifrado · **LAB-13** `crypto_lab.py` + GPG
- [ ] Mié 9 sep — CVE/CVSS · **LAB-14** `cve_watch.py`
- [ ] Jue 10 sep — Repaso · **LAB-15** VM víctima + nmap

**Aplicación práctica**
- [ ] Vie 11 sep — Controles organizativos/personas · **LAB-16** Política versionada
- [ ] Sáb 12 sep — Controles físicos/tecnológicos · **LAB-17** Clasificador de controles

**Auditoría y certificación**
- [ ] Lun 14 sep — Fases de certificación · **LAB-18** Checklist de auditoría
- [ ] Mar 15 sep — No conformidades · **LAB-19** Clasificador de hallazgos
- [ ] Mié 16 sep — Ciclo de 3 años · **LAB-20** Timeline de certificación
- [ ] Jue 17 sep — Auditoría interna · **LAB-21** Plan de auditoría en n8n
- [ ] Vie 18 sep — Informe real · **LAB-22** Extractor de no conformidades

**Documentación y entregables**
- [ ] Sáb 19 sep — SoA · **LAB-23** Validador de SoA
- [ ] Lun 21 sep — 📦 Entregable 1/4 · **LAB-24** Inventario de activos
- [ ] Mar 22 sep — 📦 Entregable 2/4 · **LAB-25** Catálogo de amenazas
- [ ] Mié 23 sep — 📦 Entregable 3/4 · **LAB-26** Matriz de riesgo real
- [ ] Jue 24 sep — 📦 Entregable 4/4 · **LAB-27** SoA validado
- [ ] Vie 25 sep — Caso Equifax · **LAB-28** Post-mortem

**Cierre**
- [ ] Sáb 26 sep — 🎯 **Examen de Unidad 1** · **LAB-29** Portfolio en GitHub
- [ ] Lun 28 sep — 🛌 Buffer → **Unidad 1 completa**

---

## Nota sobre los temas ya estudiados

Antes del calendario se cubrió, a partir del glosario de IBM: **huella digital**, **protección vs. seguridad de datos**, **ILM/DLM** y **RGPD**. Dónde se reenganchan:

| Tema | Dónde |
|---|---|
| Huella digital activa/pasiva | Unidad 3 — reconocimiento previo a un ataque de ingeniería social |
| Protección vs. seguridad de datos | Unidad 4 — clasificación y protección de datos |
| ILM / DLM | Unidad 4 — ciclo de vida del dato, retención y borrado seguro |
| RGPD | Unidad 4, día 85 — RGPD, ley boliviana y DPIA |

---

*Continúa en [Unidad-2-SOC-y-DFIR.md](Unidad-2-SOC-y-DFIR.md) — Unidad 2: SOC y DFIR, desde el 29 de septiembre.*
