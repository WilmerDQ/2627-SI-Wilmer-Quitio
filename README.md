# 2627-SI-Wilmer-Quitio

**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)  
**Institución:** Universidad Estatal Amazónica (UEA) — Ingeniería en Telecomunicaciones e Informática  
**Práctica:** Guía de Prácticas #01 — Componente Práctico - Experimental (32 horas)  
**Documento base:** [`guia/Guia_Practicas_01_Seguridad_Informatica.pdf`](guia/Guia_Practicas_01_Seguridad_Informatica.pdf)

---

## Estado Actual del Proyecto

| Aspecto | Estado | Detalle |
| :--- | :--- | :--- |
| **Repositorio y entorno** | Completado | Repositorio clonado y sincronizado con GitHub; guía oficial archivada en `guia/`. |
| **Análisis de la guía y hoja de ruta** | Completado | Documentado en este `README.md`. |
| **Organización / Empresa objetivo** | **Definida** | **GAD Parroquial de Pungalá** (Gobierno Autónomo Descentralizado Parroquial Rural de Pungalá — entidad pública). Las pruebas técnicas se realizarán exclusivamente en entornos controlados y simulados basados en este escenario. |
| **Estructura de entregas (`entregas/`)** | **Completado** | Creadas 4 entregas parciales e incrementales con sus subcarpetas (`documento/`, `presentacion/`, `guion-video/`, `evidencias/`), `.gitkeep` y `README.md` de alcance por etapa. |
| **Ejecución de actividades (Fases 1–9)** | **En progreso (Entrega 1 completada)** | **Entrega 1 (Fases 1, 2 y 3)** finalizada con informe UEA, diagrama, matrices, presentación y guion. Pendientes Entregas 2, 3 y 4 (Fases 4–9). |

> **Nota ética:** Todo el desarrollo técnico y documental se realiza sobre un entorno controlado y simulado modelado a partir del **GAD Parroquial Rural de Pungalá**, sin ejecutar escaneos ni pruebas sobre sistemas reales de la institución.

---

## 1. Resumen Ejecutivo de la Guía de Prácticas #01

### Título oficial
*Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.*

### Objetivo general
Integrar los contenidos de todas las unidades de **Seguridad Informática** en una práctica continua de escritorio (entornos controlados, académicos y autorizados) para:
1. Describir conceptos, objetivos, modelos, estándares y componentes de la seguridad informática.
2. Aplicar principios relevantes de seguridad en el diseño de sistemas web seguros.
3. Evaluar amenazas y riesgos en sistemas informáticos y bases de datos, seleccionando controles adecuados.
4. Diseñar soluciones de seguridad para redes de computadores LAN e inalámbricas.
5. Consolidar todo en una **propuesta integral de seguridad informática** respaldada por diagramas, matrices, simulaciones, evidencias técnicas, informe final y exposición en video.

### Datos clave y reglas de ejecución
- **Tipo de práctica:** Prácticas experimentales de escritorio.
- **Modalidad:** Individual o grupal (máximo 3 personas).
- **Duración estimada:** 32 horas, desarrolladas de manera progresiva entre las **semanas 1 y 15**.
- **Entrega final:** Al finalizar la **semana 16** en el Aula Virtual (Moodle) en el formato oficial de la UEA:
  - **Informe Final de Prácticas #01** (formato UEA).
  - **Video o exposición virtual** de **10 a 15 minutos** (enlace con permisos de acceso habilitados).
- **Principio ético y legal obligatorio:** Todas las pruebas, simulaciones, revisiones web, análisis de tráfico y configuraciones deben realizarse **exclusivamente en entornos propios, simulados o académicamente autorizados**. Está estrictamente prohibido escanear, atacar o intervenir sistemas reales sin autorización expresa.

---

## 2. Requisitos del Informe Final (Formato UEA)

El informe final deberá seguir la estructura oficial de la Universidad Estatal Amazónica:

1. **Introducción:** Fundamentación teórica (conceptualizaciones), antecedentes y justificación del tema, con **citas bibliográficas de no más de 5 años de publicación**.
2. **Desarrollo:** Explicación detallada de las actividades, escenarios utilizados (escritorio/virtuales o instalaciones), ubicación/contexto y procedimientos paso a paso.
3. **Resultados:** Hallazgos y productos obtenidos a partir de cada actividad de la guía.
4. **Conclusiones:** Redacción precisa, concisa y clara de los hallazgos más relevantes en función del objetivo de la práctica.
5. **Bibliografía:** Formato **Norma APA 7ma. Edición** (fuentes con antigüedad ≤ 5 años; excepciones justificadas).
6. **Anexos:** Diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores, evidencias de herramientas de análisis y enlace del video con permisos habilitados.

