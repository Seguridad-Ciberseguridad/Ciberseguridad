# Fase 3 — Cloud Security Fundamentos + Laboratorios AWS (26 oct – 26 nov 2026)

> Continuación de [Fase 2](<Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>).
> Ritmo: 2 h/día · **Sábados y domingos descanso fijo**.
> Paralelo: 1 h/día en [Unidad-3-Amenazas-y-Ataques.md](../Calendario-Mes/Unidad-3-Amenazas-y-Ataques.md) hasta el 21 nov, y en [Unidad-4-Proteccion-Datos-y-Endpoints.md](../Calendario-Mes/Unidad-4-Proteccion-Datos-y-Endpoints.md) desde el 23 nov.
>
> Fechas verificadas contra el calendario real 2026 (corregidas el 2026-08-25).
>
> **Desplazada 10 días hábiles el 2026-08-26** por la ampliación del Bloque B de la [Fase 2](<Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>). El contenido no cambia: solo las fechas y la numeración de días (antes 35–58, ahora 45–68).

---

## Objetivo de la fase

Entender cómo funciona la seguridad en AWS desde cero: modelo de responsabilidad compartida, IAM, redes, logging y detección. Practicar en laboratorios reales gratuitos. Al cerrar esta fase tienes la base para la certificación AWS Cloud Practitioner y estás listo para la especialización.

---

## Bloque A — Fundamentos Cloud y AWS (26 oct – 6 nov, 10 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 45 | **Lun 26 oct** | Modelo de responsabilidad compartida AWS — qué protege AWS y qué protege el cliente | AWS Documentation: Shared Responsibility Model (free, docs.aws.amazon.com) | Entender el límite exacto de responsabilidad — el error más común en cloud |
| 46 | **Mar 27 oct** | IAM: usuarios, grupos, roles, políticas — principio de mínimo privilegio en AWS | AWS Free Tier: crear usuarios IAM con políticas restrictivas en consola | Aplicar mínimo privilegio en cloud — la vulnerabilidad más explotada en AWS |
| 47 | **Mié 28 oct** | IAM: políticas inline vs managed, condiciones, deny explícito | Laboratorio AWS Free Tier: escribir una política IAM JSON desde cero | Leer y escribir políticas IAM sin depender de la consola visual |
| 48 | **Jue 29 oct** | IAM: roles para servicios — EC2 instance profile, Lambda execution role | Laboratorio AWS Free Tier: asignar un rol a una instancia EC2 | Entender cómo los servicios AWS se autentican entre sí sin credenciales hardcodeadas |
| 49 | **Vie 30 oct** | AWS Networking: VPC, subnets públicas/privadas, security groups, NACLs | Laboratorio AWS Free Tier: crear una VPC con subnet pública y privada | Diseñar una red cloud segura — retoma los días 29–30 de la Fase 2 |
| — | *Sáb 31 oct* | 🛌 Descanso | — | — |
| — | *Dom 1 nov* | 🛌 Descanso | — | — |
| 50 | **Lun 2 nov** | AWS S3: permisos de bucket, Block Public Access, bucket policies, ACLs | Laboratorio AWS Free Tier: crear un bucket con política restrictiva y verificar acceso | S3 mal configurado es la causa más común de filtraciones de datos en cloud |
| 51 | **Mar 3 nov** | AWS CloudTrail: qué registra, cómo activarlo, estructura de un evento | Laboratorio AWS Free Tier: activar CloudTrail y revisar los primeros eventos generados | Sin CloudTrail no hay visibilidad — es el audit log de AWS |
| 52 | **Mié 4 nov** | AWS CloudWatch: métricas, logs, alarmas — detectar actividad anómala | Laboratorio AWS Free Tier: crear una alarma que dispare si hay 3 logins fallidos | Monitoreo activo en cloud — equivalente al SIEM para eventos de infraestructura |
| 53 | **Jue 5 nov** | AWS GuardDuty: qué detecta, cómo activarlo, tipos de findings | Laboratorio AWS Free Tier: activar GuardDuty (30 días gratis) y revisar findings | Detección de amenazas gestionada — entender qué detecta y qué se le escapa |
| 54 | **Vie 6 nov** | AWS KMS: cifrado en reposo, claves gestionadas vs propias, envelope encryption | AWS Documentation: KMS concepts + laboratorio: cifrar un objeto S3 con KMS | Confidencialidad en cloud — cómo AWS implementa cifrado a escala |
| — | *Sáb 7 nov* | 🛌 Descanso | — | — |
| — | *Dom 8 nov* | 🛌 Descanso | — | — |

---

