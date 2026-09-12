# Pista de Teoría — Overview general (14 sep 2026 – 13 mar 2027)

> **Replanteada el 2026-09-14.** Esta es la pista de **teoría y fundamentos de ciberseguridad**, complementaria a la pista de práctica en [HTB-Plan](../Fundamentos-Base/HTB-Plan-Overview.md).
>
> **Ritmo: 1 h/día · lunes a viernes · sábado y domingo descanso fijo.**
> Cada tema de teoría y cada laboratorio ocupan un día independiente.
> `[T]` = día de teoría · `[L]` = día de laboratorio (hora completa al artefacto).
>
> **Cierre: 13 de marzo de 2027.**

---

## Qué cubre esta pista

Los fundamentos que hacen que la práctica tenga sentido: normas, amenazas, controles y protección. No es contenido de laboratorio pesado — eso vive en el HTB-Plan.

| Unidad | Período | Contenido | Archivo |
|---|---|---|---|
| **1a** | 14 sep – 29 sep 2026 | ISO 27001 (cláusulas 6–10), Anexo A (temas 5–7) | [Unidad 1a](Unidad-1a-Fundamentos-e-ISO.md) |
| **1b** | 30 sep – 18 nov 2026 | Anexo A (tema 8), ISO 27005/27032, criptografía, CVE/CVSS, auditoría, entregables | [Unidad 1b](Unidad-1b-Riesgo-Cripto-Auditoria.md) |
| **2** | 19 nov – 30 dic 2026 | SOC y DFIR: SIEM, EDR/XDR, MITRE ATT&CK, Wazuh, NIST 800-61 | [Unidad 2](Unidad-2-SOC-y-DFIR.md) |
| **3** | 31 dic 2026 – 10 feb 2027 | Malware, ransomware, phishing, ingeniería social, BEC, threat intelligence | [Unidad 3](Unidad-3-Amenazas-y-Ataques.md) |
| **4** | 11 feb – 13 mar 2027 | Protección de datos, gestión de vulnerabilidades, endpoints/EDR, IAM, Zero Trust | [Unidad 4](Unidad-4-Proteccion-Datos-y-Endpoints.md) |

**Total: 104 días de teoría** (lun–vie), con **un laboratorio corto por día** (LAB-01 a LAB-101), dos entregables (análisis de riesgo ISO 27005 e informe de incidente NIST 800-61) y un examen por unidad.

> **Ampliación (Opción B):** la Unidad 4 sumó **+2 días de gestión de vulnerabilidades** y **+3 días de IAM** (de 1 a 4), porque IAM es la habilidad nº1 de Cloud Security y el HTB-Plan gira en torno a ella.

### Temas de la taxonomía IBM que quedaron **fuera** a propósito

| Tema | Por qué |
|---|---|
| Seguridad en la nube | Es el destino del [HTB-Plan](../Fundamentos-Base/HTB-Plan-Overview.md) (Fases 3–4) con laboratorios AWS reales — no se duplica aquí |
| Seguridad de infraestructuras | Cubierto en paralelo por el CCNA_v2 (redes) |
| Otros ciberataques (SQLi, XSS, DDoS) | Ya conocidos desde el perfil de desarrollador; se tocan en el HTB-Plan DevSecOps |
| Seguridad ofensiva | Descartada al priorizar SOC + Cloud sobre pentesting |
| Seguridad de la IA | Solo el ángulo de deepfakes (Unidad 3, día 67); el resto es tendencia, no núcleo junior |

---

## Laboratorios de automatización

Cada unidad incluye laboratorios cortos donde **construyes la herramienta en vez de solo leer sobre el concepto**. Aprovechan directo tu perfil de desarrollador (Python, n8n) y todos terminan enviando su resultado **por Gmail**, para que el ejercicio quede completo de punta a punta.

