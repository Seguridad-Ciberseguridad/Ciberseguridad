# Fase 4 — Cloud Security Especialización + Certificaciones (27 nov 2026 – 19 feb 2027)

> Continuación de [Fase 3](<Fase3_Cloud_Security_Fundamentos+Laboratorios_AWS_(26_oct–26_nov_2026).md>).
> Ritmo: 2 h/día · **Sábados y domingos descanso fijo**.
> Paralelo: 1 h/día en [Unidad-4-Proteccion-Datos-y-Endpoints.md](../Calendario-Mes/Unidad-4-Proteccion-Datos-y-Endpoints.md) hasta el 23 dic (última unidad de la pista de teoría); a partir de enero la teoría queda cerrada y las 2 h de esta fase son el total diario.
> Meta: **AWS Cloud Practitioner (8 ene 2027)** + **CompTIA Security+ (5 feb 2027)**.
>
> Fechas verificadas contra el calendario real 2026–2027 (corregidas el 2026-08-25 — ambos exámenes caían en sábado en la versión anterior; ahora caen en día hábil).
>
> **Desplazada 10 días hábiles el 2026-08-26** por la ampliación del Bloque B de la [Fase 2](<Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>). El contenido no cambia, pero el desplazamiento **mejora la colocación del examen de AWS**: ver la nota siguiente.

---

## Nota sobre el desplazamiento del examen AWS Cloud Practitioner

En la versión anterior el examen caía el **10 dic**, lo que obligaba a estudiar contenido nuevo del Bloque A y preparar el examen en la misma quincena, con la pausa de fin de año inmediatamente después.

Con el desplazamiento, la pausa de fin de año actúa de separador natural:

1. **Bloque A cierra el mié 16 dic** — todo el contenido nuevo termina antes de las fiestas.
2. **Jue 17 dic**: día de consolidación del dominio de seguridad, justo antes de parar.
3. **18 dic – 1 ene**: pausa completa, sin material nuevo.
4. **4–7 ene**: sprint de preparación (2 simulacros + 2 repasos).
5. **Vie 8 ene: examen.**

Se llega al examen descansado y con la preparación concentrada en los cuatro días previos, en vez de diluida entre contenido nuevo.

---

## Objetivo de la fase

Especializarse en Cloud Security con profundidad real: arquitectura segura en AWS, detección y respuesta en cloud, cumplimiento y gobernanza. Preparar y presentar las dos certificaciones más reconocidas para el perfil Cloud Security en LatAm.

---