---

## 3. Análisis Detallado de Actividades y Entregables (Fases 1 a 9)

### Fase 1 — Caracterización del entorno organizacional y activos de información
- **1.1 Selección del entorno:** Entorno organizacional definido — **GAD Parroquial de Pungalá** (entidad pública / gobierno autónomo descentralizado parroquial rural).
- **1.2 Contexto general:** Nombre, actividad principal, número aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas de información principales, conectividad interna/externa y necesidades de protección.
- **1.3 Inventario de activos de información:** Equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube (si aplica).
- **1.4 Clasificación de activos:** Valoración según su criticidad bajo la tríada **CIA** (Confidencialidad, Integridad y Disponibilidad).
- **1.5 Diagrama general del entorno tecnológico:** Usuarios, áreas, red LAN, red inalámbrica, servidores, BD, aplicación web, salida a internet y controles de seguridad existentes o propuestos.

### Fase 2 — Fundamentos, modelos y estándares de seguridad informática
- **2.1 Conceptos aplicados al escenario:** Confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2 Modelos y estándares:** Relación del caso con **ISO/IEC 27001**, **ISO/IEC 27002**, **Marco de Ciberseguridad NIST**, buenas prácticas de gestión de riesgos y políticas internas.
- **2.3 Seguridad física y lógica:** Control de acceso físico, protección de equipos, backups, antivirus/EDR, parches y actualizaciones, gestión de contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado.
- **2.4 Tabla relacional:** `Activo | Amenaza | Vulnerabilidad | Impacto | Control recomendado`.

### Fase 3 — Gestión del riesgo, amenazas y vulnerabilidades
- **3.1 Amenazas internas y externas:** Malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques a servicios web, ataques a bases de datos e interceptación en redes inalámbricas.
- **3.2 Perfiles de atacantes:** Usuario interno negligente, usuario interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista.
- **3.3 Matriz básica de riesgos:** Activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y medida de tratamiento.
- **3.4 Priorización:** Justificación de riesgos de atención inmediata frente a riesgos gestionables con controles preventivos, correctivos o de monitoreo.

### Fase 4 — Seguridad para sistemas web
- **4.1 Escenario de aplicación web:** Definir el sistema web de la organización (portal, matrículas, tienda, citas, intranet, panel administrativo, API o sistema de consulta).
- **4.2 Arquitectura web:** Cliente, servidor web, servidor de aplicaciones, base de datos, autenticación, control de sesiones, API (si aplica), HTTPS y roles de usuario.
- **4.3 Superficie de ataque:** Formularios de login/registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión a BD.
- **4.4 Análisis de vulnerabilidades (enfoque OWASP):** Inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting (XSS), componentes vulnerables y fallas de registro/monitoreo.
- **4.5 Laboratorio controlado:** Uso opcional/recomendado de **OWASP Juice Shop**, **DVWA**, **WebGoat** u otro entorno académico propio/autorizado.
- **4.6 Revisión básica de seguridad:** Uso de **OWASP ZAP**, **Burp Suite Community**, DevTools del navegador o listas de verificación manuales con capturas y explicación general (solo en entorno autorizado).
- **4.7 Controles de desarrollo seguro:** Validación de entradas, consultas preparadas, autenticación, gestión segura de sesiones, control de roles/permisos, protección de cookies, HTTPS, manejo seguro de errores, registro/monitoreo y protección de API.

