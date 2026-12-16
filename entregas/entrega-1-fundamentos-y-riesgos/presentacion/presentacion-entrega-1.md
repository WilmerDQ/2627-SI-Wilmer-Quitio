# Presentación de Apoyo — Entrega 1: Fundamentos y Riesgos

**Versión interactiva (abrir en navegador / exportar a PDF con `Ctrl+P`):** [`presentacion-entrega-1.html`](presentacion-entrega-1.html)  
**Escenario:** GAD Parroquial Rural de Pungalá (entorno controlado)  
**Estudiante:** Wilmer Quitio · Universidad Estatal Amazónica (UEA)

---

## Diapositiva 1 — Portada
- **Título:** Entrega 1 — Fundamentos, Estándares y Gestión de Riesgos
- **Subtítulo:** Esquema integral de seguridad informática en entorno controlado para el GAD Parroquial Rural de Pungalá
- **Datos:** UEA · Seguridad Informática (`UEA-L-UFPTI-015`) · Estudiante: Wilmer Quitio · Bloque 1 (Fases 1, 2 y 3)

## Diapositiva 2 — Contexto Organizacional (Fase 1.1 – 1.2)
- Ubicación: Parroquia rural de Pungalá, cantón Riobamba, Chimborazo (26 comunidades en sectores Pungalá, Alao y Puruhay).
- Estructura modelada: 6 áreas operativas, 18–25 usuarios internos y 3,925–5,400 habitantes beneficiarios.
- Sistemas clave: Portal LOTAIP, trámites ciudadanos, gestión documental, contabilidad y accesos estatales (SERCOP, eSIGEF, Quipux).
- Delimitación ética: escenario controlado de escritorio (cero pruebas sobre sistemas reales).

## Diapositiva 3 — Inventario y Clasificación CIA (Fase 1.3 – 1.4)
- **16 activos evaluados** en Confidencialidad, Integridad y Disponibilidad (escala 1–3; puntaje 3–9).
- Distribución: **7 Críticos (43.8 %)**, **8 Altos (50.0 %)** y **1 Medio (6.2 %)**.
- Activos más críticos: servidor documental, BD ciudadana (LOPDP), BD financiera, sistema de trámites web, autenticación, correo/respaldos nube y plataformas estatales.

## Diapositiva 4 — Diagrama General del Entorno Tecnológico (Fase 1.5)
- Inserción visual de [`../evidencias/diagrama-entorno-tecnologico.svg`](../evidencias/diagrama-entorno-tecnologico.svg) (editable en `.drawio`).
- Destacar: Perímetro con Firewall/VPN, Zona DMZ web, Switch administrable con 5 VLAN (Servidores, Administración, Técnica/Atención, Wi-Fi Corporativo, Wi-Fi Invitados) y Cuarto de Comunicaciones con UPS/Backup offline.

## Diapositiva 5 — Fundamentos, Modelos y Estándares (Fase 2.1 – 2.2)
- 8 principios aplicados al GAD: Confidencialidad, Integridad, Disponibilidad, Autenticación, Autorización, Trazabilidad, No repudio y Continuidad.
- Estándares vigentes (≤ 5 años): **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **ISO/IEC 27005:2022**, **NIST CSF 2.0 (2024)**, **EGSI v3.0 (MINTEL, 2024)** y **Reglamento LOPDP (2023)**.

## Diapositiva 6 — Medidas Físicas, Lógicas y Tabla de Controles (Fase 2.3 – 2.4)
- Físicas: cerradura y bitácora del rack, UPS ante cortes rurales, copias de seguridad 3-2-1.
- Lógicas: MFA, antivirus/EDR, parches mensuales, usuarios sin admin local, segmentación VLAN, cifrado TLS 1.3 / WPA3 / BitLocker y registro de eventos.
- Tabla relacional de 10 asociaciones activo–amenaza–vulnerabilidad–impacto–control.

## Diapositiva 7 — Amenazas y Perfiles de Atacantes (Fase 3.1 – 3.2)
- 11 amenazas internas y externas (ransomware, phishing, robo de credenciales, ataques web/BD, Wi-Fi, errores humanos, fallas de configuración).
- 7 perfiles de atacantes (ciberdelincuente, bot automatizado, atacante externo, competidor desleal, usuario interno negligente, interno malintencionado y actor oportunista).

## Diapositiva 8 — Matriz de Riesgos 5 × 5 (Fase 3.3)
- **12 riesgos evaluados (`P × I`):** **4 Críticos (33.3 %)**, **5 Altos (41.7 %)** y **3 Medios (25.0 %)**.
- Top 4 críticos: `R-01` Ransomware (20), `R-02` Phishing/robo de credenciales (20), `R-04` Ataques web (16) y `R-03` Inyección SQL (15).

## Diapositiva 9 — Priorización y Tipos de Controles (Fase 3.4)
- **Prioridad 1 — Atención inmediata (0–30 días):** R-01, R-02, R-04, R-03 (controles preventivos urgentes + backups offline correctivos + monitoreo).
- **Prioridad 2 — Corto plazo (1–3 meses):** R-05 a R-09 (VLAN, Wi-Fi invitados aislado, UPS, cifrado móvil y doble verificación).
- **Prioridad 3 — Mediano plazo (3–6 meses):** R-10 a R-12 (hardening, retiro de admin local y control físico del rack).

## Diapositiva 10 — Conclusiones y Camino a la Entrega 2
- Síntesis de hallazgos clave sobre activos críticos y riesgos prioritarios del GAD Parroquial de Pungalá.
- Siguiente bloque incremental: **Entrega 2 — Seguridad Web (Fase 4)** con arquitectura web, OWASP y laboratorio controlado.