## Bloque A — Cloud Security arquitectura y defensa (27 nov – 16 dic, 14 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 69 | **Vie 27 nov** | AWS Security Hub: centralizar findings de GuardDuty, Inspector y Macie | Laboratorio AWS Free Tier: activar Security Hub y revisar el dashboard | Tener una vista única de seguridad de toda la cuenta — como un SIEM para cloud |
| — | *Sáb 28 nov* | 🛌 Descanso | — | — |
| — | *Dom 29 nov* | 🛌 Descanso | — | — |
| 70 | **Lun 30 nov** | AWS Inspector: escaneo de vulnerabilidades en EC2 y contenedores | Laboratorio AWS Free Tier: activar Inspector v2 en una instancia EC2 | Detectar CVEs en infraestructura cloud de forma automática |
| 71 | **Mar 1 dic** | AWS WAF: reglas gestionadas, reglas propias, protección contra OWASP Top 10 | Laboratorio AWS Free Tier: configurar WAF con reglas OWASP en un ALB | Proteger aplicaciones web en cloud contra los ataques que ya explotaste a mano en la Fase 2 |
| 72 | **Mié 2 dic** | AWS Shield: diferencia entre Standard y Advanced, protección DDoS | AWS Documentation: Shield + caso real de ataque DDoS mitigado | Entender qué protección DDoS viene incluida y cuándo se necesita más |
| 73 | **Jue 3 dic** | Arquitectura segura en AWS: Well-Architected Framework — pilar de seguridad | AWS Well-Architected Tool (free, console.aws.amazon.com) | Diseñar arquitecturas cloud siguiendo el estándar de AWS para seguridad |
| 74 | **Vie 4 dic** | AWS Config: reglas de cumplimiento, detectar configuraciones que derivan del estándar | Laboratorio AWS Free Tier: activar AWS Config con reglas de seguridad básicas | Cumplimiento continuo automatizado — detectar cuando algo cambia a inseguro |
| — | *Sáb 5 dic* | 🛌 Descanso | — | — |
| — | *Dom 6 dic* | 🛌 Descanso | — | — |
| 75 | **Lun 7 dic** | Incident Response en AWS: runbooks, aislamiento de instancias, preservación de evidencia | AWS Documentation: Security Incident Response Guide (free PDF) | Saber cómo responder a un incidente en cloud siguiendo el proceso correcto |
| 76 | **Mar 8 dic** | Forense básico en AWS: snapshots de EBS, análisis de CloudTrail post-incidente | Laboratorio propio: simular un incidente y reconstruir el timeline desde CloudTrail | Aplicar DFIR en cloud — el mismo proceso del SOC básico pero en infraestructura AWS |
| 77 | **Mié 9 dic** | Cumplimiento en cloud: CIS AWS Foundations Benchmark — los controles más importantes | CIS AWS Foundations Benchmark (free, cisecurity.org) + Prowler para verificar | Auditar una cuenta AWS contra el estándar de seguridad más usado en la industria |
| 78 | **Jue 10 dic** | Laboratorio integrador: arquitectura segura en AWS — VPC + IAM + CloudTrail + GuardDuty + WAF | Laboratorio propio AWS Free Tier: desplegar y documentar la arquitectura | Tener una arquitectura de referencia segura documentada para el portfolio |
| 79 | **Vie 11 dic** | DevSecOps en cloud: integrar Trivy + Semgrep en un pipeline que despliega a AWS | Laboratorio propio: GitHub Actions → build → scan → deploy a Lambda o S3 | Cerrar el ciclo DevSecOps completo con destino cloud real |
| — | *Sáb 12 dic* | 🛌 Descanso | — | — |
| — | *Dom 13 dic* | 🛌 Descanso | — | — |
| 80 | **Lun 14 dic** | Contenedores seguros en AWS: ECS/ECR — escaneo de imágenes, task roles, Secrets Manager | Laboratorio AWS Free Tier: subir imagen a ECR y activar escaneo automático | Seguridad de contenedores en producción cloud — diferente a Docker local |
| 81 | **Mar 15 dic** | Serverless security: Lambda — permisos mínimos, variables de entorno vs Secrets Manager, logging | Laboratorio AWS Free Tier: función Lambda con rol mínimo y logs en CloudWatch | Seguridad en arquitecturas serverless — el modelo de amenazas cambia sin servidor |
| 82 | **Mié 16 dic** | Repaso Bloque A: mini-auditoría de la cuenta AWS Free Tier con Prowler + Security Hub | Prowler + Security Hub + checklist CIS AWS | Medir el estado real de seguridad de todo lo configurado en estas semanas |

---

