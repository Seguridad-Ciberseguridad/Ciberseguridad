# Fase 3 — Cloud Security Fundamentos + Laboratorios AWS (11 nov – 16 dic 2026)

> Continuación de [Fase 2](<Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>).
> Ritmo: 2 h/día · **Sábados y domingos descanso fijo**.
> Paralelo: 1 h/día en [Unidad-3-Amenazas-y-Ataques.md](../Calendario-Mes/Unidad-3-Amenazas-y-Ataques.md) hasta el 7 dic, y en [Unidad-4-Proteccion-Datos-y-Endpoints.md](../Calendario-Mes/Unidad-4-Proteccion-Datos-y-Endpoints.md) desde el 8 dic.
>
> Fechas corregidas el 2026-09-14.

---

## Objetivo de la fase

Entender cómo funciona la seguridad en AWS desde cero: modelo de responsabilidad compartida, IAM, redes, logging y detección. Practicar en laboratorios reales gratuitos. Al cerrar esta fase tienes la base para la certificación AWS Cloud Practitioner y estás listo para la especialización.

---

## Bloque A — Fundamentos Cloud y AWS (11–25 nov, 10 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 45 | **Mié 11 nov** | Modelo de responsabilidad compartida AWS — qué protege AWS y qué protege el cliente | AWS Documentation: Shared Responsibility Model (free, docs.aws.amazon.com) | Entender el límite exacto de responsabilidad — el error más común en cloud |
| 46 | **Jue 12 nov** | IAM: usuarios, grupos, roles, políticas — principio de mínimo privilegio en AWS | AWS Free Tier: crear usuarios IAM con políticas restrictivas en consola | Aplicar mínimo privilegio en cloud — la vulnerabilidad más explotada en AWS |
| 47 | **Vie 13 nov** | IAM: políticas inline vs managed, condiciones, deny explícito | Laboratorio AWS Free Tier: escribir una política IAM JSON desde cero | Leer y escribir políticas IAM sin depender de la consola visual |
| — | *Sáb 14 nov* | 🛌 Descanso | — | — |
| — | *Dom 15 nov* | 🛌 Descanso | — | — |
| 48 | **Lun 16 nov** | IAM: roles para servicios — EC2 instance profile, Lambda execution role | Laboratorio AWS Free Tier: asignar un rol a una instancia EC2 | Entender cómo los servicios AWS se autentican entre sí sin credenciales hardcodeadas |
| 49 | **Mar 17 nov** | AWS Networking: VPC, subnets públicas/privadas, security groups, NACLs | Laboratorio AWS Free Tier: crear una VPC con subnet pública y privada | Diseñar una red cloud segura |
| 50 | **Mié 18 nov** | AWS S3: permisos de bucket, Block Public Access, bucket policies, ACLs | Laboratorio AWS Free Tier: crear un bucket con política restrictiva y verificar acceso | S3 mal configurado es la causa más común de filtraciones de datos en cloud |
| 51 | **Jue 19 nov** | AWS CloudTrail: qué registra, cómo activarlo, estructura de un evento | Laboratorio AWS Free Tier: activar CloudTrail y revisar los primeros eventos generados | Sin CloudTrail no hay visibilidad — es el audit log de AWS |
| 52 | **Vie 20 nov** | AWS CloudWatch: métricas, logs, alarmas — detectar actividad anómala | Laboratorio AWS Free Tier: crear una alarma que dispare si hay 3 logins fallidos | Monitoreo activo en cloud |
| — | *Sáb 21 nov* | 🛌 Descanso | — | — |
| — | *Dom 22 nov* | 🛌 Descanso | — | — |
| 53 | **Lun 23 nov** | AWS GuardDuty: qué detecta, cómo activarlo, tipos de findings | Laboratorio AWS Free Tier: activar GuardDuty (30 días gratis) y revisar findings | Detección de amenazas gestionada |
| 54 | **Mar 24 nov** | AWS KMS: cifrado en reposo, claves gestionadas vs propias, envelope encryption | AWS Documentation: KMS concepts + laboratorio: cifrar un objeto S3 con KMS | Confidencialidad en cloud |
| 55 | **Mié 25 nov** | Enumeración de IAM desde la perspectiva del atacante | Laboratorio propio AWS Free Tier: enumerar permisos con AWS CLI | Ver AWS desde el lado del atacante para saber qué proteger |

---

