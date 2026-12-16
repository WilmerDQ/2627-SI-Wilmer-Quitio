# Entrega 3 — Seguridad en Bases de Datos

**Proyecto:** Esquema integral de seguridad informática — **GAD Parroquial de Pungalá**  
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)  
**Estado:** Pendiente (contenido técnico aún no generado)  
**Referencia principal:** [README principal](../../README.md) · [Guía oficial (PDF)](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Alcance de esta entrega (Bloque 3 de la Guía)

Esta tercera entrega parcial profundiza en la protección de la capa de datos del escenario del **GAD Parroquial de Pungalá**, abarcando control de acceso con mínimo privilegio, endurecimiento (hardening), prevención de inyección SQL, respaldo/recuperación y auditoría en un motor de base de datos en entorno controlado.

### Secciones de la guía cubiertas

#### 5. Seguridad en bases de datos
- [ ] **5.1** Definición de la base de datos alineada al escenario del GAD Parroquial de Pungalá (usuarios, ciudadanos/beneficiarios, trámites, registros administrativos, presupuestos/transacciones o inventario).
- [ ] **5.2** Identificación de activos, amenazas y riesgos asociados a la base de datos (información sensible, credenciales, datos personales, registros financieros, historiales/transacciones y configuraciones críticas).
- [ ] **5.3** Diseño del esquema básico de control de acceso (usuarios administradores, operativos y de consulta; roles y privilegios; principio de mínimo privilegio y restricción de permisos innecesarios).
- [ ] **5.4** Implementación o descripción de controles básicos en motor de BD controlado (MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente): creación de usuarios, asignación y revocación de privilegios, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos/auditoría.
- [ ] **5.5** Análisis preventivo del riesgo de **inyección SQL (SQLi)**: explicación conceptual y medidas de mitigación (validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- [ ] **5.6** Propuesta de controles avanzados de protección (cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor de BD y separación de ambientes de desarrollo y producción).

---

## Organización de carpetas de la Entrega 3

| Carpeta | Contenido planificado |
| :--- | :--- |
| [`documento/`](documento/) | Informe de avance 3 en formato oficial UEA (incorporando el desarrollo completo de la Fase 5 y referencias APA 7 ≤ 5 años). |
| [`presentacion/`](presentacion/) | Diapositivas de apoyo sobre el modelo de datos, matriz de roles/privilegios, prevención de SQLi y controles de respaldo/hardening. |
| [`guion-video/`](guion-video/) | Guion cronometrado para explicar la seguridad en bases de datos y las evidencias SQL. |
| [`evidencias/`](evidencias/) | Scripts SQL de roles/permisos/consultas preparadas, capturas de pruebas de respaldo/restauración en entorno local y matrices de privilegios. |