## Bloque B — Preparación y examen AWS Cloud Practitioner (17 dic – 15 ene, 11 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 83 | **Jue 17 dic** | Consolidación del dominio de seguridad Cloud Practitioner — IAM, Shield, WAF, KMS, Inspector | AWS Skill Builder (free) + notas propias | Dejar cerrado el dominio más importante del examen antes de parar |
| 🎄 | *18 dic – 1 ene* | **Pausa de fin de año** | — | — |
| 84 | **Lun 4 ene** | Simulacro 1 — 65 preguntas cronometradas | ExamTopics (free) o AWS Official Practice Questions | Identificar dominios débiles con tiempo real de examen |
| 85 | **Mar 5 ene** | Repaso de preguntas falladas del simulacro 1 | AWS Skill Builder + documentación AWS | Cerrar los gaps detectados en el simulacro |
| 86 | **Mié 6 ene** | Simulacro 2 — 65 preguntas cronometradas | ExamTopics (free) — set diferente al simulacro 1 | Confirmar mejora y estabilizar el nivel |
| 87 | **Jue 7 ene** | Repaso final ligero — solo los temas con más errores en ambos simulacros | Notas propias | Llegar al examen con confianza, no saturado |
| 88 | **Vie 8 ene** | 🎯 **EXAMEN AWS Cloud Practitioner** (CLF-C02) | Pearson VUE o centro autorizado | Obtener la primera certificación cloud del plan |
| — | *Sáb 9 ene* | 🛌 Descanso | — | — |
| — | *Dom 10 ene* | 🛌 Descanso | — | — |
| 89 | **Lun 11 ene** | Post-examen: revisar resultado, identificar áreas a profundizar para Security Specialty | Resultado del examen + mapa de dominios de AWS Security Specialty | Planificar la siguiente certificación con base en el resultado real |
| 90 | **Mar 12 ene** | AWS Security Specialty: overview del examen — dominios, peso, tipo de preguntas | AWS Certification: Security Specialty (SCS-C02) exam guide (free) | Entender qué exige la certificación de seguridad más avanzada de AWS |
| 91 | **Mié 13 ene** | Security Specialty dominio 1: Threat Detection and Incident Response (18%) | AWS Documentation: GuardDuty + Security Hub + Detective | El dominio con más peso práctico — ya tienes base de las fases anteriores |
| 92 | **Jue 14 ene** | Security Specialty dominio 2: Security Logging and Monitoring (20%) | AWS Documentation: CloudTrail + CloudWatch + Athena para análisis de logs | El dominio más pesado del examen — CloudTrail + análisis de logs a escala |
| 93 | **Vie 15 ene** | Security Specialty dominio 3: Infrastructure Security (20%) | AWS Documentation: VPC + WAF + Shield + Network Firewall | Seguridad de red en cloud — retoma VPN/IPsec y segmentación de la Fase 2 |

---

## 🎄 Pausa de fin de año (18 dic 2026 – 1 ene 2027)

Sin contenido nuevo. Once días hábiles de pausa completa para no arrastrar el plan durante las fiestas. Si en algún momento hay ganas de tocar algo, que sea repaso libre o laboratorios sueltos — nunca material nuevo.

Con el calendario desplazado, la pausa cae ahora **entre el cierre del Bloque A y el sprint de examen**, que es el mejor lugar posible: se descansa con el contenido ya cerrado y se vuelve directo a simulacros.

---

