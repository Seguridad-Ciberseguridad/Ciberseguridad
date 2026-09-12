# Fase 2 — Bloque B1: Seguridad de Aplicación Web (3 nov – 12 nov)

> Parte de [Fase 2 Overview](<Fase2_Overview.md>).
> Ritmo: 1–2 h/día · **Sábados y domingos descanso fijo**.
> Prerequisito: haber cerrado [Bloque A](<Fase2_BloqueA_Linux_Profundo.md>).

---

## Objetivo del bloque

Explotar las vulnerabilidades web más comunes con las manos, no solo leerlas en un informe. Al cerrar este bloque puedes identificar, explotar y explicar SQLi, XSS, control de acceso roto, IDOR, CSRF, SSRF, ataques a APIs y JWT — el conjunto que cubre el OWASP Top 10 web y API.

---

## Calendario

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 38 | **Lun 3 nov** | OWASP Top 10 (2021): panorama de las 10 categorías — cómo se relacionan entre sí | owasp.org/Top10 + crear cuenta en PortSwigger Web Security Academy (gratis, íntegro) | Tener el mapa completo antes de explotar nada |
| 39 | **Mar 4 nov** | Inyección SQL I: UNION-based y error-based | PortSwigger — labs SQL injection apprentice | Explotar SQLi a mano en escenarios guiados |
| 40 | **Mié 5 nov** | Inyección SQL II: blind boolean-based y time-based | PortSwigger — labs SQL injection practitioner | Explotar SQLi ciega — la más común en aplicaciones reales |
| 41 | **Jue 6 nov** | XSS I: reflejado y almacenado | PortSwigger — labs XSS apprentice | Inyectar y ejecutar JavaScript en el contexto de otro usuario |
| 42 | **Vie 7 nov** | XSS II: DOM-based, bypass de filtros, contextos de salida | PortSwigger — labs XSS practitioner | Entender que el contexto de salida manda, no la sanitización de entrada |
| — | *Sáb 8 nov* | 🛌 Descanso | — | — |
| — | *Dom 9 nov* | 🛌 Descanso | — | — |
| 43 | **Lun 10 nov** | Control de acceso roto e IDOR | PortSwigger — labs Access control | El fallo #1 del Top 10 — el que ninguna herramienta automática detecta bien |
| 44 | **Mar 11 nov** | CSRF y SSRF | PortSwigger — labs CSRF y SSRF | Ataques que abusan de la confianza entre el navegador y el servidor |
| 45 | **Mié 12 nov** | OWASP API Security Top 10: panorama + los 3 fallos más críticos (BOLA, autenticación rota, exceso de datos) | owasp.org/API-Security + laboratorio: probar una API REST vulnerable con Postman | Entender qué cambia cuando el objetivo es una API y no una web tradicional |
| 46 | **Jue 13 nov** | JWT attacks: alg:none, weak secret, kid injection | PortSwigger — labs JWT attacks + jwt.io para inspeccionar tokens | Atacar el mecanismo de autenticación más usado en APIs modernas |
| 47 | **Vie 14 nov** | OAuth mal configurado: implicit flow, state parameter, token leakage | PortSwigger — labs OAuth | Entender por qué OAuth mal implementado es una vulnerabilidad crítica |
| — | *Sáb 15 nov* | 🛌 Descanso | — | — |
| — | *Dom 16 nov* | 🛌 Descanso | — | — |
| 48 | **Lun 17 nov** | Repaso B1: resolver 1 lab practitioner de PortSwigger a elección + documentar hallazgos | PortSwigger — lab libre | Consolidar el bloque con un reto sin guía paso a paso |

---

## Registro de progreso

- [ ] Lun 3 nov — OWASP Top 10 panorama + cuenta PortSwigger
- [ ] Mar 4 nov — SQLi I · UNION y error-based
- [ ] Mié 5 nov — SQLi II · blind boolean y time-based
- [ ] Jue 6 nov — XSS I · reflejado y almacenado
- [ ] Vie 7 nov — XSS II · DOM-based y bypass de filtros
- [ ] Lun 10 nov — Control de acceso roto e IDOR
- [ ] Mar 11 nov — CSRF y SSRF
- [ ] Mié 12 nov — OWASP API Security Top 10
- [ ] Jue 13 nov — JWT attacks
- [ ] Vie 14 nov — OAuth mal configurado
- [ ] Lun 17 nov — Repaso B1 · lab libre PortSwigger

---

*Continúa en [Bloque B2 — Contenedores y Cadena de Suministro](<Fase2_BloqueB2_Contenedores_Cadena_Suministro.md>).*