| Lab | Unidad | Qué construyes |
|---|---|---|
| `riesgo.py` | 1 | Matriz de riesgo ISO 27005 desde CSV + heatmap |
| `hash_lab.py` · `crypto_lab.py` | 1 | Efecto avalancha, salt, AES-GCM, GPG |
| `cve_watch.py` | 1 | Consulta la API de NVD y filtra CVE con CVSS ≥ 7 |
| `evtx_parser.py` | 2 | Parsea Windows Event Logs y detecta fuerza bruta |
| `hash_ioc.py` | 3 | Consulta hashes sospechosos en VirusTotal → reporte |
| `phish_headers.py` | 3 | Analiza cabeceras de email (SPF/DKIM/DMARC) y puntúa riesgo |
| `domain_check.py` | 3 | Detecta typosquatting y dominios sospechosos |
| Flujo n8n antiphishing | 3 | Recibe correo sospechoso → lo analiza → alerta |
| `data_classifier.py` | 4 | Busca patrones sensibles (CI, tarjeta, email) en archivos — DLP casero |
| `endpoint_audit.py` | 4 | Audita Defender, firewall y actualizaciones de Windows |
| Flujo n8n de CVEs | 4 | Vigila CVEs de tu stack → alerta por Gmail |
| `password_audit.py` | 4 | Audita políticas y contraseñas filtradas (HIBP API) |
| **Dashboard semanal** | 4 | Integra todos los scripts en un reporte por email |

### Cómo enviar por Gmail (se configura una vez, en la Unidad 3)

Gmail ya no acepta la contraseña normal desde scripts. Necesitas una **contraseña de aplicación**:

1. Activa la verificación en dos pasos en tu cuenta Google.
2. Ve a *Cuenta de Google → Seguridad → Contraseñas de aplicaciones* y genera una.
3. En Python usa `smtplib` con `smtp.gmail.com:587`, tu correo y **esa** contraseña — nunca la de tu cuenta.
4. La contraseña va en una variable de entorno o `.env`, **jamás** en el código. Es el mismo control de gestión de secretos que estudias en la Unidad 4.

---

## Método de estudio

El método de triangulación completo está en [Unidad 1a](Unidad-1a-Fundamentos-e-ISO.md#parte-2--el-método-triangular-cada-tema-con-tres-fuentes). En una hora:

```
00:00–00:05   Repaso relámpago del tema de ayer, de memoria
00:05–00:30   Fuente autoritativa (norma / NIST / documentación)
00:30–00:45   Práctica corta o tramo de laboratorio
00:45–00:57   Apuntes propios SIN mirar nada
00:57–01:00   Pregunta de control sobre lo escrito
```

Los días marcados 🐍 o 🔁 son de laboratorio: la práctica ocupa casi toda la hora, y **si un script no sale en un día, se arrastra al siguiente** — está previsto.

---

## Reglas

1. **Sábados y domingos: descanso fijo, sin excepciones.**
2. Un día perdido no se recupera acumulando — sáltalo y sigue.
3. Los entregables los redactas tú; la revisión es de auditor, no de redactor.
4. Todo script acaba en GitHub con un README que explique el concepto de seguridad que ilustra.
5. Los scripts y laboratorios pesados pueden ocupar 2–3 sesiones. Es normal.

---

## Fuentes principales

| Tipo | Fuentes |
|---|---|
| **Normas y marcos** | ISO27001security.com · NIST SP 800-30 / 800-61 · CIS Controls v8 · MAGERIT v3 · INCIBE · ENISA |
| **Amenazas** | MITRE ATT&CK · CISA advisories · Verizon DBIR · ENISA Threat Landscape |
| **Glosarios (10 min, nivel 1)** | IBM Think · Cloudflare Learning Center · CrowdStrike · Fortinet |
| **Práctica gratuita** | TryHackMe (free) · LetsDefend (free) · CyberDefenders (free) · GoPhish · ANY.RUN (free) |
| **APIs para labs** | VirusTotal · NVD · Have I Been Pwned · AbuseIPDB |

---

*Replanteado el 2026-09-14: ritmo cambiado a lun–vie (sáb–dom descanso fijo), arranque 14 sep 2026, cierre 4 feb 2027.*
