# Router / Firewall Perimetral Propuesto (ACL, Separación DMZ/LAN, Concentrador VPN, WAF, Logs)

> God node · 6 connections · `entregas/entrega-1-fundamentos-y-riesgos/evidencias/diagrama-entorno-tecnologico.svg`

**Community:** [Perímetro, VPN, Auth y Plataformas Estatales](Perímetro,_VPN,_Auth_y_Plataformas_Estatales.md)

## Connections by Relation

### shares_data_with
- Switch Principal Administrable — Red LAN (ACT-11, Segmentación VLAN y Port Security) `EXTRACTED`
- Zona DMZ — Servicios Web (Servidor Web/Apps ACT-04, LOTAIP ACT-07, Trámites ACT-08) `EXTRACTED`
- Nube Institucional (ACT-14): Correo SPF/DKIM/DMARC y Respaldos Cifrados 3-2-1 `EXTRACTED`
- Plataformas Estatales (ACT-15): SERCOP, eSIGEF, Quipux, Contraloría (MFA) `EXTRACTED`
- Técnicos de Campo (ACT-13): Pungalá/Alao/Puruhay (BitLocker + Túnel VPN) `EXTRACTED`
- Ciudadanos (26 Comunidades) — Portal LOTAIP y Trámites en Línea (HTTPS / TLS 1.3) `EXTRACTED`

---

*Part of the graphify knowledge wiki. See [index](index.md) to navigate.*