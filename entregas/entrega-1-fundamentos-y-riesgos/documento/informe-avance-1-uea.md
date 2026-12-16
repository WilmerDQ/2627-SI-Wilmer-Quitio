# UNIVERSIDAD ESTATAL AMAZÓNICA (UEA)
## INFORME DE PRÁCTICAS DEL COMPONENTE PRÁCTICO – EXPERIMENTAL (AVANCE 1)

| Campo | Detalle |
| :--- | :--- |
| **Unidad de Organización Curricular** | Profesional |
| **Carrera** | Ingeniería en Telecomunicaciones e Informática |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **N.° de Práctica / Avance** | Guía de Prácticas #01 — **Entrega 1 (Bloque 1: Fundamentos y Riesgos)** |
| **Título de la Práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de Práctica** | Prácticas Experimentales de Escritorio |
| **Estudiante** | Wilmer Quitio |
| **Escenario Organizacional** | **GAD Parroquial Rural de Pungalá** (cantón Riobamba, provincia de Chimborazo, Ecuador) — *escenario controlado de escritorio* |
| **Fases cubiertas en este avance** | Fase 1 (1.1–1.5), Fase 2 (2.1–2.4) y Fase 3 (3.1–3.4) |

---

## 1. Introducción

La protección de los activos de información constituye un pilar estratégico para la continuidad operativa y la confianza ciudadana en las instituciones públicas ecuatorianas. A medida que los gobiernos locales incorporan servicios digitales, portales de transparencia, repositorios documentales y conectividad institucional para gestionar trámites y recursos públicos, también se amplía su superficie de exposición frente a amenazas como ransomware, phishing, robo de credenciales, fallas de configuración y accesos no autorizados.

En el plano internacional, la familia de normas **ISO/IEC 27001:2022** e **ISO/IEC 27002:2022** establece los requisitos y controles de referencia para implantar un Sistema de Gestión de Seguridad de la Información (SGSI) orientado a preservar la confidencialidad, integridad y disponibilidad de los activos organizacionales (ISO & IEC, 2022a, 2022b). De forma complementaria, la norma **ISO/IEC 27005:2022** proporciona lineamientos metodológicos específicos para identificar amenazas, vulnerabilidades, probabilidades e impactos en la gestión del riesgo de seguridad de la información (ISO & IEC, 2022c). Por su parte, el **NIST Cybersecurity Framework (CSF) 2.0** incorpora la gobernanza (*Govern*) como función transversal junto a *Identificar, Proteger, Detectar, Responder y Recuperar*, facilitando su adopción por organizaciones de cualquier tamaño, incluidas entidades locales con recursos tecnológicos limitados (NIST, 2024).

En el contexto normativo ecuatoriano, el Ministerio de Telecomunicaciones y de la Sociedad de la Información (MINTEL) expidió en 2024 la versión 3.0 del **Esquema Gubernamental de Seguridad de la Información (EGSI)** mediante el Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003, alineando el marco estatal directamente con ISO/IEC 27001:2022 e ISO/IEC 27002:2022 (MINTEL, 2024). Paralelamente, el **Reglamento General de la Ley Orgánica de Protección de Datos Personales (LOPDP)** exige a los responsables del tratamiento realizar análisis de riesgos e implementar medidas técnicas y organizativas proporcionales al nivel de exposición de los datos ciudadanos (Presidencia de la República del Ecuador, 2023).

El presente informe corresponde a la **Entrega 1 (Bloque 1: Fundamentos y Riesgos)** de la Guía de Prácticas #01 y tiene como propósito caracterizar el entorno organizacional y los activos de información de un escenario controlado modelado a partir del **Gobierno Autónomo Descentralizado (GAD) Parroquial Rural de Pungalá**, analizar los fundamentos, estándares y controles físicos y lógicos aplicables, y formular una matriz de riesgos priorizada que servirá de base para las siguientes entregas incrementales (seguridad web, bases de datos y redes LAN/Wi-Fi).

---

## 2. Desarrollo

### 2.1 Escenario de Aprendizaje y Delimitación Ética

