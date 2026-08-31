# Plan HTB + Práctica — Overview general

> Replanteado el **2026-08-25**. Enfoque: **Linux · DevSecOps · Cloud Security**.
> Ritmo: **2 h/día** este plan + **1 h/día** [Calendario-Mes](../Calendario-Mes/) en paralelo = 3 h/día total.
> **Sábados y domingos: descanso fijo siempre.**
> Objetivo final: conocimientos sólidos de ciberseguridad con especialización en Cloud Security + certificaciones reconocidas.
>
> **Fechas verificadas contra el calendario real 2026–2027** (corregidas el 2026-08-25).

---

## Estructura del plan

| Fase | Período | Días | Enfoque | Archivo |
|---|---|---|---|---|
| **Fase 1** | 25 ago – 7 sep 2026 | 10 | Linux fundamentos + DevSecOps intro | [Fase 1](<Fase1_Linux Fundamentos + DevSecOps-Intro-(25-ago–7-sep-2026).md>) |
| **Fase 2** | 8 sep – 23 oct 2026 | 34 | Linux profundo + DevSecOps profundo (20 días) + SOC básico (4 días) | [Fase 2](<Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>) |
| **Fase 3** | 26 oct – 26 nov 2026 | 24 | Cloud Security fundamentos + laboratorios AWS | [Fase 3](<Fase3_Cloud_Security_Fundamentos+Laboratorios_AWS_(26_oct–26_nov_2026).md>) |
| **Fase 4** | 27 nov 2026 – 19 feb 2027 | 50 | Cloud Security especialización + certificaciones | [Fase 4](<Fase4_Cloud_Security_Especialización+Certificaciones_(27_nov_2026–19_feb_2027).md>) |

**Total: 118 días de contenido**, solo días hábiles, con pausa de fin de año del 18 dic al 1 ene.

> **Ampliación del 2026-08-26.** El Bloque B de la Fase 2 (DevSecOps profundo) pasó de 10 a 20 días para cubrir el temario SDLC de capacitación de Millicom, que tenía cuatro huecos reales: OWASP Top 10 con explotación manual, OWASP Mobile Top 10, redes (VPN/IPsec) y privacidad para desarrolladores, más el modelado de amenazas completo. Las Fases 3 y 4 se desplazaron 10 días hábiles sin cambiar de contenido. El plan pasa de 108 a 118 días y cierra el **19 de febrero de 2027** en vez del 5 de febrero.

---

## Fuentes y laboratorios gratuitos por fase

| Fase | Plataformas |
|---|---|
| **Linux** | OverTheWire: Bandit · OverTheWire: Natas · TryHackMe Linux Fundamentals / PrivEsc / Server Hardening (free) · CIS Benchmarks |
| **DevSecOps** | OWASP DevSecOps Guideline · Semgrep · Trivy · Checkov · OWASP Dependency-Check · OWASP ZAP · WebGoat · HashiCorp Vault · OPA · OWASP Threat Dragon · GitHub Actions · gitleaks |
| **SOC básico** | TryHackMe SOC Level 1 (free) · LetsDefend (free) · CyberDefenders (free) · MITRE ATT&CK |
| **Cloud Security** | AWS Free Tier · CloudGoat · Pacu · Prowler · TryHackMe AWS rooms (free) · AWS Skill Builder (free) · AWS Well-Architected Tool |
| **Certificaciones** | AWS Skill Builder · Professor Messer (free) · ExamCompass (free) · ExamTopics (free) · TutorialsDojo (free tier) |

Todo gratuito. Sin cubos de HTB Academy ni créditos de pago.

---

## Certificaciones objetivo (en orden cronológico)

| # | Certificación | Fecha de examen | Por qué |
|---|---|---|---|
| 1 | **AWS Cloud Practitioner** (CLF-C02) | **8 ene 2027** | Base obligatoria antes de la certificación de seguridad AWS; examen accesible y buena primera victoria. Cae justo después de la pausa de fin de año, con 4 días de simulacros previos |
| 2 | **CompTIA Security+** (SY0-701) | **5 feb 2027** | La más reconocida en LatAm para roles junior; cubre todo el temario del plan |
| 3 | **AWS Security Specialty** (SCS-C02) | Post-plan (abr–may 2027) | La certificación de seguridad cloud más reconocida; se prepara dentro del plan pero se rinde después |

---

## Reglas del plan

1. **Sábados y domingos: descanso fijo, sin excepciones.**
2. 2 h este plan + 1 h Calendario-Mes = 3 h/día. Si un día solo hay 1 h, va al Calendario-Mes.
3. Un día perdido no se recupera acumulando — sáltalo y sigue.
4. Todo laboratorio se documenta en GitHub con README que explique qué concepto aplica.
5. Las prácticas de este plan deben conectarse con el temario del día en Calendario-Mes cuando sea posible.
6. La pausa de fin de año (18 dic – 1 ene) es parte del plan, no un retraso.

---

## Relación con los otros planes del repositorio

| Documento | Qué aporta |
|---|---|
| [Objetivo-General.md](../../Objetivo-General.md) | El *por qué* estratégico de toda la ruta |
| [Calendario-Mes/](../Calendario-Mes/) | Teoría del diplomado (ISO, riesgo, SOC/DFIR) — 1 h/día en paralelo |
| [Seguridad_de_Sistemas/devsecops-plan-3-meses.md](../../Seguridad_de_Sistemas/devsecops-plan-3-meses.md) | DevSecOps aplicado al proyecto real de trabajo — complementa la Fase 2 |

---

*Creado el 2026-08-25 — reemplazo completo del plan HTB anterior. Fechas corregidas el mismo día tras verificarlas contra el calendario real.*
