# Fase 1 — Linux Fundamentos + DevSecOps Intro (25 ago – 7 sep 2026)

> Parte del plan en [HTB-Plan-Overview.md](HTB-Plan-Overview.md).
> Ritmo: 2 h/día · **Sábados y domingos descanso fijo**.
> Paralelo: 1 h/día en [Unidad-1a-Fundamentos-e-ISO.md](../Calendario-Mes/Unidad-1a-Fundamentos-e-ISO.md).
>
> Fechas verificadas contra el calendario real 2026 (corregidas el 2026-08-25).

---

## Objetivo de la fase

Dominar la línea de comandos Linux al nivel que exige cualquier rol de seguridad, e introducir DevSecOps con herramientas reales integradas en un pipeline CI/CD. Al cerrar esta fase puedes moverte con soltura en una terminal Linux y entiendes cómo la seguridad se integra en el ciclo de desarrollo.

---

## Calendario

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 1 | **Mar 25 ago** | Linux: navegación, sistema de archivos, permisos básicos | OverTheWire: Bandit niveles 0–5 | Entender la jerarquía de directorios Linux y permisos rwx |
| 2 | **Mié 26 ago** | Linux: usuarios, grupos, sudo, gestión de permisos avanzada | OverTheWire: Bandit niveles 6–10 | Saber qué puede hacer cada usuario y por qué el mínimo privilegio empieza aquí |
| 3 | **Jue 27 ago** | Linux: procesos, servicios, systemd, puertos abiertos | OverTheWire: Bandit niveles 11–15 | Identificar qué corre en el sistema — base del hardening |
| 4 | **Vie 28 ago** | Linux: redirección, pipes, grep, find, xargs | OverTheWire: Bandit niveles 16–20 | Manipular y filtrar datos desde la terminal — habilidad diaria en seguridad |
| — | *Sáb 29 ago* | 🛌 Descanso | — | — |
| — | *Dom 30 ago* | 🛌 Descanso | — | — |
| 5 | **Lun 31 ago** | Linux: SSH, claves, transferencia segura de archivos | OverTheWire: Bandit niveles 21–25 + TryHackMe Linux Fundamentals Part 1 | Entender cómo funciona SSH por dentro y por qué las claves son más seguras que contraseñas |
| 6 | **Mar 1 sep** | Linux: scripting bash básico — variables, condicionales, bucles | TryHackMe Linux Fundamentals Part 2 + escribir script de inventario del sistema | Automatizar tareas repetitivas de seguridad con bash |
| 7 | **Mié 2 sep** | Linux: cron, logs del sistema, journalctl, /var/log | TryHackMe Linux Fundamentals Part 3 | Leer logs del sistema — base de cualquier análisis de incidente |
| 8 | **Jue 3 sep** | DevSecOps intro: qué es, ciclo CI/CD, dónde entra la seguridad | OWASP DevSecOps Guideline (secciones 1–2) | Entender por qué la seguridad en el pipeline es un control preventivo real |
| 9 | **Vie 4 sep** | DevSecOps: SAST con Semgrep — instalar, correr contra código propio | semgrep.dev (docs + playground gratuito) | Detectar vulnerabilidades en código antes de que lleguen a producción |
| — | *Sáb 5 sep* | 🛌 Descanso | — | — |
| — | *Dom 6 sep* | 🛌 Descanso | — | — |
| 10 | **Lun 7 sep** | DevSecOps: secrets detection con gitleaks en GitHub Actions | GitHub Actions + gitleaks (github.com/gitleaks/gitleaks) | Evitar que credenciales lleguen al repositorio — control que ya tienes en tu proyecto real |

---

## Registro de progreso

- [x] Mar 25 ago — Linux: navegación y permisos · Bandit 0–5
- [ ] Mié 26 ago — Linux: usuarios y sudo · Bandit 6–10
- [ ] Jue 27 ago — Linux: procesos y servicios · Bandit 11–15
- [ ] Vie 28 ago — Linux: pipes y grep · Bandit 16–20
- [ ] Lun 31 ago — Linux: SSH y claves · Bandit 21–25 + THM Part 1
- [ ] Mar 1 sep — Bash scripting · THM Part 2
- [ ] Mié 2 sep — Cron y logs · THM Part 3
- [ ] Jue 3 sep — DevSecOps intro · OWASP Guideline
- [ ] Vie 4 sep — SAST con Semgrep
- [ ] Lun 7 sep — Secrets detection con gitleaks

---

*Continúa en [Fase 2](<Fase2_Linux_Profundo+DevSecOps_Profundo+SOC_Básico_(8_sep–23_oct_2026).md>) — Linux profundo + DevSecOps profundo + SOC básico.*