Las actividades se desarrollaron bajo la modalidad de **prácticas experimentales de escritorio** tomando como referencia institucional al **GAD Parroquial Rural de Pungalá**, ubicado al sureste del cantón Riobamba, provincia de Chimborazo, Ecuador (aproximadamente a 19–26 km de la ciudad de Riobamba, zona conocida como la *Puerta al Oriente*). Su jurisdicción abarca la cabecera parroquial y **26 comunidades** distribuidas en tres sectores principales: **Pungalá** (zona baja), **Alao** y **Puruhay**.

En cumplimiento estricto de los principios éticos, académicos y legales establecidos en la Guía de Prácticas #01, toda la caracterización tecnológica, la arquitectura de red y la evaluación de riesgos descritas en este documento corresponden a un **escenario organizacional controlado y modelado con fines exclusivamente académicos**, construido a partir de la estructura administrativa y competencias públicas reales de un GAD parroquial rural. **No se han realizado escaneos, pruebas técnicas ni recopilación intrusiva sobre sistemas reales de la institución.**

---

### 2.2 Fase 1 — Caracterización del Entorno Organizacional y Activos de Información

#### 1.1 Selección del entorno organizacional
Se seleccionó una entidad pública local: el **Gobierno Autónomo Descentralizado (GAD) Parroquial Rural de Pungalá**, encargado de gestionar la planificación territorial, infraestructura rural, desarrollo productivo-ambiental y articulación comunitaria de sus 26 comunidades.

#### 1.2 Contexto general de la organización
- **Nombre de la organización (escenario controlado):** GAD Parroquial Rural de Pungalá.
- **Actividad principal:** Gestión pública parroquial conforme a las competencias exclusivas del COOTAD: formulación del Plan de Desarrollo y Ordenamiento Territorial (PDOT), mantenimiento de infraestructura física y vialidad rural en coordinación interinstitucional, fomento productivo agropecuario/lácteo y turístico, conservación de fuentes hídricas (zona Maguazo–Alao) y cooperación social/cultural.
- **Número aproximado de usuarios:**
  - *Usuarios internos (modelo de oficina parroquial):* entre **18 y 25 colaboradores** (autoridades de la Junta Parroquial, personal administrativo-financiero, técnicos de proyectos y promotores comunitarios).
  - *Población beneficiaria externa:* entre **3,925 y 5,400 habitantes** (según registros censales y proyecciones locales) distribuidos en la cabecera parroquial y las 26 comunidades.
- **Áreas o departamentos:**
  1. Presidencia y Junta Parroquial (Vocalías).
  2. Secretaría y Tesorería / Atención Ciudadana.
  3. Unidad Financiera, Presupuesto y Talento Humano.
  4. Unidad de Planificación, Infraestructura y Obras Rurales.
  5. Desarrollo Productivo, Ambiental y Gestión Social.
  6. Soporte de Tecnologías de la Información (TI / gestión técnica tercerizada o compartida).
- **Servicios tecnológicos utilizados:** Ofimática institucional, correo electrónico oficial, almacenamiento compartido de actas y expedientes, acceso a internet en sede parroquial, conectividad móvil para levantamientos en campo y publicación de transparencia (LOTAIP).
- **Sistemas de información principales:** Portal web institucional y de transparencia (LOTAIP), sistema de recepción y seguimiento de trámites ciudadanos, repositorio documental de actas/convenios, sistema contable-presupuestario interno y acceso a plataformas estatales obligatorias (**SERCOP**, **eSIGEF/Contraloría** y **Quipux**).
- **Conectividad interna y externa:** Red LAN cableada en la sede de la cabecera parroquial, red inalámbrica Wi-Fi para funcionarios y visitantes, enlace ISP hacia internet (con retos propios de estabilidad eléctrica y conectividad en zona rural) y acceso remoto eventual de técnicos en campo.
- **Necesidades de protección de la información:** Salvaguardar datos personales de beneficiarios y comuneros (cumplimiento LOPDP), garantizar integridad de registros presupuestarios y contractuales auditables por la Contraloría, asegurar disponibilidad del portal LOTAIP y trámites, y prevenir interrupciones ante ransomware o cortes eléctricos.