## Bloque B — Seguridad ofensiva en AWS con laboratorios gratuitos (26 nov – 9 dic, 9 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 56 | **Jue 26 nov** | CloudGoat: instalar y desplegar el primer escenario vulnerable | CloudGoat (github.com/RhinoSecurityLabs/cloudgoat, free) — escenario `iam_privesc_by_rollback` | Practicar escalada de privilegios IAM en un entorno diseñado para ello |
| 57 | **Vie 27 nov** | CloudGoat: escenario `cloud_breach_s3` — bucket S3 expuesto + credenciales filtradas | CloudGoat — escenario `cloud_breach_s3` | Entender cómo una mala configuración de S3 lleva a compromiso completo |
| — | *Sáb 28 nov* | 🛌 Descanso | — | — |
| — | *Dom 29 nov* | 🛌 Descanso | — | — |
| 58 | **Lun 30 nov** | Pacu: instalación y módulos de enumeración de IAM | Pacu (github.com/RhinoSecurityLabs/pacu, free) | Usar el framework de post-explotación AWS más usado en pentests reales |
| 59 | **Mar 1 dic** | Pacu: módulos de escalada de privilegios | Pacu — módulos `iam__privesc_scan` y `iam__enum_permissions` | Entender qué automatiza Pacu y qué sigue requiriendo criterio manual |
| 60 | **Mié 2 dic** | Prowler: auditoría de seguridad de la cuenta AWS Free Tier completa | Prowler (github.com/prowler-cloud/prowler, free) — correr contra tu cuenta | Ver el estado real de seguridad de tu cuenta |
| 61 | **Jue 3 dic** | TryHackMe: AWS rooms gratuitas | TryHackMe (free tier) — sala de AWS disponible | Reforzar conceptos con laboratorios guiados adicionales |
| 62 | **Vie 4 dic** | Detectar en CloudTrail los ataques que hiciste con CloudGoat y Pacu | Laboratorio propio: cruzar los logs de CloudTrail con las acciones de CloudGoat | Cerrar el ciclo ofensivo/defensivo |
| — | *Sáb 5 dic* | 🛌 Descanso | — | — |
| — | *Dom 6 dic* | 🛌 Descanso | — | — |
| 63 | **Lun 7 dic** | Escribir un informe de hallazgos cloud — formato profesional con severidad y remediación | Plantilla propia basada en CVSS + AWS Security Hub findings format | Documentar hallazgos como lo haría un cloud security engineer |

---

## Bloque C — Preparación AWS Cloud Practitioner (8–16 dic, 5 días)

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 64 | **Mar 8 dic** | Repaso dominio 1 Cloud Practitioner: conceptos cloud, modelos IaaS/PaaS/SaaS, regiones y AZs | AWS Skill Builder: Cloud Practitioner Essentials (free, skillbuilder.aws) | Cubrir el dominio de conceptos generales del examen |
| 65 | **Mié 9 dic** | Repaso dominio 2: seguridad y cumplimiento — IAM, Shield, WAF, Inspector | AWS Skill Builder: módulo de seguridad | Cubrir el dominio de seguridad del examen |
| 66 | **Jue 10 dic** | Repaso dominio 3: tecnología — servicios core (EC2, S3, RDS, Lambda, VPC) | AWS Skill Builder: módulo de tecnología | Conocer los servicios que aparecen en el examen |
| 67 | **Vie 11 dic** | Repaso dominio 4: facturación y soporte — modelos de precios, Free Tier, Cost Explorer | AWS Skill Builder: módulo de facturación | Completar los 4 dominios del examen |
| — | *Sáb 12 dic* | 🛌 Descanso | — | — |
| — | *Dom 13 dic* | 🛌 Descanso | — | — |
| 68 | **Lun 14 dic** | Simulacro completo Cloud Practitioner — 65 preguntas en 90 minutos | ExamTopics (free, examtopics.com) o AWS Official Practice Exam | Medir el nivel real antes de decidir fecha de examen |

---

## Registro de progreso

**Bloque A — Fundamentos Cloud y AWS**
- [ ] Mié 11 nov — Responsabilidad compartida AWS
- [ ] Jue 12 nov — IAM: usuarios, grupos, roles
- [ ] Vie 13 nov — IAM: políticas JSON
- [ ] Lun 16 nov — IAM: roles para servicios
- [ ] Mar 17 nov — VPC y networking seguro
- [ ] Mié 18 nov — S3: permisos y Block Public Access
- [ ] Jue 19 nov — CloudTrail activado
- [ ] Vie 20 nov — CloudWatch alarmas
- [ ] Lun 23 nov — GuardDuty activado
- [ ] Mar 24 nov — KMS y cifrado en reposo
- [ ] Mié 25 nov — Enumeración IAM ofensiva

**Bloque B — Ofensiva AWS**
- [ ] Jue 26 nov — CloudGoat: `iam_privesc_by_rollback`
- [ ] Vie 27 nov — CloudGoat: `cloud_breach_s3`
- [ ] Lun 30 nov — Pacu: enumeración
- [ ] Mar 1 dic — Pacu: escalada de privilegios
- [ ] Mié 2 dic — Prowler: auditoría completa
- [ ] Jue 3 dic — TryHackMe AWS room
- [ ] Vie 4 dic — Detectar ataques en CloudTrail
- [ ] Lun 7 dic — Informe de hallazgos cloud

**Bloque C — Preparación Cloud Practitioner**
- [ ] Mar 8 dic — Dominio 1: conceptos cloud
- [ ] Mié 9 dic — Dominio 2: seguridad y cumplimiento
- [ ] Jue 10 dic — Dominio 3: tecnología
- [ ] Vie 11 dic — Dominio 4: facturación
- [ ] Lun 14 dic — Simulacro completo 65 preguntas

---

*Continúa en [Fase 4](<Fase4_Cloud_Security_Especialización+Certificaciones_(27_nov_2026–19_feb_2027).md>) — Cloud Security especialización + certificaciones.*
