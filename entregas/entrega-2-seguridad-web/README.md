# Entrega 2 — Seguridad Web

**Proyecto:** Esquema integral de seguridad informática — **GAD Parroquial de Pungalá**  
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)  
**Estado:** Pendiente (contenido técnico aún no generado)  
**Referencia principal:** [README principal](../../README.md) · [Guía oficial (PDF)](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Alcance de esta entrega (Bloque 2 de la Guía)

Esta segunda entrega parcial amplía el avance anterior incorporando el análisis de arquitectura, superficie de ataque, evaluación controlada de vulnerabilidades (OWASP) y controles de desarrollo seguro para una aplicación web del escenario del **GAD Parroquial de Pungalá**.

> **Nota ética:** Cualquier prueba o revisión con herramientas como OWASP ZAP, Burp Suite Community o laboratorios (OWASP Juice Shop, DVWA, WebGoat) se realizará **únicamente en entornos locales, propios o académicamente autorizados**, nunca sobre portales reales sin autorización expresa.

### Secciones de la guía cubiertas

#### 4. Seguridad para sistemas web
- [ ] **4.1** Definición del escenario de aplicación web relacionado con el GAD Parroquial de Pungalá (p. ej., portal ciudadano, sistema de trámites/citas, panel administrativo o sistema de consulta).
- [ ] **4.2** Descripción de la arquitectura web propuesta (cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API si aplica, HTTPS y roles de usuarios).
- [ ] **4.3** Identificación de la superficie de ataque (formularios de login/registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos).
- [ ] **4.4** Análisis de vulnerabilidades críticas con enfoque **OWASP** (inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting, componentes vulnerables y fallas de registro/monitoreo).
- [ ] **4.5** Uso de entorno de práctica controlado (OWASP Juice Shop, DVWA, WebGoat u otro laboratorio académico equivalente).
- [ ] **4.6** Revisión básica de seguridad en entorno autorizado (OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales) con capturas y explicación general.
- [ ] **4.7** Propuesta de controles de desarrollo seguro (validación de entradas, consultas preparadas, autenticación, gestión segura de sesiones, control de roles y permisos, protección de cookies, HTTPS, manejo seguro de errores, registro/monitoreo y protección de API).

---

## Organización de carpetas de la Entrega 2

| Carpeta | Contenido planificado |
| :--- | :--- |
| [`documento/`](documento/) | Informe de avance 2 en formato oficial UEA (incorporando el desarrollo completo de la Fase 4 y referencias APA 7 ≤ 5 años). |
| [`presentacion/`](presentacion/) | Diapositivas de apoyo sobre arquitectura web, superficie de ataque, hallazgos OWASP en laboratorio y controles de desarrollo seguro. |
| [`guion-video/`](guion-video/) | Guion cronometrado para exponer el análisis de seguridad web y la demostración en entorno controlado. |
| [`evidencias/`](evidencias/) | Diagrama de arquitectura web, listas de verificación, capturas de OWASP ZAP / Burp / DevTools en laboratorio controlado y tabla de controles propuestos. |