#### 1.3 Identificación de los principales activos de información
Se inventariaron **16 activos críticos y operativos** (`ACT-01` a `ACT-16`) cubriendo las nueve categorías requeridas por la guía: equipos informáticos (`ACT-01`, `ACT-02`), servidores (`ACT-03`, `ACT-04`), bases de datos (`ACT-05`, `ACT-06`), aplicaciones web (`ACT-07`, `ACT-08`), sistemas de autenticación (`ACT-09`), información sensible (`ACT-10`), redes LAN e inalámbricas (`ACT-11`, `ACT-12`), dispositivos móviles (`ACT-13`), servicios en la nube (`ACT-14`, `ACT-15`) e infraestructura física de soporte (`ACT-16`).

#### 1.4 Clasificación de activos según criterios CIA
Cada activo se evaluó en **Confidencialidad (C)**, **Integridad (I)** y **Disponibilidad (D)** con una escala de `1` (Bajo), `2` (Medio) y `3` (Alto), obteniendo un puntaje acumulado (`3–9`). El detalle completo y archivo editable se encuentran en [`evidencias/inventario-activos-cia.md`](../evidencias/inventario-activos-cia.md) y [`evidencias/inventario-activos-cia.csv`](../evidencias/inventario-activos-cia.csv).

| ID | Activo | Categoría | C | I | D | Puntaje | Criticidad |
| :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| ACT-01 | Estaciones de trabajo administrativas | Equipos informáticos | 2 | 2 | 2 | 6 | Medio |
| ACT-02 | Equipos de ventanilla y atención ciudadana | Equipos informáticos | 2 | 2 | 3 | 7 | Alto |
| ACT-03 | Servidor local de archivos y gestión documental | Servidores | 3 | 3 | 3 | 9 | **Crítico** |
| ACT-04 | Servidor web y de aplicaciones institucionales | Servidores | 2 | 3 | 3 | 8 | Alto |
| ACT-05 | Base de datos ciudadana de trámites y beneficiarios | Bases de datos | 3 | 3 | 3 | 9 | **Crítico** |
| ACT-06 | Base de datos financiera, presupuestaria y TH | Bases de datos | 3 | 3 | 3 | 9 | **Crítico** |
| ACT-07 | Portal web institucional y transparencia (LOTAIP) | Aplicaciones web | 1 | 3 | 3 | 7 | Alto |
| ACT-08 | Sistema web de trámites y solicitudes parroquiales | Aplicaciones web | 3 | 3 | 3 | 9 | **Crítico** |
| ACT-09 | Sistema de autenticación y directorio de usuarios | Sistemas de autenticación | 3 | 3 | 3 | 9 | **Crítico** |
| ACT-10 | Expedientes físicos y digitales sensibles y contratos | Información sensible | 3 | 3 | 2 | 8 | Alto |
| ACT-11 | Red LAN cableada (router, firewall, switches) | Redes LAN e inalámbricas | 2 | 3 | 3 | 8 | Alto |
| ACT-12 | Red inalámbrica Wi-Fi institucional e invitados | Redes LAN e inalámbricas | 3 | 2 | 2 | 7 | Alto |
| ACT-13 | Laptops de técnicos de campo y móviles | Dispositivos móviles | 3 | 2 | 2 | 7 | Alto |
| ACT-14 | Correo electrónico institucional y respaldos nube | Servicios en la nube | 3 | 3 | 3 | 9 | **Crítico** |
| ACT-15 | Accesos a plataformas estatales (SERCOP/eSIGEF/Quipux) | Servicios en la nube | 3 | 3 | 3 | 9 | **Crítico** |
| ACT-16 | Cuarto de comunicaciones (rack, UPS y respaldos) | Infraestructura física | 2 | 2 | 3 | 7 | Alto |

#### 1.5 Diagrama general del entorno tecnológico
Se elaboró el diagrama arquitectónico del escenario controlado en formato vectorial (`.svg`) y formato editable de **Draw.io** (`.drawio`), integrando usuarios, áreas, zona DMZ web, red LAN segmentada por VLAN, red inalámbrica corporativa y de invitados, servidores, bases de datos, técnicos de campo vía VPN, servicios estatales/nube y controles de seguridad propuestos:

