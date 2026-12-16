# Graph Report - 2627-SI-Wilmer-Quitio  (2026-12-16)

## Corpus Check
- Corpus is ~16,409 words - fits in a single context window. You may not need a graph.

## Summary
- 148 nodes · 202 edges · 12 communities
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 19 edges (avg confidence: 0.93)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Hoja de Ruta y Entregas Incrementales
- Informe UEA — Amenazas y Activos
- Activos Críticos e Informe UEA
- Zona DMZ Web y Priorización
- VLAN Servidores, CIA y Ransomware
- Red LAN Segmentada y Wi-Fi
- Perímetro, VPN, Auth y Plataformas Estatales
- Diagrama Arquitectónico y Guion/Slides
- Nube, Continuidad y Riesgos Altos
- Matriz de Riesgos 5x5
- Estándares Normativos y Controles
- Contexto GAD Pungalá y Cierre

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01 — Seguridad Informática (UEA-L-UFPTI-015, 32 horas)` - 13 edges
2. `Informe de Prácticas Avance 1 (UEA) — Bloque 1: Fundamentos y Riesgos` - 13 edges
3. `Entrega 1 — Fundamentos y Riesgos (README de alcance, Completada)` - 8 edges
4. `GAD Parroquial Rural de Pungalá (Riobamba, Chimborazo; 26 comunidades, 6 áreas, 18-25 usuarios, 3925-5400 habitantes)` - 8 edges
5. `Proyecto 2627-SI-Wilmer-Quitio (Seguridad Informática UEA-L-UFPTI-015)` - 7 edges
6. `Entrega 4 — Redes LAN/Wi-Fi + Propuesta Final (README de alcance, Pendiente)` - 7 edges
7. `10 Medidas de seguridad física y lógica (Acceso físico, UPS, Backups 3-2-1, EDR, Parches, Contraseñas/MFA, Políticas, Logs, VLAN, Cifrado)` - 6 edges
8. `Matriz cuantitativa de riesgos 5x5 (12 escenarios R-01 a R-12)` - 6 edges
9. `Prioridad 2 — Corto Plazo (1–3 meses): R-05, R-06, R-07, R-08, R-09` - 6 edges
10. `Router / Firewall Perimetral Propuesto (ACL, Separación DMZ/LAN, Concentrador VPN, WAF, Logs)` - 6 edges

## Surprising Connections (you probably didn't know these)
- `Requisitos del Informe Final (Formato UEA y Norma APA 7ma. Edición <= 5 años)` --implements--> `Guía de Prácticas #01 — Seguridad Informática (UEA-L-UFPTI-015, 32 horas)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Informe de Prácticas Avance 1 (UEA) — Bloque 1: Fundamentos y Riesgos` --implements--> `Fase 1: Caracterización del entorno organizacional y activos de información (1.1-1.5)`  [EXTRACTED]
  entregas/entrega-1-fundamentos-y-riesgos/documento/informe-avance-1-uea.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Informe de Prácticas Avance 1 (UEA) — Bloque 1: Fundamentos y Riesgos` --implements--> `Fase 2: Análisis de fundamentos, modelos y estándares de seguridad informática (2.1-2.4)`  [EXTRACTED]
  entregas/entrega-1-fundamentos-y-riesgos/documento/informe-avance-1-uea.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Informe de Prácticas Avance 1 (UEA) — Bloque 1: Fundamentos y Riesgos` --implements--> `Fase 3: Gestión del riesgo, amenazas y vulnerabilidades (3.1-3.4)`  [EXTRACTED]
  entregas/entrega-1-fundamentos-y-riesgos/documento/informe-avance-1-uea.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 2 — Seguridad Web (README de alcance, Pendiente)` --references--> `Fase 4: Seguridad para sistemas web (4.1-4.7)`  [EXTRACTED]
  entregas/entrega-2-seguridad-web/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Marco normativo internacional y ecuatoriano aplicado al GAD Parroquial Rural de Pungalá** — entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_gad_parroquial_rural_pungala, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_iso_27001_2022, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_iso_27002_2022, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_iso_27005_2022, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_nist_csf_2_0, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_egsi_v3_0, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_lopdp [EXTRACTED 1.00]
- **Plan incremental de 4 entregas cubriendo las 9 fases de la Guía de Prácticas #01** — readme_proyecto_2627_si, readme_entrega_1, readme_entrega_2, readme_entrega_3, readme_entrega_4, guia_guia_practicas_01_seguridad_informatica_doc [EXTRACTED 1.00]
- **7 Activos críticos (CIA = 9) del GAD Parroquial Rural de Pungalá** — entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_act_03_servidor_archivos, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_act_05_bd_ciudadana, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_act_06_bd_financiera, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_act_08_sistema_tramites, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_act_09_sistema_autenticacion, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_act_14_correo_nube, entregas_entrega_1_fundamentos_y_riesgos_documento_informe_avance_1_uea_act_15_accesos_estatales [EXTRACTED 1.00]
- **Grupo de Riesgos Críticos (Prioridad 1 — Atención Inmediata 0–30 días)** — entregas_entrega_1_fundamentos_y_riesgos_evidencias_matriz_riesgos_r_01, entregas_entrega_1_fundamentos_y_riesgos_evidencias_matriz_riesgos_r_02, entregas_entrega_1_fundamentos_y_riesgos_evidencias_matriz_riesgos_r_03, entregas_entrega_1_fundamentos_y_riesgos_evidencias_matriz_riesgos_r_04, entregas_entrega_1_fundamentos_y_riesgos_evidencias_matriz_riesgos_prioridad_1_inmediata [EXTRACTED 1.00]
- **Arquitectura de Segmentación Perimetral, DMZ y 5 VLAN del GAD Pungalá** — entregas_entrega_1_fundamentos_y_riesgos_evidencias_diagrama_entorno_tecnologico_router_firewall_perimetral, entregas_entrega_1_fundamentos_y_riesgos_evidencias_diagrama_entorno_tecnologico_zona_dmz, entregas_entrega_1_fundamentos_y_riesgos_evidencias_diagrama_entorno_tecnologico_switch_principal_act_11, entregas_entrega_1_fundamentos_y_riesgos_evidencias_diagrama_entorno_tecnologico_vlan_10_servidores, entregas_entrega_1_fundamentos_y_riesgos_evidencias_diagrama_entorno_tecnologico_vlan_20_administracion, entregas_entrega_1_fundamentos_y_riesgos_evidencias_diagrama_entorno_tecnologico_vlan_30_tecnica_atencion, entregas_entrega_1_fundamentos_y_riesgos_evidencias_diagrama_entorno_tecnologico_vlan_40_ssid_corp, entregas_entrega_1_fundamentos_y_riesgos_evidencias_diagrama_entorno_tecnologico_vlan_50_ssid_invitados [EXTRACTED 1.00]
- **Activos Críticos con Puntaje Máximo CIA (9/9 — 43.8 % del inventario)** — entregas_entrega_1_fundamentos_y_riesgos_evidencias_inventario_activos_cia_act_03, entregas_entrega_1_fundamentos_y_riesgos_evidencias_inventario_activos_cia_act_05, entregas_entrega_1_fundamentos_y_riesgos_evidencias_inventario_activos_cia_act_06, entregas_entrega_1_fundamentos_y_riesgos_evidencias_inventario_activos_cia_act_08, entregas_entrega_1_fundamentos_y_riesgos_evidencias_inventario_activos_cia_act_09, entregas_entrega_1_fundamentos_y_riesgos_evidencias_inventario_activos_cia_act_14, entregas_entrega_1_fundamentos_y_riesgos_evidencias_inventario_activos_cia_act_15 [EXTRACTED 1.00]

## Communities (12 total, 0 thin omitted)

### Community 0 - "Hoja de Ruta y Entregas Incrementales"
Cohesion: 0.11
Nodes (26): Entrega 1 — Fundamentos y Riesgos (README de alcance, Completada), Entregables Bloque 1 (informe UEA, presentación HTML/MD, guion 6 min, diagrama SVG/Draw.io, inventario CIA, tabla relacional, matriz 5x5), Entrega 2 — Seguridad Web (README de alcance, Pendiente), Análisis OWASP, arquitectura web, superficie de ataque y controles de desarrollo seguro, Entrega 3 — Seguridad en Bases de Datos (README de alcance, Pendiente), Control de acceso mínimo privilegio, prevención SQLi, backups y hardening de BD, Entrega 4 — Redes LAN/Wi-Fi + Propuesta Final (README de alcance, Pendiente), Propuesta integral de seguridad informática (13 elementos obligatorios) e Informe Final UEA (+18 more)

### Community 1 - "Informe UEA — Amenazas y Activos"
Cohesion: 0.10
Nodes (23): ACT-05: Base de datos ciudadana de trámites y beneficiarios (CIA: 9, Crítico), ACT-08: Sistema web de trámites y solicitudes parroquiales (CIA: 9, Crítico), ACT-11: Red LAN cableada (router, firewall, switches) (CIA: 8, Alto), ACT-12: Red inalámbrica Wi-Fi institucional e invitados (CIA: 7, Alto), ACT-13: Laptops de técnicos de campo y móviles (CIA: 7, Alto), ACT-14: Correo electrónico institucional y respaldos nube (CIA: 9, Crítico), ACT-16: Cuarto de comunicaciones (rack, UPS y respaldos) (CIA: 7, Alto), 11 Amenazas internas y externas (Malware/Ransomware, Phishing, Accesos no autorizados, Pérdida info, Robo credenciales, Ing. social, Errores, Fallas config, Ataques web, Ataques BD, Interceptación Wi-Fi) (+15 more)

### Community 2 - "Activos Críticos e Informe UEA"
Cohesion: 0.14
Nodes (13): ACT-01: Estaciones de trabajo administrativas (CIA: 6, Medio), ACT-02: Equipos de ventanilla y atención ciudadana (CIA: 7, Alto), ACT-03: Servidor local de archivos y gestión documental (CIA: 9, Crítico), ACT-04: Servidor web y de aplicaciones institucionales (CIA: 8, Alto), ACT-06: Base de datos financiera, presupuestaria y TH (CIA: 9, Crítico), ACT-07: Portal web institucional y transparencia LOTAIP (CIA: 7, Alto), ACT-09: Sistema de autenticación y directorio de usuarios (CIA: 9, Crítico), ACT-10: Expedientes físicos y digitales sensibles y contratos (CIA: 8, Alto) (+5 more)

### Community 3 - "Zona DMZ Web y Priorización"
Cohesion: 0.20
Nodes (12): Cuarto de Comunicaciones (ACT-16: Rack con cerradura, bitácora, UPS, discos offline), Zona DMZ — Servicios Web (Servidor Web/Apps ACT-04, LOTAIP ACT-07, Trámites ACT-08), ACT-04: Servidor web y de aplicaciones institucionales — Alto (8), ACT-07: Portal web institucional y transparencia (LOTAIP) — Alto (7), ACT-08: Sistema web de trámites y solicitudes parroquiales — Crítico (9), ACT-16: Cuarto de comunicaciones (rack, UPS y medios de respaldo) — Alto (7), R-04: Ataques a servicios web XSS / explotación CMS (P×I=16, Crítico), R-11: Fallas de configuración y servicios expuestos SSH/RDP (P×I=9, Medio) (+4 more)

### Community 4 - "VLAN Servidores, CIA y Ransomware"
Cohesion: 0.26
Nodes (13): Política Firewall DMZ → VLAN 10 (Solo puerto BD autorizado, mínimo privilegio, consultas preparadas), VLAN 10 — Servidores y Datos Crítica (ACT-03, ACT-05/06, ACT-09), ACT-03: Servidor local de archivos y gestión documental — Crítico (9), ACT-05: Base de datos ciudadana de trámites y beneficiarios — Crítico (9), ACT-06: Base de datos financiera, presupuestaria y talento humano — Crítico (9), Inventario y Clasificación de Activos de Información (Criterios CIA), Escala de Valoración CIA (1-3 por dimensión, puntaje 3-9), R-01: Malware / Ransomware en servidor archivos y BD (P×I=20, Crítico) (+5 more)

### Community 5 - "Red LAN Segmentada y Wi-Fi"
Cohesion: 0.21
Nodes (13): Red Inalámbrica Wi-Fi (ACT-12) y Punto de Acceso Empresarial (AP, sin WPS), Switch Principal Administrable — Red LAN (ACT-11, Segmentación VLAN y Port Security), VLAN 20 — Administración (ACT-01: Presidencia, Vocalías, Secretaría, Financiero), VLAN 30 — Técnica y Atención (ACT-02: Planificación, Obras, Desarrollo Social, Ventanilla), VLAN 40 — SSID: GAD-Pungala-Corp (WPA2-AES / WPA3, equipos institucionales), VLAN 50 — SSID: GAD-Pungala-Invitados (Client Isolation, sin acceso a LAN ni servidores), ACT-01: Estaciones de trabajo administrativas (PCs de oficina) — Medio (6), ACT-02: Equipos de ventanilla y atención ciudadana — Alto (7) (+5 more)

### Community 6 - "Perímetro, VPN, Auth y Plataformas Estatales"
Cohesion: 0.24
Nodes (11): Ciudadanos (26 Comunidades) — Portal LOTAIP y Trámites en Línea (HTTPS / TLS 1.3), Plataformas Estatales (ACT-15): SERCOP, eSIGEF, Quipux, Contraloría (MFA), Router / Firewall Perimetral Propuesto (ACL, Separación DMZ/LAN, Concentrador VPN, WAF, Logs), Técnicos de Campo (ACT-13): Pungalá/Alao/Puruhay (BitLocker + Túnel VPN), ACT-09: Sistema de autenticación y directorio de usuarios — Crítico (9), ACT-13: Laptops de técnicos de campo y móviles institucionales — Alto (7), ACT-15: Accesos a plataformas estatales (SERCOP, eSIGEF, Quipux) — Crítico (9), R-02: Phishing y robo de credenciales en Autenticación y SERCOP/eSIGEF/Quipux (P×I=20, Crítico) (+3 more)

### Community 7 - "Diagrama Arquitectónico y Guion/Slides"
Cohesion: 0.22
Nodes (10): Controles Transversales de Seguridad y Cumplimiento (ISO 27001/27002:2022, NIST CSF 2.0, EGSI v3.0, LOPDP), Diagrama General del Entorno Tecnológico — GAD Parroquial Rural de Pungalá (SVG), Zona Externa — Internet, Ciudadanía y Servicios en la Nube, Guion Cronometrado de Video — Entrega 1 (6 minutos exactos), Escena 1 (00:00–00:35, 35 s): Saludo y Presentación, Escena 4 (02:15–03:05, 50 s): Diagrama General del Entorno Tecnológico, Presentación Interactiva HTML — Entrega 1: Fundamentos y Riesgos (10 diapositivas), Presentación de Apoyo (Markdown) — Entrega 1: Fundamentos y Riesgos (+2 more)

### Community 8 - "Nube, Continuidad y Riesgos Altos"
Cohesion: 0.24
Nodes (9): Nube Institucional (ACT-14): Correo SPF/DKIM/DMARC y Respaldos Cifrados 3-2-1, ACT-10: Expedientes físicos y digitales con datos personales y contratos — Alto (8), ACT-11: Red LAN cableada institucional (router, firewall, switches) — Alto (8), ACT-14: Correo electrónico institucional y respaldos en la nube — Crítico (9), R-05: Accesos no autorizados y movimiento lateral en red LAN (P×I=12, Alto), R-07: Pérdida de información por error o corte eléctrico (P×I=12, Alto), R-08: Ingeniería social y suplantación en correo institucional (P×I=12, Alto), Control 5: Segmentación VLAN, ACL en firewall, deshabilitar puertos y port security (ISO 27002 A.8.22) (+1 more)

### Community 9 - "Matriz de Riesgos 5x5"
Cohesion: 0.60
Nodes (5): Matriz de Riesgos y Priorización de Tratamiento, Metodología de Evaluación de Riesgos 5 × 5 (P × I), Escena 6 (03:55–05:15, 80 s): Amenazas, Atacantes y Matriz de Riesgos, Slide 7 (HTML): 11 Amenazas Identificadas y 7 Perfiles de Atacantes (Fase 3.1–3.2), Slide 8 (HTML): Matriz Cuantitativa de Riesgos 5 × 5 (Fase 3.3)

### Community 10 - "Estándares Normativos y Controles"
Cohesion: 0.60
Nodes (5): Tabla Relacional: Activo, Amenaza, Vulnerabilidad, Impacto y Control Recomendado (Actividad 2.4), Escena 5 (03:05–03:55, 50 s): Fundamentos, Estándares y Controles, Alineación Normativa: ISO/IEC 27001/27002/27005:2022, NIST CSF 2.0 (2024), EGSI v3.0 (2024) y LOPDP (2023), Slide 5 (HTML): Fundamentos, Modelos y Estándares Aplicados (Fase 2.1–2.2), Slide 6 (HTML): Medidas de Seguridad Física y Lógica + Controles Clave (Fase 2.3–2.4)

### Community 11 - "Contexto GAD Pungalá y Cierre"
Cohesion: 0.50
Nodes (4): Escena 2 (00:35–01:25, 50 s): Contexto Organizacional y Enfoque Ético, Escena 7 (05:15–06:00, 45 s): Conclusiones y Cierre, Slide 2 (HTML): Contexto Organizacional — GAD Parroquial de Pungalá (Fase 1.1–1.2), Slide 10 (HTML): Conclusiones y Próximo Paso — Entrega 2 Seguridad Web (Fase 4)

## Knowledge Gaps
- **41 isolated node(s):** `Universidad Estatal Amazónica (UEA) — Ingeniería en Telecomunicaciones e Informática`, `Requisitos del Informe Final (Formato UEA y Norma APA 7ma. Edición <= 5 años)`, `Entrega 1 — Fundamentos y riesgos (Semanas 2-6, Fases 1-3, Completada)`, `Entrega 2 — Seguridad web (Semanas 7-8, Fase 4, Pendiente)`, `Entrega 3 — Seguridad en bases de datos (Semanas 9-10, Fase 5, Pendiente)` (+36 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 42 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Informe de Prácticas Avance 1 (UEA) — Bloque 1: Fundamentos y Riesgos` connect `Informe UEA — Amenazas y Activos` to `Hoja de Ruta y Entregas Incrementales`, `Activos Críticos e Informe UEA`?**
  _High betweenness centrality (0.114) - this node is a cross-community bridge._