### Fase 5 — Seguridad en bases de datos
- **5.1 Definición de la base de datos:** Vinculada al escenario (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2 Activos, amenazas y riesgos en BD:** Información sensible, credenciales, datos personales, registros financieros, información académica, historiales/transacciones y configuraciones críticas.
- **5.3 Esquema de control de acceso:** Usuarios administradores, operativos y de consulta; roles/privilegios; principio de mínimo privilegio y restricción de permisos innecesarios.
- **5.4 Controles básicos (implementados o descritos):** En MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente — creación de usuarios, asignación/revocación de privilegios, contraseñas seguras, backups, restauración y registro de accesos/auditoría.
- **5.5 Prevención de inyección SQL (SQLi):** Explicación conceptual + mitigaciones (validación, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6 Controles avanzados:** Cifrado de datos sensibles, integridad, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor de BD y separación de ambientes (desarrollo/producción).

### Fase 6 — Seguridad en redes LAN e inalámbricas
- **6.1 Diseño/simulación LAN:** En Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente.
- **6.2 Componentes de topología:** Router, switch, equipos finales, servidor, punto de acceso inalámbrico (AP), segmentos de red, VLAN (si aplica), firewall/reglas de filtrado y conexión a internet simulada.
- **6.3 Amenazas y problemáticas LAN:** Acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos sin actualizar, configuraciones por defecto y propagación de malware.
- **6.4 Controles LAN:** Segmentación mediante VLAN, listas de control de acceso (ACL), contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y hardening.
- **6.5 Red inalámbrica segura:** SSID, autenticación, cifrado WPA2/WPA3, contraseña robusta, separación de red de invitados, ubicación de APs, control de cobertura, actualización de firmware y desactivación de opciones inseguras.
- **6.6 Comparativa Wi-Fi insegura vs. segura:** Riesgos de redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado y falta de segmentación.

### Fase 7 — Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1 Herramientas de observación:** Wireshark, herramientas internas del simulador o logs del sistema en entorno propio/simulado/autorizado.
- **7.2 Protocolos a capturar/analizar:** ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación (si aplica) y pruebas internas del simulador.
- **7.3 Interpretación técnica:** Dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4 Monitoreo y logs (cuando sea posible):** Wazuh, registros del SO, eventos del servidor web y logs de base de datos.
- **7.5 Evidencias:** Capturas de pantalla claras acompañadas de explicación técnica.

### Fase 8 — Propuesta integral de seguridad informática
- **8.1 Integración general:** Consolidación coherente de los resultados de las fases anteriores.
- **8.2 Componentes mínimos de la propuesta (13 puntos):**
  1. Descripción del escenario.
  2. Inventario básico de activos.
  3. Matriz de riesgos.
  4. Controles físicos.
  5. Controles lógicos.
  6. Controles para aplicación web.
  7. Controles para base de datos.
  8. Controles para red LAN.
  9. Controles para red inalámbrica.
  10. Políticas básicas de seguridad.
  11. Recomendaciones de monitoreo.
  12. Recomendaciones de respaldo y recuperación.
  13. Plan básico de respuesta ante incidentes.
- **8.3 Diagrama final:** Arquitectura de la solución de seguridad propuesta destacando los controles incorporados.
- **8.4 Justificación:** Cómo la propuesta fortalece confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios.

### Fase 9 — Presentación final del proyecto
- **9.1 Informe final:** Redacción completa en el formato oficial UEA con bibliografía APA 7ma. Edición.
- **9.2 Video / exposición virtual (10–15 min):** Cubriendo escenario, activos, matriz de riesgos, seguridad web, seguridad en BD, seguridad LAN/Wi-Fi, evidencias de herramientas, propuesta integral y conclusiones.
- **9.3 Anexos:** Diagramas, capturas, matrices, tablas de controles, evidencias de simuladores/herramientas y enlace del video con permisos habilitados.

---

## 4. Herramientas Sugeridas en la Guía

| Categoría | Herramientas referenciadas |
| :--- | :--- |
| **Diagramación y presentación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva |
| **Simulación y diseño de redes** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Seguridad web (laboratorio autorizado)** | OWASP ZAP, Burp Suite Community, DevTools del navegador, OWASP Juice Shop, DVWA, WebGoat, Kali Linux |
| **Bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Tráfico y monitoreo / logs** | Wireshark, Wazuh, logs de SO, servidor web y BD |

---

## 5. Plan de Entregas Incrementales y Hoja de Ruta

> **Escenario seleccionado:** **GAD Parroquial de Pungalá** (entidad pública). El proyecto se ejecutará en **4 entregas parciales e incrementales** dentro de `entregas/`, cada una compuesta por `documento/` (informe UEA), `presentacion/` (diapositivas), `guion-video/` (guion cronometrado) y `evidencias/` (diagramas, matrices, scripts y capturas).

| Entrega / Bloque | Semanas sugeridas | Secciones de la guía cubiertas | Carpeta y alcance | Estado |
| :--- | :---: | :--- | :--- | :---: |
| **Preparación y escenario** | Semana 1 | Repositorio, guía oficial, hoja de ruta, **GAD Parroquial de Pungalá** y estructura `entregas/` | [`guia/`](guia/) · [`README.md`](README.md) | **Completado** |
| **Entrega 1 — Fundamentos y riesgos** | Semanas 2–6 | **Fases 1, 2 y 3** (1.1–1.5, 2.1–2.4, 3.1–3.4): entorno, activos CIA, estándares y matriz de riesgos | [`entregas/entrega-1-fundamentos-y-riesgos/`](entregas/entrega-1-fundamentos-y-riesgos/README.md) | **`[x]` Completada** |
| **Entrega 2 — Seguridad web** | Semanas 7–8 | **Fase 4** (4.1–4.7): arquitectura web, superficie de ataque, análisis OWASP en laboratorio y desarrollo seguro | [`entregas/entrega-2-seguridad-web/`](entregas/entrega-2-seguridad-web/README.md) | `[ ]` Pendiente |
| **Entrega 3 — Seguridad en bases de datos** | Semanas 9–10 | **Fase 5** (5.1–5.6): activos de BD, roles/mínimo privilegio, prevención SQLi, backups y hardening | [`entregas/entrega-3-seguridad-bases-datos/`](entregas/entrega-3-seguridad-bases-datos/README.md) | `[ ]` Pendiente |
| **Entrega 4 — Redes LAN/Wi-Fi + propuesta final** | Semanas 11–16 | **Fases 6, 7, 8 y 9** (6.1–6.6, 7.1–7.5, 8.1–8.4, 9.1–9.3): redes LAN/Wi-Fi, tráfico/logs, propuesta integral, informe final UEA y video (10–15 min) | [`entregas/entrega-4-redes-y-propuesta-final/`](entregas/entrega-4-redes-y-propuesta-final/README.md) | `[ ]` Pendiente |

---

## 6. Estructura Actual del Repositorio

```text
2627-SI-Wilmer-Quitio/
├── entregas/
│   ├── entrega-1-fundamentos-y-riesgos/
│   │   ├── documento/
│   │   │   └── informe-avance-1-uea.md               # Informe de avance 1 (formato UEA, APA 7)
│   │   ├── evidencias/
│   │   │   ├── diagrama-entorno-tecnologico.drawio   # Diagrama editable (Draw.io)
│   │   │   ├── diagrama-entorno-tecnologico.svg      # Diagrama vectorial listo para visualizar
│   │   │   ├── inventario-activos-cia.csv / .md      # Inventario y clasificación CIA (16 activos)
│   │   │   ├── matriz-riesgos.csv / .md              # Matriz 5×5 (12 riesgos) y priorización
│   │   │   └── tabla-activo-amenaza-control.md       # Tabla relacional (10 controles)
│   │   ├── guion-video/
│   │   │   └── guion-cronometrado-entrega-1.md       # Guion cronometrado (6 min)
│   │   ├── presentacion/
│   │   │   ├── presentacion-entrega-1.html           # Diapositivas interactivas (10 slides)
│   │   │   └── presentacion-entrega-1.md             # Esquema en Markdown
│   │   └── README.md                                 # Alcance completado: Fases 1, 2 y 3
│   ├── entrega-2-seguridad-web/
│   │   ├── documento/.gitkeep         # Informe de avance 2 (formato UEA)
│   │   ├── evidencias/.gitkeep        # Arquitectura web, capturas de lab y checklist OWASP
│   │   ├── guion-video/.gitkeep       # Guion cronometrado de exposición
│   │   ├── presentacion/.gitkeep      # Diapositivas de apoyo
│   │   └── README.md                  # Alcance: Fase 4
│   ├── entrega-3-seguridad-bases-datos/
│   │   ├── documento/.gitkeep         # Informe de avance 3 (formato UEA)
│   │   ├── evidencias/.gitkeep        # Scripts SQL, matrices de privilegios y capturas
│   │   ├── guion-video/.gitkeep       # Guion cronometrado de exposición
│   │   ├── presentacion/.gitkeep      # Diapositivas de apoyo
│   │   └── README.md                  # Alcance: Fase 5
│   └── entrega-4-redes-y-propuesta-final/
│       ├── documento/.gitkeep         # Informe final consolidado (formato UEA)
│       ├── evidencias/.gitkeep        # Simulaciones LAN/Wi-Fi, tráfico, diagrama final y enlace video
│       ├── guion-video/.gitkeep       # Guion cronometrado final (10–15 min)
│       ├── presentacion/.gitkeep      # Diapositivas finales del proyecto
│       └── README.md                  # Alcance: Fases 6, 7, 8 y 9
├── guia/
│   └── Guia_Practicas_01_Seguridad_Informatica.pdf   # Guía oficial UEA
└── README.md                                         # Análisis de la guía, estado y hoja de ruta
```