![Diagrama general del entorno tecnológico del GAD Parroquial de Pungalá](../evidencias/diagrama-entorno-tecnologico.svg)

*Fuente editable:* [`evidencias/diagrama-entorno-tecnologico.drawio`](../evidencias/diagrama-entorno-tecnologico.drawio)

---

### 2.3 Fase 2 — Análisis de Fundamentos, Modelos y Estándares de Seguridad Informática

#### 2.1 Conceptos básicos aplicados al GAD Parroquial de Pungalá
1. **Confidencialidad:** Garantizar que datos personales de comuneros, cédulas, padrones de grupos vulnerables, nómina y credenciales de plataformas estatales solo sean accesibles por funcionarios autorizados.
2. **Integridad:** Asegurar que presupuestos, actas de la Junta Parroquial, contratos de obra y publicaciones LOTAIP no sean alterados sin autorización ni corrompidos por errores o ataques.
3. **Disponibilidad:** Mantener operativos la atención en ventanilla, el portal web, el correo oficial y las copias de respaldo incluso ante cortes eléctricos rurales o incidentes de malware.
4. **Autenticación:** Verificar de forma robusta la identidad de cada funcionario y técnico de campo antes de otorgar acceso a estaciones, bases de datos o portales estatales mediante credenciales individuales y **MFA**.
5. **Autorización:** Aplicar el principio de mínimo privilegio por rol (p. ej., ventanilla registra trámites pero no modifica registros financieros ni administra servidores).
6. **Trazabilidad:** Mantener registros de auditoría (logs) que permitan reconstruir quién accedió, modificó o eliminó información en servidores, bases de datos y equipos de red.
7. **No repudio:** Vincular de manera verificable las acciones administrativas, oficios electrónicos (Quipux) y transacciones de contratación pública con la identidad del funcionario responsable.
8. **Continuidad de servicios:** Disponer de respaldo eléctrico (UPS), copias de seguridad 3-2-1 verificadas y procedimientos básicos de recuperación para restablecer la operación tras fallas o incidentes.

#### 2.2 Relación con modelos y estándares de seguridad
- **ISO/IEC 27001:2022:** Proporciona la estructura del SGSI (contexto, liderazgo, planificación, evaluación de riesgos, soporte, operación y mejora continua) adaptable a una entidad parroquial (ISO & IEC, 2022a).
- **ISO/IEC 27002:2022:** Organiza 93 controles en cuatro bloques (*organizacionales, personas, físicos y tecnológicos*) que aterrizan directamente las medidas de acceso, respaldos, red y desarrollo seguro del GAD (ISO & IEC, 2022b).
- **Marco de Ciberseguridad NIST CSF 2.0 (2024):** Permite estructurar la estrategia del GAD en seis funciones prácticas: *Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar* (NIST, 2024).
- **Buenas prácticas de gestión de riesgos (ISO/IEC 27005:2022):** Sustenta la identificación sistemática de activos, amenazas, vulnerabilidades y priorización cuantitativa de riesgos (ISO & IEC, 2022c).
- **Políticas internas y marco nacional (EGSI v3.0 y LOPDP):** Permite alinear las políticas internas del GAD con el EGSI v3.0 emitido por el MINTEL en 2024 y con los requisitos de protección de datos ciudadanos del Reglamento de la LOPDP (MINTEL, 2024; Presidencia de la República del Ecuador, 2023).