- **What connects `Universidad Estatal Amazónica (UEA) — Ingeniería en Telecomunicaciones e Informática`, `Requisitos del Informe Final (Formato UEA y Norma APA 7ma. Edición <= 5 años)`, `Entrega 1 — Fundamentos y riesgos (Semanas 2-6, Fases 1-3, Completada)` to the rest of the system?**
  _41 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Hoja de Ruta y Entregas Incrementales` be split into smaller, more focused modules?**
  _Cohesion score 0.1076923076923077 - nodes in this community are weakly interconnected._
- **Why does `GAD Parroquial Rural de Pungalá (Riobamba, Chimborazo; 26 comunidades, 6 áreas, 18-25 usuarios, 3925-5400 habitantes)` connect `Activos Críticos e Informe UEA` to `Informe UEA — Amenazas y Activos`?**
  _High betweenness centrality (0.061) - this node is a cross-community bridge._
- **Should `Informe UEA — Amenazas y Activos` be split into smaller, more focused modules?**
  _Cohesion score 0.10276679841897234 - nodes in this community are weakly interconnected._
- **Why does `Slide 9 (HTML): Priorización y Estrategia de Tratamiento (Fase 3.4)` connect `Zona DMZ Web y Priorización` to `Nube, Continuidad y Riesgos Altos`, `Matriz de Riesgos 5x5`?**
  _High betweenness centrality (0.059) - this node is a cross-community bridge._
- **Should `Activos Críticos e Informe UEA` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._