## Bloque B — Seguridad ofensiva en AWS con laboratorios gratuitos (9–19 nov, 9 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 55 | **Lun 9 nov** | Enumeración de IAM desde la perspectiva del atacante — qué expone una cuenta mal configurada | Laboratorio propio AWS Free Tier: enumerar permisos con AWS CLI (`aws iam list-users`, `get-policy`) | Ver AWS desde el lado del atacante para saber qué proteger |
| 56 | **Mar 10 nov** | CloudGoat: instalar y desplegar el primer escenario vulnerable | CloudGoat (github.com/RhinoSecurityLabs/cloudgoat, free) — escenario `iam_privesc_by_rollback` | Practicar escalada de privilegios IAM en un entorno diseñado para ello |
| 57 | **Mié 11 nov** | CloudGoat: escenario `cloud_breach_s3` — bucket S3 expuesto + credenciales filtradas | CloudGoat — escenario `cloud_breach_s3` | Entender cómo una mala configuración de S3 lleva a compromiso completo |
| 58 | **Jue 12 nov** | Pacu: instalación y módulos de enumeración de IAM | Pacu (github.com/RhinoSecurityLabs/pacu, free) | Usar el framework de post-explotación AWS más usado en pentests reales |
| 59 | **Vie 13 nov** | Pacu: módulos de escalada de privilegios — comparar con lo hecho manualmente | Pacu — módulos `iam__privesc_scan` y `iam__enum_permissions` | Entender qué automatiza Pacu y qué sigue requiriendo criterio manual |
| — | *Sáb 14 nov* | 🛌 Descanso | — | — |
| — | *Dom 15 nov* | 🛌 Descanso | — | — |
| 60 | **Lun 16 nov** | Prowler: auditoría de seguridad de la cuenta AWS Free Tier completa | Prowler (github.com/prowler-cloud/prowler, free) — correr contra tu cuenta | Ver el estado real de seguridad de tu cuenta con los mismos checks que usan los auditores |
| 61 | **Mar 17 nov** | TryHackMe: AWS rooms gratuitas — "AWS S3 Basics" o "Cloud Security Fundamentals" | TryHackMe (free tier) — sala de AWS disponible | Reforzar conceptos con laboratorios guiados adicionales |
| 62 | **Mié 18 nov** | Detectar en CloudTrail los ataques que hiciste con CloudGoat y Pacu | Laboratorio propio: cruzar los logs de CloudTrail con las acciones de CloudGoat | Cerrar el ciclo ofensivo/defensivo — ver el ataque desde los dos lados |
| 63 | **Jue 19 nov** | Escribir un informe de hallazgos cloud — formato profesional con severidad y remediación | Plantilla propia basada en CVSS + AWS Security Hub findings format | Documentar hallazgos como lo haría un cloud security engineer en un engagement real |

---

## Bloque C — Preparación AWS Cloud Practitioner (20–26 nov, 5 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 64 | **Vie 20 nov** | Repaso dominio 1 Cloud Practitioner: conceptos cloud, modelos IaaS/PaaS/SaaS, regiones y AZs | AWS Skill Builder: Cloud Practitioner Essentials (free, skillbuilder.aws) | Cubrir el dominio de conceptos generales del examen |
| — | *Sáb 21 nov* | 🛌 Descanso | — | — |
| — | *Dom 22 nov* | 🛌 Descanso | — | — |
| 65 | **Lun 23 nov** | Repaso dominio 2: seguridad y cumplimiento — IAM, Shield, WAF, Inspector | AWS Skill Builder: módulo de seguridad | Cubrir el dominio de seguridad del examen — el más relevante para este plan |
| 66 | **Mar 24 nov** | Repaso dominio 3: tecnología — servicios core (EC2, S3, RDS, Lambda, VPC) | AWS Skill Builder: módulo de tecnología | Conocer los servicios que aparecen en el examen y en cualquier arquitectura real |
| 67 | **Mié 25 nov** | Repaso dominio 4: facturación y soporte — modelos de precios, Free Tier, Cost Explorer | AWS Skill Builder: módulo de facturación | Completar los 4 dominios del examen |
| 68 | **Jue 26 nov** | Simulacro completo Cloud Practitioner — 65 preguntas en 90 minutos | ExamTopics (free, examtopics.com) o AWS Official Practice Exam (free con cuenta) | Medir el nivel real antes de decidir fecha de examen |

---

## Registro de progreso

**Bloque A — Fundamentos Cloud y AWS**
- [ ] Lun 26 oct — Responsabilidad compartida AWS
- [ ] Mar 27 oct — IAM: usuarios, grupos, roles
- [ ] Mié 28 oct — IAM: políticas JSON
- [ ] Jue 29 oct — IAM: roles para servicios
- [ ] Vie 30 oct — VPC y networking seguro
- [ ] Lun 2 nov — S3: permisos y Block Public Access
- [ ] Mar 3 nov — CloudTrail activado
- [ ] Mié 4 nov — CloudWatch alarmas
- [ ] Jue 5 nov — GuardDuty activado
- [ ] Vie 6 nov — KMS y cifrado en reposo

**Bloque B — Ofensiva AWS**
- [ ] Lun 9 nov — Enumeración IAM ofensiva
- [ ] Mar 10 nov — CloudGoat: `iam_privesc_by_rollback`
- [ ] Mié 11 nov — CloudGoat: `cloud_breach_s3`
- [ ] Jue 12 nov — Pacu: enumeración
- [ ] Vie 13 nov — Pacu: escalada de privilegios
- [ ] Lun 16 nov — Prowler: auditoría completa
- [ ] Mar 17 nov — TryHackMe AWS room
- [ ] Mié 18 nov — Detectar ataques en CloudTrail
- [ ] Jue 19 nov — Informe de hallazgos cloud

**Bloque C — Preparación Cloud Practitioner**
- [ ] Vie 20 nov — Dominio 1: conceptos cloud
- [ ] Lun 23 nov — Dominio 2: seguridad y cumplimiento
- [ ] Mar 24 nov — Dominio 3: tecnología
- [ ] Mié 25 nov — Dominio 4: facturación
- [ ] Jue 26 nov — Simulacro completo 65 preguntas

---

*Continúa en [Fase 4](<Fase4_Cloud_Security_Especialización+Certificaciones_(27_nov_2026–19_feb_2027).md>) — Cloud Security especialización + certificaciones.*