#### 2.3 Medidas de seguridad física y lógica aplicables al caso
- **Control de acceso físico:** Gabinete/rack cerrado con llave, bitácora de ingreso al cuarto de comunicaciones y restricción de áreas administrativas frente a zonas de atención ciudadana.
- **Protección de equipos:** UPS dimensionados para servidores y equipos de red, supresores de picos frente a fluctuaciones eléctricas rurales y etiquetado/inventario físico de hardware.
- **Copias de seguridad:** Estrategia **3-2-1** (3 copias, 2 soportes distintos, 1 fuera de sitio en nube cifrada y 1 copia offline inmutable) con pruebas periódicas de restauración.
- **Antivirus o EDR:** Protección antimalware centralizada y actualizada en todas las estaciones, laptops de campo y servidores.
- **Actualización de sistemas:** Ventana mensual de parches para sistemas operativos, navegadores, ofimática, CMS web y firmware de router/switches/AP.
- **Gestión de contraseñas:** Longitud mínima de 12–14 caracteres, prohibición de contraseñas compartidas, uso de gestor institucional y activación obligatoria de **MFA**.
- **Políticas de usuarios:** Cuentas nominales individuales (sin privilegios de administrador local en estaciones), procedimiento formal de altas/bajas de personal y capacitación semestral antiphishing.
- **Registro de eventos:** Centralización básica de logs de autenticación, firewall, servidor web y bases de datos con retención mínima definida.
- **Segmentación de red:** División en VLAN (Servidores, Administración, Técnica/Atención, Wi-Fi Corporativo, Wi-Fi Invitados) y zona DMZ para servicios web.
- **Cifrado de información:** HTTPS/TLS 1.3 en servicios web, WPA2-AES/WPA3 en Wi-Fi, VPN para técnicos de campo, cifrado de disco completo en laptops y cifrado de respaldos sensibles.

#### 2.4 Tabla relacional activo–amenaza–vulnerabilidad–impacto–control
Se elaboró una tabla integral de 10 filas que vincula los activos críticos y operativos del GAD Parroquial de Pungalá con amenazas, vulnerabilidades, impactos y controles alineados a ISO/IEC 27002:2022 y NIST CSF 2.0. Consultar el detalle completo en [`evidencias/tabla-activo-amenaza-control.md`](../evidencias/tabla-activo-amenaza-control.md).

---

### 2.4 Fase 3 — Gestión del Riesgo, Amenazas y Vulnerabilidades

#### 3.1 Amenazas internas y externas identificadas
Se analizaron las **11 amenazas** contempladas en la guía en el contexto operativo del GAD:
1. **Malware (ransomware/troyanos):** Cifrado de archivos de actas, proyectos y bases de datos.
2. **Phishing:** Correos fraudulentos suplantando entidades estatales o proveedores para capturar credenciales.
3. **Accesos no autorizados:** Conexión indebida a la red interna o paneles administrativos sin permiso.
4. **Pérdida de información:** Borrado accidental, daño de discos duros o cortes de energía sin respaldo.
5. **Robo de credenciales:** Compromiso de cuentas de correo, directorio o plataformas SERCOP/eSIGEF/Quipux.
6. **Ingeniería social:** Engaño telefónico, presencial o por mensajería a personal de secretaría o tesorería.
7. **Errores humanos:** Envío de archivos sensibles a destinatarios equivocados o uso inseguro de memorias USB.
8. **Fallas de configuración:** Puertos abiertos innecesarios, claves por defecto en router/AP o permisos excesivos.
9. **Ataques a servicios web:** Explotación de vulnerabilidades OWASP (XSS, defacement, CMS desactualizado).
10. **Ataques a bases de datos:** Inyección SQL o extracción masiva de registros ciudadanos y financieros.
11. **Interceptación en redes inalámbricas:** Escucha o acceso no autorizado en una red Wi-Fi débil o sin segmentar.

#### 3.2 Caracterización de perfiles de posibles atacantes
1. **Usuario interno negligente:** Funcionario que, sin mala intención, abre adjuntos maliciosos, usa contraseñas simples o conecta USB personales infectados.
2. **Usuario interno malintencionado:** Colaborador o excolaborador con conocimiento interno que altera, extrae o sabotea información aprovechando permisos no revocados.
3. **Atacante externo:** Tercero sin vínculo laboral que intenta explotar servicios web expuestos o acceder a la red del GAD desde internet.
4. **Ciberdelincuente:** Actor motivado financieramente que despliega campañas de ransomware o robo de credenciales institucionales.
5. **Bot automatizado:** Software que escanea masivamente internet buscando servidores web, CMS o puertos administrativos vulnerables.
6. **Competidor desleal:** Actor interesado en obtener indebidamente información reservada de procesos de contratación o licitaciones locales.
7. **Actor oportunista:** Visitante o tercero cercano a la sede que aprovecha una red Wi-Fi mal protegida, un puerto libre o una laptop desatendida.