## Bloque C — Security Specialty + CompTIA Security+ (18 ene – 19 feb 2027, 25 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 94 | **Lun 18 ene** | Security Specialty dominio 4: Identity and Access Management (16%) | AWS Documentation: IAM avanzado + SCP + Permission Boundaries | IAM avanzado — el dominio que más diferencia a un cloud security engineer |
| 95 | **Mar 19 ene** | Security Specialty dominio 5: Data Protection (18%) | AWS Documentation: KMS + Macie + S3 encryption + Secrets Manager | Protección de datos en cloud — cifrado, clasificación y gestión de secretos |
| 96 | **Mié 20 ene** | Security Specialty dominio 6: Management and Security Governance (8%) | AWS Documentation: Organizations + Control Tower + Config + Trusted Advisor | Gobernanza a escala — cómo se gestiona seguridad en cuentas múltiples |
| 97 | **Jue 21 ene** | Simulacro Security Specialty — 65 preguntas cronometradas | TutorialsDojo (free tier) o ExamTopics | Medir el nivel real en el examen más difícil del plan |
| 98 | **Vie 22 ene** | Repaso de preguntas falladas del simulacro | Documentación AWS + notas propias | Cerrar gaps antes de decidir fecha de examen |
| — | *Sáb 23 ene* | 🛌 Descanso | — | — |
| — | *Dom 24 ene* | 🛌 Descanso | — | — |
| 99 | **Lun 25 ene** | CompTIA Security+: dominio 1 — Threats, Attacks and Vulnerabilities (24%) | Professor Messer Security+ (free, professormesser.com) — sección 1 | El dominio más pesado — ya tienes base sólida de los meses anteriores |
| 100 | **Mar 26 ene** | CompTIA Security+: dominio 2 — Architecture and Design (21%) | Professor Messer — sección 2 | Arquitectura segura — conecta directo con lo aprendido en AWS |
| 101 | **Mié 27 ene** | CompTIA Security+: dominio 3 — Implementation (25%) | Professor Messer — sección 3 | El dominio más práctico — protocolos, PKI, cifrado, autenticación, **VPN e IPsec** (Fase 2 día 30) |
| 102 | **Jue 28 ene** | CompTIA Security+: dominio 4 — Operations and Incident Response (16%) | Professor Messer — sección 4 | Respuesta a incidentes — ya tienes base del SOC básico y del bloque AWS |
| 103 | **Vie 29 ene** | CompTIA Security+: dominio 5 — Governance, Risk and Compliance (14%) | Professor Messer — sección 5 | GRC — conecta con ISO 27001/27005 del diplomado |
| — | *Sáb 30 ene* | 🛌 Descanso | — | — |
| — | *Dom 31 ene* | 🛌 Descanso | — | — |
| 104 | **Lun 1 feb** | Simulacro Security+ 1 — 90 preguntas cronometradas (90 min) | ExamCompass (free, examcompass.com) o Professor Messer practice exams | Medir el nivel real con tiempo de examen |
| 105 | **Mar 2 feb** | Repaso de preguntas falladas del simulacro 1 | Professor Messer + notas propias | Cerrar gaps detectados |
| 106 | **Mié 3 feb** | Simulacro Security+ 2 — 90 preguntas cronometradas | ExamCompass — set diferente | Confirmar mejora |
| 107 | **Jue 4 feb** | Repaso final Security+ — solo los temas con más errores | Notas propias | Llegar al examen con confianza |
| 108 | **Vie 5 feb** | 🎯 **EXAMEN CompTIA Security+** (SY0-701) | Pearson VUE o centro autorizado | Obtener la certificación de seguridad más reconocida en LatAm |
| — | *Sáb 6 feb* | 🛌 Descanso | — | — |
| — | *Dom 7 feb* | 🛌 Descanso | — | — |
| 109 | **Lun 8 feb** | Post-examen Security+: revisar resultado + planificar AWS Security Specialty | Resultado + exam guide SCS-C02 | Decidir fecha del siguiente examen con base en el resultado real |
| 110 | **Mar 9 feb** | Laboratorio integrador final: arquitectura cloud segura + pipeline DevSecOps + informe de hallazgos | Todo lo del plan: AWS Free Tier + GitHub Actions + Prowler + CloudTrail | Tener un proyecto de portfolio completo que demuestre todo el plan |
| 111 | **Mié 10 feb** | Documentar el proyecto de portfolio en GitHub — README profesional con arquitectura, herramientas y hallazgos | GitHub + diagrama de arquitectura (draw.io, free) | El portfolio es la evidencia tangible del plan para postular a roles |
| 112 | **Jue 11 feb** | Revisar ofertas de trabajo Cloud Security / DevSecOps en LatAm — mapear qué piden vs qué tienes | LinkedIn + portales locales | Entender el gap real entre el plan y el mercado laboral |
| 113 | **Vie 12 feb** | Preparar CV técnico orientado a Cloud Security — certificaciones, proyectos, herramientas | Plantilla ATS-friendly | Tener un CV listo para postular al terminar el plan |
| — | *Sáb 13 feb* | 🛌 Descanso | — | — |
| — | *Dom 14 feb* | 🛌 Descanso | — | — |
| 114 | **Lun 15 feb** | Simulacro final AWS Security Specialty — 65 preguntas | TutorialsDojo o ExamTopics | Medir el nivel antes de decidir fecha del examen |
| 115 | **Mar 16 feb** | Repaso de preguntas falladas | Documentación AWS + notas propias | Cerrar los últimos gaps |
| 116 | **Mié 17 feb** | Repaso general del plan completo — qué se aprendió, qué falta, próximos pasos | Notas propias de los ~6 meses | Cierre consciente del plan — saber exactamente dónde estás |
| 117 | **Jue 18 feb** | Buffer libre — repasar lo que se siente más débil | A criterio propio | Preparación final personalizada |
| 118 | **Vie 19 feb** | 🏁 **Cierre del plan** — portfolio publicado, CV listo, fecha de Security Specialty agendada | GitHub público + LinkedIn actualizado | **Plan completado** |

