# Guion Cronometrado de Video — Entrega 1 (Fundamentos y Riesgos)

**Proyecto:** Esquema integral de seguridad informática — GAD Parroquial Rural de Pungalá  
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`) — Universidad Estatal Amazónica  
**Duración estimada:** **6 minutos exactos** *(avance parcial de la Entrega 1; en la Entrega 4 se integrará en el video final de 10–15 minutos)*  
**Material de apoyo en pantalla:** [`presentacion-entrega-1.html`](../presentacion/presentacion-entrega-1.html) y carpeta [`evidencias/`](../evidencias/)

---

## Preparación Previa a la Grabación
- Abrir `presentacion-entrega-1.html` en pantalla completa (`F11`).
- Tener abiertas en pestañas secundarias las evidencias (`diagrama-entorno-tecnologico.svg`, `inventario-activos-cia.csv` y `matriz-riesgos.md`) para mostrarlas brevemente durante la exposición.
- Verificar micrófono, buena iluminación y velocidad pausada (~130 palabras por minuto).

---

## Guion Escena por Escena

### Escena 1 — Saludo y Presentación (`00:00 – 00:35` · 35 s)
- **En pantalla:** Diapositiva 1 (Portada).
- **Narración:**
  > «Buenos días/tardes estimado docente y compañeros. Mi nombre es Wilmer Quitio, estudiante de la carrera de Ingeniería en Telecomunicaciones e Informática de la Universidad Estatal Amazónica. En este video presento la **Entrega 1: Fundamentos y Riesgos**, correspondiente al primer bloque de la Guía de Prácticas número 1 de la asignatura Seguridad Informática. El proyecto diseña un esquema integral de seguridad informática en un **entorno organizacional controlado**, modelado a partir del **Gobierno Autónomo Descentralizado Parroquial Rural de Pungalá**.»

---

### Escena 2 — Contexto Organizacional y Enfoque Ético (`00:35 – 01:25` · 50 s)
- **En pantalla:** Diapositiva 2 (Contexto del GAD Parroquial de Pungalá).
- **Narración:**
  > «El GAD Parroquial de Pungalá se ubica en el cantón Riobamba, provincia de Chimborazo, y atiende a la cabecera parroquial y a 26 comunidades rurales en los sectores Pungalá, Alao y Puruhay. En nuestro escenario controlado modelamos seis áreas administrativas y operativas con entre 18 y 25 usuarios internos que gestionan el portal de transparencia LOTAIP, trámites ciudadanos, documentación institucional y accesos a plataformas estatales como SERCOP, eSIGEF y Quipux. Es fundamental recalcar el principio ético de la guía: todo este análisis y arquitectura se realiza en un entorno controlado de escritorio, sin efectuar escaneos ni pruebas sobre sistemas reales de la entidad.»

---

### Escena 3 — Inventario y Clasificación CIA (`01:25 – 02:15` · 50 s)
- **En pantalla:** Diapositiva 3 (Tabla CIA) → mostrar 5 segundos el archivo `inventario-activos-cia.csv`.
- **Narración:**
  > «En la Fase 1 identificamos 16 activos de información distribuidos en las nueve categorías exigidas por la guía: equipos informáticos, servidores, bases de datos, aplicaciones web, autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube. Al evaluarlos bajo la tríada CIA —Confidencialidad, Integridad y Disponibilidad— en escala de 1 a 3, obtuvimos que el **43.8 por ciento son activos críticos** con puntaje máximo de 9 sobre 9. Destacan el servidor documental, las bases de datos ciudadana y financiera protegidas por la LOPDP, el sistema de trámites web, el directorio de autenticación y los accesos a plataformas estatales.»

---

### Escena 4 — Diagrama General del Entorno Tecnológico (`02:15 – 03:05` · 50 s)
- **En pantalla:** Diapositiva 4 (Diagrama SVG del entorno tecnológico). Señalar con el cursor cada zona mientras se explica.
- **Narración:**
  > «Para la actividad 1.5 diseñamos el diagrama general del entorno tecnológico en Draw.io y formato vectorial SVG. En la parte superior observamos la zona externa: los ciudadanos de las 26 comunidades accediendo mediante HTTPS, las plataformas estatales con autenticación multifactor, los respaldos cifrados en la nube y los técnicos de campo conectándose vía VPN con laptops cifradas. El tráfico pasa por un router y firewall perimetral que separa la zona DMZ del portal web respecto a la red LAN interna. Internamente, un switch administrable segmenta la infraestructura en VLAN: servidores críticos en la VLAN 10, administración en la VLAN 20, área técnica y ventanilla en la VLAN 30, y una red inalámbrica con SSID corporativo WPA2/WPA3 separado de una red aislada para invitados.»

---

### Escena 5 — Fundamentos, Estándares y Controles (`03:05 – 03:55` · 50 s)
- **En pantalla:** Diapositivas 5 y 6 (Principios, estándares y medidas físicas/lógicas).
- **Narración:**
  > «En la Fase 2 aterrizamos los ocho principios clave de la seguridad informática al GAD de Pungalá y alineamos el diseño con estándares vigentes publicados en los últimos cinco años: ISO/IEC 27001 y 27002 de 2022, ISO/IEC 27005 de 2022 para riesgos, el Marco de Ciberseguridad NIST CSF 2.0 de 2024, el Esquema Gubernamental de Seguridad de la Información EGSI versión 3.0 emitido por el MINTEL en 2024 y el Reglamento de la LOPDP de 2023. A partir de ello definimos medidas físicas —como cerradura y bitácora del rack, respaldo eléctrico UPS para cortes rurales y copias 3-2-1— y medidas lógicas como MFA, antivirus EDR, parches mensuales, cuentas sin privilegios de administrador y cifrado de datos, consolidadas en nuestra tabla relacional de diez controles.»

---

### Escena 6 — Amenazas, Atacantes y Matriz de Riesgos (`03:55 – 05:15` · 80 s)
- **En pantalla:** Diapositivas 7, 8 y 9 (Amenazas, Matriz 5×5 y Priorización). Mostrar brevemente `matriz-riesgos.md`.
- **Narración:**
  > «En la Fase 3 analizamos las once amenazas internas y externas y los siete perfiles de atacantes contemplados en la guía, integrándolos en una matriz cuantitativa 5 por 5 con doce escenarios de riesgo. Los resultados muestran que el 75 por ciento de los riesgos se concentran en niveles crítico y alto. Con prioridad uno —atención inmediata en los primeros 30 días— identificamos cuatro riesgos críticos: ransomware sobre servidores y bases de datos con puntuación 20, phishing y robo de credenciales estatales con 20, explotación de servicios web con 16 e inyección SQL sobre la base de datos ciudadana con 15. Para mitigarlos proponemos controles preventivos urgentes como MFA, EDR, consultas preparadas y actualización web, respaldados por controles correctivos como copias offline 3-2-1. En prioridad dos, a corto plazo, atendemos los cinco riesgos altos mediante segmentación VLAN, Wi-Fi de invitados aislado, UPS y cifrado de laptops de campo; y en prioridad tres consolidamos hardening, control físico y monitoreo continuo.»

---

### Escena 7 — Conclusiones y Cierre (`05:15 – 06:00` · 45 s)
- **En pantalla:** Diapositiva 10 (Conclusiones y transición a Entrega 2).
- **Narración:**
  > «En conclusión, esta primera entrega nos brinda una línea base técnica, normativa y cuantitativa para proteger la información del GAD Parroquial de Pungalá con controles realistas y de alto impacto. Toda la documentación, el informe en formato UEA con citas APA 7, el diagrama editable y las matrices en CSV se encuentran organizados en el repositorio de GitHub dentro de la carpeta `entrega-1-fundamentos-y-riesgos`. Con esta base, nuestro siguiente paso en la Entrega 2 será profundizar en la seguridad para sistemas web y las pruebas controladas bajo buenas prácticas OWASP. Muchas gracias por su atención.»

---

## Resumen de Tiempos

| Escena | Contenido | Tiempo | Duración |
| :---: | :--- | :---: | :---: |
| 1 | Saludo y presentación | `00:00 – 00:35` | 35 s |
| 2 | Contexto del GAD Parroquial de Pungalá y ética | `00:35 – 01:25` | 50 s |
| 3 | Inventario y clasificación CIA | `01:25 – 02:15` | 50 s |
| 4 | Diagrama general del entorno tecnológico | `02:15 – 03:05` | 50 s |
| 5 | Fundamentos, estándares y medidas físicas/lógicas | `03:05 – 03:55` | 50 s |
| 6 | Amenazas, atacantes, matriz 5×5 y priorización | `03:55 – 05:15` | 80 s |
| 7 | Conclusiones y cierre | `05:15 – 06:00` | 45 s |
| **Total** | **Exposición completa Entrega 1** | **`00:00 – 06:00`** | **6 min 00 s** |