#### 3.3 Matriz básica de riesgos
Se construyó una matriz cuantitativa **5 × 5** con **12 escenarios de riesgo** (`R-01` a `R-12`) evaluando activo afectado, amenaza, perfil de atacante, vulnerabilidad, probabilidad, impacto, puntuación (`P × I`), nivel de riesgo y medida de tratamiento. El documento completo y su versión editable en CSV están disponibles en [`evidencias/matriz-riesgos.md`](../evidencias/matriz-riesgos.md) y [`evidencias/matriz-riesgos.csv`](../evidencias/matriz-riesgos.csv).

| Nivel de Riesgo (P × I) | Cantidad | Riesgos Identificados | Horizonte de Tratamiento |
| :--- | :-: | :--- | :--- |
| **Crítico (`15–25`)** | **4** (33.3 %) | `R-01` (20), `R-02` (20), `R-04` (16), `R-03` (15) | Atención inmediata (0–30 días) |
| **Alto (`10–14`)** | **5** (41.7 %) | `R-05` (12), `R-06` (12), `R-07` (12), `R-08` (12), `R-09` (12) | Corto plazo (1–3 meses) |
| **Medio (`5–9`)** | **3** (25.0 %) | `R-11` (9), `R-10` (8), `R-12` (8) | Mediano plazo (3–6 meses) |
| **Bajo (`1–4`)** | **0** (0.0 %) | — | Monitoreo rutinario |

#### 3.4 Priorización de riesgos y enfoque de controles
- **Atención inmediata (Prioridad 1 — Riesgos Críticos `R-01`, `R-02`, `R-04`, `R-03`):** Se priorizan porque un solo incidente de ransomware, robo de credenciales estatales o inyección SQL paralizaría la gestión parroquial y expondría datos protegidos por la LOPDP. Requieren **controles preventivos urgentes** (MFA, EDR, consultas preparadas, parches web y HTTPS/WAF) combinados con **controles correctivos** (copias offline 3-2-1) y **monitoreo** de accesos anómalos.
- **Corto plazo (Prioridad 2 — Riesgos Altos `R-05` a `R-09`):** Abordan vulnerabilidades estructurales de red, energía y operación en campo mediante **controles preventivos** (segmentación VLAN, Wi-Fi WPA2/WPA3 separado para invitados, cifrado BitLocker en laptops y protocolo de doble verificación) y **controles correctivos** (UPS y backups automáticos con versionado).
- **Mediano plazo (Prioridad 3 — Riesgos Medios `R-10`, `R-11`, `R-12`):** Consolidan la postura defensiva mediante **controles preventivos y de monitoreo continuo** (hardening de servicios, eliminación de privilegios locales en estaciones, restricción de USB y control físico/bitácora del rack).

---

## 3. Resultados

1. **Caracterización integral del escenario:** Se modeló de forma estructurada el entorno institucional del **GAD Parroquial Rural de Pungalá** (6 áreas operativas, 18–25 usuarios internos y 26 comunidades beneficiarias), identificando **16 activos de información**, de los cuales **7 son Críticos (43.8 %)** y **8 son Altos (50.0 %)**.
2. **Arquitectura de referencia documentada:** Se elaboró el diagrama general del entorno tecnológico en formato vectorial (`.svg`) y editable (`.drawio`), evidenciando la transición desde una red plana vulnerable hacia un esquema segmentado por **DMZ y 5 VLAN** con controles físicos, lógicos y perimetrales.
3. **Alineación normativa y catálogo de controles:** Se relacionaron los activos críticos del GAD con **ISO/IEC 27001/27002:2022**, **NIST CSF 2.0**, **EGSI v3.0 (MINTEL)** y **LOPDP**, construyendo una tabla de 10 asociaciones activo–amenaza–vulnerabilidad–impacto–control.
4. **Evaluación y priorización cuantitativa de riesgos:** La matriz 5 × 5 permitió identificar **12 riesgos clave**, evidenciando que el **75 %** se concentra en niveles **Crítico (33.3 %)** y **Alto (41.7 %)**, encabezados por ransomware (`20`), phishing/robo de credenciales (`20`), ataques web (`16`) e inyección SQL (`15`).

