# Fase 2 — Bloque B2: Contenedores y Cadena de Suministro (18 nov – 25 nov)

> Parte de [Fase 2 Overview](<Fase2_Overview.md>).
> Ritmo: 1–2 h/día · **Sábados y domingos descanso fijo**.
> Prerequisito: haber cerrado [Bloque B1](<Fase2_BloqueB1_Web_Security.md>).

---

## Objetivo del bloque

Entender cómo se introducen vulnerabilidades a través de dependencias, imágenes de contenedor e infraestructura como código, y cómo detectarlas antes de desplegar.

---

## Calendario

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 49 | **Mar 18 nov** | Contenedores seguros I: Dockerfile best practices — usuario no-root, imagen mínima, capas | Laboratorio propio: construir una imagen insegura y una segura, comparar con `docker inspect` | Entender por qué un contenedor mal configurado es una vulnerabilidad |
| 50 | **Mié 19 nov** | Contenedores seguros II: escaneo de imágenes con Trivy | Trivy (aquasecurity.github.io/trivy) — escanear ambas imágenes del día anterior | Detectar CVEs en imágenes antes de subirlas a producción |
| 51 | **Jue 20 nov** | SCA: análisis de dependencias vulnerables con OWASP Dependency-Check | OWASP Dependency-Check (free) — correr contra un proyecto con dependencias antiguas | Detectar librerías con CVEs conocidos antes de desplegar |
| 52 | **Vie 21 nov** | SBOM: generar y analizar un Software Bill of Materials con Syft | Syft (github.com/anchore/syft, free) — generar SBOM de la imagen Docker propia | Saber exactamente qué hay dentro de una imagen o aplicación |
| — | *Sáb 22 nov* | 🛌 Descanso | — | — |
| — | *Dom 23 nov* | 🛌 Descanso | — | — |
| 53 | **Lun 24 nov** | IaC security: escanear Terraform/CloudFormation con Checkov | Checkov (checkov.io, free) — escanear una plantilla IaC de ejemplo con fallos intencionales | Detectar configuraciones inseguras en infraestructura antes de desplegarla |
| 54 | **Mar 25 nov** | Container runtime security con Falco: detectar comportamiento anómalo en contenedores en ejecución | Falco (falco.org, free) — instalar y disparar reglas con un contenedor que ejecuta comandos sospechosos | Detectar ataques dentro de un contenedor que ya está corriendo |

---

## Registro de progreso

- [ ] Mar 18 nov — Contenedores seguros I · Dockerfile best practices
- [ ] Mié 19 nov — Contenedores seguros II · Trivy
- [ ] Jue 20 nov — SCA · OWASP Dependency-Check
- [ ] Vie 21 nov — SBOM · Syft
- [ ] Lun 24 nov — IaC security · Checkov
- [ ] Mar 25 nov — Container runtime security · Falco

---

*Continúa en [Bloque B3 — Redes y Pipeline](<Fase2_BloqueB3_Redes_Pipeline.md>).*
