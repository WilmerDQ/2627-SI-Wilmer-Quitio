# Matriz de Riesgos y Priorización de Tratamiento

**Escenario controlado:** GAD Parroquial Rural de Pungalá  
**Actividades de la guía cubiertas:** 3.1, 3.2, 3.3 y 3.4  
**Archivo editable (CSV/Excel):** [`matriz-riesgos.csv`](matriz-riesgos.csv)

---

## 1. Metodología de Evaluación (Escala 5 × 5)

Con base en **ISO/IEC 27005:2022** y el **NIST CSF 2.0**, cada riesgo se evalúa multiplicando **Probabilidad (P)** por **Impacto (I)** en escala de 1 a 5:

- **Probabilidad (P):** `1` Muy baja · `2` Baja · `3` Media · `4` Alta · `5` Muy alta.
- **Impacto (I):** `1` Insignificante · `2` Menor · `3` Moderado · `4` Mayor · `5` Catastrófico (paralización del GAD o sanción legal LOPDP/Contraloría).
- **Nivel de riesgo (`P × I`):**
  - **Crítico (`15–25`):** Atención inmediata (0–30 días).
  - **Alto (`10–14`):** Tratamiento prioritario a corto plazo (1–3 meses).
  - **Medio (`5–9`):** Controles preventivos, correctivos y monitoreo a mediano plazo (3–6 meses).
  - **Bajo (`1–4`):** Monitoreo rutinario y aceptación documentada.

---

## 2. Matriz Básica de Riesgos (12 Escenarios Evaluados)

| ID | Activo Afectado | Amenaza | Perfil de Atacante | Vulnerabilidad | P | I | P×I | Nivel | Prioridad | Tipo de Control | Medida de Tratamiento Recomendada |
| :--- | :--- | :--- | :--- | :--- | :-: | :-: | :-: | :--- | :--- | :--- | :--- |
| **R-01** | ACT-03 / ACT-05 / ACT-06 (Servidor archivos y BD) | Malware / Ransomware | Ciberdelincuente | Falta de EDR actualizado, macros habilitadas y ausencia de copias offline inmutables | 4 | 5 | **20** | **Crítico** | 1 - Inmediata | Preventivo / Correctivo | EDR gestionado, bloqueo de macros, parcheo mensual y respaldos 3-2-1 con copia offline probada. |
| **R-02** | ACT-09 / ACT-15 (Autenticación y SERCOP/eSIGEF/Quipux) | Phishing y robo de credenciales | Ciberdelincuente | Sin MFA, contraseñas débiles/reutilizadas y falta de concientización | 4 | 5 | **20** | **Crítico** | 1 - Inmediata | Preventivo / Monitoreo | MFA obligatorio, políticas de contraseñas robustas, SPF/DKIM/DMARC y alertas de accesos inusuales. |
| **R-04** | ACT-08 / ACT-07 (Sistema de trámites y portal LOTAIP) | Ataques a servicios web (XSS / explotación CMS) | Bot automatizado | Componentes web desactualizados, cabeceras de seguridad ausentes y validación débil | 4 | 4 | **16** | **Crítico** | 1 - Inmediata | Preventivo / Monitoreo | Actualización continua de CMS/librerías, HTTPS estricto, reglas WAF/OWASP y revisión de logs web. |
| **R-03** | ACT-05 / ACT-08 (BD ciudadana y sistema de trámites) | Ataques a bases de datos e inyección SQL | Atacante externo | Consultas sin parametrizar y usuario de BD con privilegios excesivos | 3 | 5 | **15** | **Crítico** | 1 - Inmediata | Preventivo / Monitoreo | Consultas preparadas, validación de entradas, mínimo privilegio en BD y auditoría de consultas. |
| **R-05** | ACT-11 (Red LAN cableada institucional) | Accesos no autorizados y movimiento lateral | Usuario interno malintencionado | Red plana sin VLAN, puertos abiertos en áreas públicas y claves por defecto | 3 | 4 | **12** | **Alto** | 2 - Corto plazo | Preventivo / Monitoreo | Segmentación VLAN + ACL, port security, desactivación de puertos ociosos y registro de eventos. |
| **R-06** | ACT-12 (Red Wi-Fi institucional e invitados) | Interceptación en redes inalámbricas | Actor oportunista | Sin separación de red de invitados, WPS activo o contraseña compartida estática | 4 | 3 | **12** | **Alto** | 2 - Corto plazo | Preventivo | Cifrado WPA2-AES/WPA3, desactivar WPS, VLAN aislada de invitados y rotación periódica de claves. |
| **R-07** | ACT-10 / ACT-03 (Expedientes sensibles y actas) | Pérdida de información por error o corte eléctrico | Usuario interno negligente | Sin copias automáticas, falta de versionado y cortes eléctricos rurales sin UPS | 4 | 3 | **12** | **Alto** | 2 - Corto plazo | Correctivo / Preventivo | Backups automáticos diarios con versionado, UPS en rack/servidores y pruebas de restauración. |
| **R-08** | ACT-14 (Correo institucional y gestión administrativa) | Ingeniería social y suplantación | Atacante externo / Competidor desleal | Ausencia de doble verificación para trámites, pagos o entrega de información | 3 | 4 | **12** | **Alto** | 2 - Corto plazo | Preventivo | Protocolo de verificación por doble canal, capacitación semestral y política de correo oficial. |
| **R-09** | ACT-13 (Laptops y móviles en 26 comunidades) | Robo o extravío con fuga de datos locales | Actor oportunista | Equipos portátiles sin cifrado de disco ni borrado remoto | 3 | 4 | **12** | **Alto** | 2 - Corto plazo | Preventivo / Correctivo | Cifrado de disco completo (BitLocker), bloqueo automático, VPN corporativa y borrado remoto. |
| **R-11** | ACT-04 / ACT-11 (Servidor web y equipos de red) | Fallas de configuración y servicios expuestos | Bot automatizado | Puertos administrativos (SSH/RDP) sin restricción ni hardening inicial | 3 | 3 | **9** | **Medio** | 3 - Mediano plazo | Preventivo / Monitoreo | Hardening base, cierre de puertos innecesarios, administración vía VPN y alertas de intentos fallidos. |
| **R-10** | ACT-01 / ACT-02 (Estaciones administrativas y ventanilla) | Errores humanos y fuga accidental | Usuario interno negligente | Permisos de administrador local en PCs y puertos USB sin restricción | 4 | 2 | **8** | **Medio** | 3 - Mediano plazo | Preventivo / Monitoreo | Cuentas de usuario estándar, restricción de USB no autorizados y política de escritorio limpio. |
| **R-12** | ACT-16 (Cuarto de comunicaciones y rack) | Acceso físico no autorizado | Usuario interno malintencionado | Gabinete sin cerradura exclusiva ni bitácora de ingreso | 2 | 4 | **8** | **Medio** | 3 - Mediano plazo | Preventivo / Monitoreo | Cerradura dedicada, control de llaves, bitácora de acceso físico y revisión periódica. |

