# Fase 2 — Bloque C: SOC (7 ene – 16 ene 2027)

> Parte de [Fase 2 Overview](<Fase2_Overview.md>).
> Ritmo: 1–2 h/día · **Sábados y domingos descanso fijo**.
> Prerequisito: haber cerrado [Bloque B4](<Fase2_BloqueB4_Movil_Diseno_Privacidad.md>).

---

## Objetivo del bloque

Entender cómo funciona un SOC real: triaje de alertas, MITRE ATT&CK, EDR, threat hunting y forense de memoria. Al cerrar este bloque puedes analizar un incidente desde la alerta hasta la evidencia, usando las mismas herramientas que usan los analistas L1/L2.

---

## Calendario

| Día | Fecha | Módulo | Fuente / Laboratorio | Objetivo del día |
|---|---|---|---|---|
| 75 | **Jue 7 ene** | SOC I: estructura L1/L2/L3, ciclo de vida de una alerta, SIEM básico | TryHackMe: SOC Level 1 — sala "Security Operations" (free) | Entender el rol del analista SOC y cómo se triajan alertas |
| 76 | **Vie 8 ene** | SOC II: SIEM con Wazuh — correlación de eventos, reglas, dashboards | Wazuh (wazuh.com, free) — instalar y conectar un agente, revisar alertas generadas | Ver cómo un SIEM real correlaciona eventos de múltiples fuentes |
| — | *Sáb 9 ene* | 🛌 Descanso | — | — |
| — | *Dom 10 ene* | 🛌 Descanso | — | — |
| 77 | **Lun 11 ene** | MITRE ATT&CK I: tácticas, técnicas y procedimientos — cómo leer una entrada ATT&CK | attack.mitre.org + TryHackMe: sala "MITRE" (free) | Hablar el lenguaje común de detección de amenazas |
| 78 | **Mar 12 ene** | MITRE ATT&CK II: mapear un ataque real a tácticas ATT&CK | Laboratorio: tomar el ataque de CloudGoat o un pcap de CyberDefenders y mapearlo a ATT&CK | Aplicar ATT&CK a evidencia real, no solo leer la matriz |
| 79 | **Mié 13 ene** | EDR: qué detecta Wazuh que un antivirus no detecta — telemetría, reglas, alertas | LetsDefend (free tier) + documentación Wazuh | Entender qué telemetría genera un EDR y por qué importa |
| 80 | **Jue 14 ene** | Threat hunting I: buscar IOCs en logs sin alerta previa — hipótesis, búsqueda, validación | CyberDefenders (free tier) — caso de threat hunting | Cazar amenazas que el SIEM no detectó |
| 81 | **Vie 15 ene** | Análisis de malware básico: strings, file, strace, ltrace sobre un binario sospechoso | Laboratorio propio: analizar un sample de malware benigno (any.run free o malware-traffic-analysis.net) | Extraer indicadores de un binario sin ejecutarlo en producción |
| — | *Sáb 16 ene* | 🛌 Descanso | — | — |
| — | *Dom 17 ene* | 🛌 Descanso | — | — |
| 82 | **Lun 18 ene** | Triaje caso real completo: alerta → evidencia → timeline → conclusión | LetsDefend (free tier) o CyberDefenders (free tier) — 1 caso completo | Aplicar el ciclo completo de triaje con evidencia real |

---

## Registro de progreso

- [ ] Jue 7 ene — SOC I · estructura + SIEM básico · THM SOC Level 1
- [ ] Vie 8 ene — SOC II · Wazuh SIEM · correlación de eventos
- [ ] Lun 11 ene — MITRE ATT&CK I · tácticas y técnicas · THM MITRE
- [ ] Mar 12 ene — MITRE ATT&CK II · mapear ataque real
- [ ] Mié 13 ene — EDR · Wazuh · LetsDefend
- [ ] Jue 14 ene — Threat hunting I · IOCs en logs · CyberDefenders
- [ ] Vie 15 ene — Análisis de malware básico · strings/file/strace
- [ ] Lun 18 ene — Triaje caso real completo

---

*Fase 2 completada. Siguiente paso: [Cloud Security Pendiente](<../Cloud-Security-Pendiente/>) cuando estés listo.*
