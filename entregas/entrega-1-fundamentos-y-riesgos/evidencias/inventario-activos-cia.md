# Inventario y Clasificación de Activos de Información (Criterios CIA)

**Escenario controlado:** GAD Parroquial Rural de Pungalá (Riobamba, Chimborazo, Ecuador)  
**Actividades de la guía cubiertas:** 1.3 y 1.4  
**Archivo editable (CSV/Excel):** [`inventario-activos-cia.csv`](inventario-activos-cia.csv)

---

## 1. Escala de Valoración CIA

Para clasificar los activos según su importancia institucional se aplica una escala cuantitativa de **1 a 3** por cada dimensión de la tríada **CIA** (Confidencialidad, Integridad y Disponibilidad), alineada a ISO/IEC 27001:2022 e ISO/IEC 27005:2022:

| Nivel | Valor | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) |
| :--- | :---: | :--- | :--- | :--- |
| **Bajo** | `1` | Información pública de libre difusión (p. ej., boletines, LOTAIP). | Alteraciones detectables y corregibles sin efecto legal ni operativo grave. | Tolerancia a interrupción superior a 48 horas sin frenar servicios esenciales. |
| **Medio** | `2` | Uso interno institucional; su divulgación causa afectación operativa moderada. | Errores o cambios no autorizados generan retrabajo y retrasos administrativos. | Interrupción tolerable entre 4 y 24 horas con procedimientos alternos. |
| **Alto** | `3` | Datos personales sensibles (LOPDP), credenciales o información financiera/contractual. | Modificación no autorizada compromete validez legal, rendición de cuentas o auditoría. | Servicio esencial cuya caída paraliza atención ciudadana o procesos críticos (< 4 h). |

**Clasificación global por puntaje acumulado (`C + I + D`, rango 3–9):**
- **Crítico (`9`):** Activos esenciales cuya afectación paraliza el GAD o genera incumplimiento legal (LOPDP / Contraloría).
- **Alto (`7–8`):** Activos clave que soportan conectividad, atención ciudadana, transparencia o trabajo de campo.
- **Medio (`5–6`):** Activos operativos importantes con impacto acotado o reemplazables en corto plazo.
- **Bajo (`3–4`):** Activos de soporte menor sin exposición de datos sensibles.

---

## 2. Tabla de Inventario y Clasificación de Activos

| ID | Activo de Información | Categoría | Área Responsable | C | I | D | Puntaje | Criticidad |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **ACT-01** | Estaciones de trabajo administrativas (PCs de oficina) | Equipos informáticos | Presidencia / Secretaría / Financiero | 2 | 2 | 2 | 6 | Medio |
| **ACT-02** | Equipos de ventanilla y atención ciudadana | Equipos informáticos | Secretaría / Atención Ciudadana | 2 | 2 | 3 | 7 | Alto |
| **ACT-03** | Servidor local de archivos y gestión documental | Servidores | TI / Secretaría | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-04** | Servidor web y de aplicaciones institucionales | Servidores | TI | 2 | 3 | 3 | 8 | Alto |
| **ACT-05** | Base de datos ciudadana de trámites y beneficiarios | Bases de datos | Secretaría / Desarrollo Social | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-06** | Base de datos financiera, presupuestaria y talento humano | Bases de datos | Unidad Financiera / Tesorería | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-07** | Portal web institucional y transparencia (LOTAIP) | Aplicaciones web | Comunicación / Secretaría | 1 | 3 | 3 | 7 | Alto |
| **ACT-08** | Sistema web de trámites y solicitudes parroquiales | Aplicaciones web | Secretaría / TI | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-09** | Sistema de autenticación y directorio de usuarios | Sistemas de autenticación | TI | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-10** | Expedientes físicos y digitales con datos personales y contratos | Información sensible | Secretaría / Financiero / Presidencia | 3 | 3 | 2 | 8 | Alto |
| **ACT-11** | Red LAN cableada institucional (router, firewall, switches) | Redes LAN e inalámbricas | TI | 2 | 3 | 3 | 8 | Alto |
| **ACT-12** | Red inalámbrica Wi-Fi institucional y red de invitados | Redes LAN e inalámbricas | TI | 3 | 2 | 2 | 7 | Alto |
| **ACT-13** | Laptops de técnicos de campo y móviles institucionales | Dispositivos móviles | Planificación / Obras Públicas | 3 | 2 | 2 | 7 | Alto |
| **ACT-14** | Correo electrónico institucional y respaldos en la nube | Servicios en la nube | Todas las áreas / TI | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-15** | Accesos a plataformas estatales (SERCOP, eSIGEF, Quipux) | Servicios en la nube | Financiero / Presidencia / Secretaría | 3 | 3 | 3 | 9 | **Crítico** |
| **ACT-16** | Cuarto de comunicaciones (rack, UPS y medios de respaldo) | Infraestructura física | Administración / TI | 2 | 2 | 3 | 7 | Alto |

---

## 3. Resumen de Criticidad

- **Activos Críticos (`7` de `16` — 43.8 %):** Servidores documentales, bases de datos ciudadana y financiera, sistema de trámites web, sistema de autenticación, correo/respaldos en la nube y accesos a plataformas estatales.
- **Activos Altos (`8` de `16` — 50.0 %):** Ventanilla de atención, servidor web, portal LOTAIP, expedientes físicos/digitales, red LAN, red Wi-Fi, dispositivos móviles de campo y cuarto de comunicaciones.
- **Activos Medios (`1` de `16` — 6.2 %):** Estaciones administrativas estándar.