---

## 3. Mapa de Calor Resumido (Distribución de los 12 Riesgos)

| Probabilidad \ Impacto | 1 (Insignif.) | 2 (Menor) | 3 (Moderado) | 4 (Mayor) | 5 (Catastrófico) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5 — Muy alta** | — | — | — | — | — |
| **4 — Alta** | — | `R-10` (8) | `R-06`, `R-07` (12) | **`R-04` (16)** | **`R-01`, `R-02` (20)** |
| **3 — Media** | — | — | `R-11` (9) | `R-05`, `R-08`, `R-09` (12) | **`R-03` (15)** |
| **2 — Baja** | — | — | — | `R-12` (8) | — |
| **1 — Muy baja** | — | — | — | — | — |

---

## 4. Justificación de Priorización (Actividad 3.4)

1. **Atención Inmediata — Riesgos Críticos (`R-01`, `R-02`, `R-04`, `R-03`):** Comprometen directamente la continuidad operativa del GAD Parroquial de Pungalá, los fondos y contrataciones estatales (SERCOP/eSIGEF) y los datos personales de los habitantes de las 26 comunidades protegidos por la LOPDP. Exigen controles **preventivos inmediatos** (MFA, EDR, respaldos offline 3-2-1, consultas preparadas y parches web) acompañados de **controles correctivos** de recuperación.
2. **Corto Plazo — Riesgos Altos (`R-05`, `R-06`, `R-07`, `R-08`, `R-09`):** Reflejan brechas estructurales frecuentes en gobiernos parroquiales rurales (redes planas sin VLAN, Wi-Fi compartido, cortes eléctricos, movilidad en campo e ingeniería social). Se gestionan mediante controles **preventivos** de arquitectura (VLAN, WPA2/WPA3, cifrado de laptops, protocolo doble canal) y **correctivos** (UPS y backups automáticos).
3. **Mediano Plazo — Riesgos Medios (`R-11`, `R-10`, `R-12`):** Tienen menor exposición inmediata si se atienden las prioridades 1 y 2, pero deben consolidarse con controles **preventivos y de monitoreo continuo** (hardening, eliminación de privilegios locales, control físico del rack y revisión periódica de logs).