---

## Registro de progreso — Bloque A (nov–dic 2026)

- [ ] Vie 27 nov — Security Hub
- [ ] Lun 30 nov — Inspector v2
- [ ] Mar 1 dic — WAF + reglas OWASP
- [ ] Mié 2 dic — Shield
- [ ] Jue 3 dic — Well-Architected Framework: seguridad
- [ ] Vie 4 dic — AWS Config
- [ ] Lun 7 dic — Incident Response en AWS
- [ ] Mar 8 dic — Forense básico en AWS
- [ ] Mié 9 dic — CIS AWS Foundations Benchmark
- [ ] Jue 10 dic — Arquitectura completa segura
- [ ] Vie 11 dic — DevSecOps pipeline → AWS
- [ ] Lun 14 dic — ECS/ECR contenedores seguros
- [ ] Mar 15 dic — Lambda serverless security
- [ ] Mié 16 dic — Mini-auditoría Prowler + Security Hub → **contenido cerrado antes de la pausa**

## Registro de progreso — Bloque B (dic 2026 – ene 2027)

- [ ] Jue 17 dic — Consolidación dominio seguridad Cloud Practitioner
- [ ] 🎄 18 dic – 1 ene — Pausa de fin de año
- [ ] Lun 4 ene — Simulacro 1 Cloud Practitioner
- [ ] Mar 5 ene — Repaso preguntas falladas
- [ ] Mié 6 ene — Simulacro 2 Cloud Practitioner
- [ ] Jue 7 ene — Repaso final ligero
- [ ] Vie 8 ene — 🎯 **EXAMEN AWS Cloud Practitioner**
- [ ] Lun 11 ene — Post-examen + plan Security Specialty
- [ ] Mar 12 ene — Security Specialty overview
- [ ] Mié 13 ene — SCS dominio 1: Threat Detection
- [ ] Jue 14 ene — SCS dominio 2: Logging and Monitoring
- [ ] Vie 15 ene — SCS dominio 3: Infrastructure Security

## Registro de progreso — Bloque C (ene–feb 2027)

- [ ] Lun 18 ene — SCS dominio 4: IAM avanzado
- [ ] Mar 19 ene — SCS dominio 5: Data Protection
- [ ] Mié 20 ene — SCS dominio 6: Governance
- [ ] Jue 21 ene — Simulacro Security Specialty
- [ ] Vie 22 ene — Repaso preguntas falladas
- [ ] Lun 25 ene — Security+ dominio 1
- [ ] Mar 26 ene — Security+ dominio 2
- [ ] Mié 27 ene — Security+ dominio 3
- [ ] Jue 28 ene — Security+ dominio 4
- [ ] Vie 29 ene — Security+ dominio 5
- [ ] Lun 1 feb — Simulacro Security+ 1
- [ ] Mar 2 feb — Repaso preguntas falladas
- [ ] Mié 3 feb — Simulacro Security+ 2
- [ ] Jue 4 feb — Repaso final Security+
- [ ] Vie 5 feb — 🎯 **EXAMEN CompTIA Security+**
- [ ] Lun 8 feb — Post-examen + plan Security Specialty
- [ ] Mar 9 feb — Laboratorio integrador final
- [ ] Mié 10 feb — Portfolio en GitHub
- [ ] Jue 11 feb — Revisar ofertas de trabajo
- [ ] Vie 12 feb — CV técnico listo
- [ ] Lun 15 feb — Simulacro final Security Specialty
- [ ] Mar 16 feb — Repaso preguntas falladas
- [ ] Mié 17 feb — Repaso general del plan
- [ ] Jue 18 feb — Buffer libre
- [ ] Vie 19 feb — 🏁 **Plan completado**

---

*Fin del plan. Siguiente paso: presentar AWS Security Specialty (SCS-C02) — fecha a definir según resultado de los simulacros de febrero.*
