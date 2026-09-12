# Fase 2 — Bloque B4: Móvil, Modelado de Amenazas y Privacidad (10 dic – 23 dic)

> Parte de [Fase 2 Overview](<Fase2_Overview.md>).
> Ritmo: 1–2 h/día · **Sábados y domingos descanso fijo**.
> Prerequisito: haber cerrado [Bloque B3](<Fase2_BloqueB3_Redes_Pipeline.md>).

---

## Objetivo del bloque

Entender la seguridad en aplicaciones móviles, aprender a modelar amenazas antes de escribir código y aplicar privacidad desde el diseño — las tres áreas que completan el perfil DevSecOps.

---

## Calendario

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 65 | **Mié 10 dic** | OWASP Mobile Top 10 (2024): panorama + estándar MASVS | mas.owasp.org — Mobile Top 10 y MASVS | Qué cambia en móvil: el binario está en manos del atacante, no en tu servidor |
| 66 | **Jue 11 dic** | Móvil: análisis estático de APK I — secretos embebidos y permisos | MobSF (github.com/MobSF/Mobile-Security-Framework-MobSF, free) sobre APK de prueba de OWASP MASTG | Ver por qué hardcodear una API key en la app es una vulnerabilidad |
| 67 | **Vie 12 dic** | Móvil: análisis estático de APK II — almacenamiento inseguro y comunicaciones | MobSF — continuar análisis del APK anterior, revisar SharedPreferences y tráfico HTTP | Identificar los fallos de almacenamiento y transporte más comunes en Android |
| — | *Sáb 13 dic* | 🛌 Descanso | — | — |
| — | *Dom 14 dic* | 🛌 Descanso | — | — |
| 68 | **Lun 15 dic** | OWASP API Security aplicado a móvil: cómo la app consume APIs inseguras | Laboratorio: interceptar tráfico de la app con Burp Suite (free) y buscar BOLA e información expuesta | Cerrar el ciclo móvil-API: la app es el cliente, la API es el objetivo real |
| 69 | **Mar 16 dic** | Modelado de amenazas I: STRIDE aplicado a un microservicio — diagrama de flujo de datos | OWASP Threat Dragon (free, owasp.org) | Identificar amenazas en el diseño antes de escribir código |
| 70 | **Mié 17 dic** | Modelado de amenazas II: implicaciones de diseño y restricciones de codificación derivadas del modelo | Continuar el modelo del día anterior + OWASP Threat Modeling Cheat Sheet | Un modelo de amenazas que no cambia el código no sirve de nada |
| 71 | **Jue 18 dic** | Privacidad para desarrolladores I: tipos de dato sensible, privacidad desde el diseño | AEPD — guía de privacidad desde el diseño + OWASP Top 10 Privacy Risks | La privacidad es una competencia de desarrollo, no solo un trámite legal |
| 72 | **Vie 19 dic** | Privacidad para desarrolladores II: pruebas de privacidad, clasificar campos de una BBDD real | Laboratorio: clasificar los campos de una BBDD de ejemplo según sensibilidad | Aplicar privacidad desde el diseño a un caso concreto |
| — | *Sáb 20 dic* | 🛌 Descanso | — | — |
| — | *Dom 21 dic* | 🛌 Descanso | — | — |
| 73 | **Lun 22 dic** | Repaso B4: documentar el pipeline completo, conectarlo con controles ISO 27002 | Pipeline propio en GitHub + tabla de controles | Demostrar que cada herramienta del pipeline implementa un control de seguridad real |
| 74 | **Mar 23 dic** | Repaso DevSecOps general: revisar todos los bloques B, identificar huecos | Notas propias + checklist OWASP SAMM | Cerrar el bloque DevSecOps con una visión completa de lo aprendido |

---

## Registro de progreso

- [ ] Mié 10 dic — OWASP Mobile Top 10 + MASVS
- [ ] Jue 11 dic — Análisis APK I · secretos y permisos · MobSF
- [ ] Vie 12 dic — Análisis APK II · almacenamiento y comunicaciones
- [ ] Lun 15 dic — API Security en móvil · Burp Suite
- [ ] Mar 16 dic — Threat modeling I · STRIDE + Threat Dragon
- [ ] Mié 17 dic — Threat modeling II · restricciones de codificación
- [ ] Jue 18 dic — Privacidad I · datos sensibles y diseño
- [ ] Vie 19 dic — Privacidad II · pruebas y clasificación de BBDD
- [ ] Lun 22 dic — Repaso B4 · pipeline + controles ISO 27002
- [ ] Mar 23 dic — Repaso DevSecOps general

---

*Continúa en [Bloque C — SOC](<Fase2_BloqueC_SOC.md>).*