---

## 4. Conclusiones

- La caracterización de activos bajo criterios CIA demostró que los componentes más sensibles del GAD Parroquial de Pungalá no son únicamente los equipos físicos, sino las **bases de datos ciudadana y financiera, el repositorio documental, la autenticación y el acceso a plataformas estatales**, cuya protección impacta directamente el cumplimiento de la LOPDP y la continuidad de los servicios públicos parroquiales.
- La articulación de estándares internacionales vigentes (**ISO/IEC 27001/27002/27005:2022** y **NIST CSF 2.0**) con la normativa ecuatoriana (**EGSI v3.0** y **LOPDP**) permite diseñar medidas realistas, escalables y de alto impacto incluso para un gobierno parroquial rural con presupuesto tecnológico acotado.
- La matriz de riesgos evidenció que medidas de rápida adopción y bajo costo —como **MFA, respaldos 3-2-1 offline, segmentación VLAN, actualización de software, mínimo privilegio y capacitación antiphishing**— mitigan de forma directa los cuatro riesgos críticos identificados.
- Los hallazgos de esta Entrega 1 establecen la línea base técnica para la **Entrega 2 (Seguridad Web)**, donde se profundizará en la arquitectura web, superficie de ataque y pruebas controladas OWASP sobre el portal y sistema de trámites del escenario.

---

## 5. Bibliografía (Norma APA 7ma. Edición)

- International Organization for Standardization [ISO], & International Electrotechnical Commission [IEC]. (2022a). *ISO/IEC 27001:2022 — Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO. https://www.iso.org/standard/27001
- International Organization for Standardization [ISO], & International Electrotechnical Commission [IEC]. (2022b). *ISO/IEC 27002:2022 — Information security, cybersecurity and privacy protection — Information security controls*. ISO. https://www.iso.org/standard/75652.html
- International Organization for Standardization [ISO], & International Electrotechnical Commission [IEC]. (2022c). *ISO/IEC 27005:2022 — Information security, cybersecurity and privacy protection — Guidance on managing information security risks*. ISO. https://www.iso.org/standard/80585.html
- Ministerio de Telecomunicaciones y de la Sociedad de la Información [MINTEL]. (2024). *Acuerdo Ministerial Nro. MINTEL-MINTEL-2024-0003: Esquema Gubernamental de Seguridad de la Información (EGSI) versión 3.0*. Registro Oficial del Ecuador. https://www.telecomunicaciones.gob.ec/
- National Institute of Standards and Technology [NIST]. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29
- Presidencia de la República del Ecuador. (2023). *Decreto Ejecutivo Nro. 904: Reglamento General de la Ley Orgánica de Protección de Datos Personales*. Registro Oficial del Ecuador. https://www.gob.ec/

---

## 6. Anexos

- **Anexo 1:** Inventario y clasificación CIA de activos — [`inventario-activos-cia.md`](../evidencias/inventario-activos-cia.md) · [`inventario-activos-cia.csv`](../evidencias/inventario-activos-cia.csv)
- **Anexo 2:** Diagrama general del entorno tecnológico — [`diagrama-entorno-tecnologico.svg`](../evidencias/diagrama-entorno-tecnologico.svg) · [`diagrama-entorno-tecnologico.drawio`](../evidencias/diagrama-entorno-tecnologico.drawio)
- **Anexo 3:** Tabla relacional activo–amenaza–vulnerabilidad–impacto–control — [`tabla-activo-amenaza-control.md`](../evidencias/tabla-activo-amenaza-control.md)
- **Anexo 4:** Matriz de riesgos 5 × 5 y priorización — [`matriz-riesgos.md`](../evidencias/matriz-riesgos.md) · [`matriz-riesgos.csv`](../evidencias/matriz-riesgos.csv)
- **Anexo 5:** Presentación de apoyo — [`presentacion-entrega-1.html`](../presentacion/presentacion-entrega-1.html) · [`presentacion-entrega-1.md`](../presentacion/presentacion-entrega-1.md)
- **Anexo 6:** Guion cronometrado de video — [`guion-cronometrado-entrega-1.md`](../guion-video/guion-cronometrado-entrega-1.md)
