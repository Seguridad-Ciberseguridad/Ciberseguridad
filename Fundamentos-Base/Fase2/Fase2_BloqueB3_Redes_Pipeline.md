# Fase 2 — Bloque B3: Redes, Pipeline CI/CD y Política de Seguridad (26 nov – 9 dic)

> Parte de [Fase 2 Overview](<Fase2_Overview.md>).
> Ritmo: 1–2 h/día · **Sábados y domingos descanso fijo**.
> Prerequisito: haber cerrado [Bloque B2](<Fase2_BloqueB2_Contenedores_Cadena_Suministro.md>).

---

## Objetivo del bloque

Construir un pipeline DevSecOps completo y real, entender redes desde la perspectiva del atacante y del defensor, y automatizar decisiones de seguridad con código.

---

## Calendario

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 55 | **Mié 26 nov** | Redes para AppSec I: TCP vs UDP, puertos, handshake, segmentación de red | Nmap Book cap. 4 (nmap.org/book, free) — retoma Nmap del Bloque A | Saber qué protege un firewall y qué se le escapa |
| 56 | **Jue 27 nov** | Redes para AppSec II: firewalls con estado, NACLs, laboratorio con iptables | Laboratorio propio: crear reglas iptables que bloqueen y permitan tráfico específico | Escribir reglas de firewall que implementen un control real |
| 57 | **Vie 28 nov** | VPN e IPsec: túneles, modo transporte vs túnel, AH vs ESP, IKEv2 | Laboratorio propio: túnel WireGuard entre dos VMs (wireguard.com) | Entender qué garantiza realmente un túnel cifrado y qué no |
| — | *Sáb 29 nov* | 🛌 Descanso | — | — |
| — | *Dom 30 nov* | 🛌 Descanso | — | — |
| 58 | **Lun 1 dic** | DevSecOps: SAST con Semgrep — instalar, escribir reglas propias, integrar en pre-commit | Semgrep (semgrep.dev, free) — correr contra código propio y escribir una regla custom | Detectar vulnerabilidades en código antes de que lleguen al repositorio |
| 59 | **Mar 2 dic** | DevSecOps: secrets detection con gitleaks — pre-commit y GitHub Actions | gitleaks (github.com/gitleaks/gitleaks, free) — configurar en un repo real | Evitar que credenciales lleguen al repositorio |
| 60 | **Mié 3 dic** | DevSecOps: DAST con OWASP ZAP contra WebGoat | OWASP ZAP (free) + OWASP WebGoat (free) — escaneo activo y pasivo | Ver qué encuentra ZAP después de haber explotado SQLi y XSS a mano — y qué se le escapa |
| 61 | **Jue 4 dic** | DevSecOps: fuzzing de endpoints con ffuf — descubrir rutas y parámetros ocultos | ffuf (github.com/ffuf/ffuf, free) — fuzzear WebGoat y una app propia | Descubrir superficie de ataque que no aparece en la documentación |
| 62 | **Vie 5 dic** | DevSecOps: gestión de secretos con HashiCorp Vault | Vault dev mode (developer.hashicorp.com/vault, free) | Entender por qué las variables de entorno no son suficientes |
| — | *Sáb 6 dic* | 🛌 Descanso | — | — |
| — | *Dom 7 dic* | 🛌 Descanso | — | — |
| 63 | **Lun 8 dic** | DevSecOps: pipeline CI/CD completo — GitHub Actions con Semgrep + gitleaks + Trivy + ZAP en secuencia | Laboratorio propio: repo GitHub con pipeline de seguridad completo funcionando | Tener un pipeline DevSecOps real para el portfolio |
| 64 | **Mar 9 dic** | DevSecOps: política de seguridad como código con Open Policy Agent (OPA) | OPA (openpolicyagent.org, free) — escribir una política que bloquee imágenes sin escanear | Automatizar decisiones de seguridad con código, no con procesos manuales |

---

## Registro de progreso

- [ ] Mié 26 nov — Redes I · TCP/UDP, puertos, segmentación
- [ ] Jue 27 nov — Redes II · iptables
- [ ] Vie 28 nov — VPN e IPsec · WireGuard
- [ ] Lun 1 dic — SAST · Semgrep + regla custom
- [ ] Mar 2 dic — Secrets detection · gitleaks
- [ ] Mié 3 dic — DAST · OWASP ZAP + WebGoat
- [ ] Jue 4 dic — Fuzzing · ffuf
- [ ] Vie 5 dic — Gestión de secretos · Vault
- [ ] Lun 8 dic — Pipeline CI/CD completo · GitHub Actions
- [ ] Mar 9 dic — Política como código · OPA

---

*Continúa en [Bloque B4 — Móvil, Diseño y Privacidad](<Fase2_BloqueB4_Movil_Diseno_Privacidad.md>).*
