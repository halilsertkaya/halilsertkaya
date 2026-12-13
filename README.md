# Ibrahim Halil Sertkaya
**Geodaten- & GDI-Spezialist | PostGIS, Web-GIS (OpenLayers / OGC), Linux (Debian) & Informationssicherheit**  
*B.Sc. Geological Engineering — Zeugnisbewertung der ZAB (entspricht einem deutschen Hochschulabschluss auf Bachelor-Ebene)*

> Verbindung von **Geodatenmanagement & Ingenieur-GIS (`PostGIS`, `QGIS`, `OpenLayers`, `OGC WMS/WFS`, `EPSG:25832`, `ALKIS/ATKIS`)** mit **Enterprise-IT-Governance (`Debian Linux`, `Nginx`, `FortiGate`, `ISO 27001`, `DSGVO`)** für rechtssichere, skalierbare und praxisnahe Geodateninfrastrukturen (GDI).

---

### Technische Architektur & Kompetenzen

| Bereich | Eingesetzter Stack & Fachstandards |
| :--- | :--- |
| **Geodatenbanken & Desktop-GIS** | PostgreSQL 16, PostGIS 3.5 (`Spatial SQL`, `GiST`-Indizierung, Topologie & Pufferzonen), QGIS 3.44 LTS (300-DPI-Planwerke, Atlas/Layouts), GeoDa, Fernerkundung (SAR & Hyperspektral / EO College) |
| **GDI-NRW & Fachnormen** | `EPSG:25832` (ETRS89 / UTM 32N), Geobasis NRW (`ALKIS`, `ATKIS`, `DOP20`), Geologischer Dienst NRW (`BK50` Hydrogeologie & Geothermie), OGC-Standards (`WMS 1.3.0`, `GetLegendGraphic`, `GeoJSON`), `DIN 4123`, `VDI 4640`, `DIN EN 1998-1` |
| **Web-GIS & Entwicklung** | OpenLayers 8, Proj4js (native `EPSG:25832`-Clientprojektion), Leaflet.js, Turf.js, Chart.js, PHP (PDO / Prepared Statements), HTML5/CSS3 (Bootstrap 5), Git/GitHub |
| **Enterprise-IT & Compliance** | Debian-Linux-Serveradministration, Nginx, FortiGate Firewall, Virtualisierung, Netzwerkarchitektur, ISO/IEC-27001-orientierte IT-Sicherheit, DSGVO-konforme Open-Data-Verarbeitung (`dl-de/zero-2-0`) |

---

### Ausgewählte Geodaten- & Web-GIS-Projekte

* **[koeln-stadtbahn-georisiko-alkis](https://github.com/halilsertkaya/koeln-stadtbahn-georisiko-alkis)** · [Live Web-GIS](https://halilsertkaya.github.io/koeln-stadtbahn-georisiko-alkis/)  
  *(PostGIS-Risikomodell, Interaktives Web-GIS & A3-Planunterlagen)* — Geotechnische und räumliche Risikoanalyse in Anlehnung an **DIN 4123** für **518 amtliche ALKIS-Gebäude** im Einflussbereich unterirdischer Stadtbahntrassen in Köln (`EPSG:25832`), inkl. 5 technischer Planblätter (`1:10.000` & `1:3.500`, 300 DPI).
* **[GeoEnterprise-NRW](https://github.com/halilsertkaya/GeoEnterprise-NRW)** · [Live GDI-Client](https://halilsertkaya.github.io/GeoEnterprise-NRW/)  
  *(Nativer `EPSG:25832` OpenLayers-8-Client für GDI-NW)* — Direkte Einbindung amtlicher **OGC WMS 1.3.0**-Dienste von **Geobasis NRW** (`DOP20`-Luftbilder, `ALKIS`-Flurstücke & Gebäude) sowie des **Geologischen Dienstes NRW** (`BK50`: Versickerungseignung, Wärmeleitfähigkeit 2 m nach `VDI 4640`, Grundwassereinfluss) inkl. dynamischer `GetLegendGraphic`-Legenden.
* **[koeln-park-erreichbarkeit-postgis](https://github.com/halilsertkaya/koeln-park-erreichbarkeit-postgis)**  
  *(Räumliche ÖPNV-Erreichbarkeitsanalyse Stadtgebiet Köln · `AGS 05315000`)* — Vollständiger **PostgreSQL/PostGIS**-Analyse-Workflow (`ST_Intersection`, `ST_DWithin`, `ST_Union`, `ST_Buffer`, `ST_Area`) und 300-DPI-**QGIS**-Planlayout zur Bewertung der schienengebundenen ÖPNV-Erschließung (500 m) aller 329 Parkanlagen (2.326 ha; **83,2 % Flächenabdeckung**) innerhalb der amtlichen Stadtgrenze Köln (`EPSG:25832`).
* **[GeoSpatial-Analytics-Dashboard](https://github.com/halilsertkaya/GeoSpatial-Analytics-Dashboard)** · [Live Dashboard](https://halilsertkaya.github.io/GeoSpatial-Analytics-Dashboard/)  
  *(Clientseitige Georisiko-Analyse NRW & Niederrheinische Bucht)* — Interaktives Web-GIS-Dashboard für Echtzeit-Umkreisabfragen (`Turf.js`) und synchronisierte Risikostatistiken (`Chart.js`) zu seismotektonischen Störungszonen, Bergbaufolgen und Hochwasserrisiken in NRW.
* **[GeoRisk-Navigator](https://github.com/halilsertkaya/GeoRisk-Navigator)** · [Browser-Demo](https://halilsertkaya.github.io/GeoRisk-Navigator/GeoRisk-Navigator-JS/)  
  *(Full-Stack PostGIS & PHP-PDO Web-GIS)* — Webanwendung zur Erfassung und Visualisierung geologischer Gefahrenpunkte mit **PostgreSQL/PostGIS**-Backend, gehärteter **PHP-PDO**-Schnittstelle und **Leaflet.js**-Frontend.

*In aktiver Entwicklung (Roadmap):* Automatisierte Python-Spatial-ETL-Pipeline (`GeoPandas` / `SQLAlchemy` → `PostGIS`) für Kommunale Wärmeplanung & Hydrogeologie NRW sowie containerisierter GDI-Stack (`Docker Compose`: PostGIS + GeoServer + Nginx).

---

### Beruflicher Hintergrund & Ausbildung
* **IT-Manager & IT-Spezialist (Internationale Hotellerie & Tourismusbranche)**  
  Verantwortlich für Enterprise-IT-Betrieb, Debian-Linux-Serveradministration, virtualisierte Umgebungen, Nginx/PHP-Webservices und FortiGate-Firewall-Infrastruktur. Ausrichtung der System- und Netzwerkarchitektur an **ISO 27001**-Sicherheitsstandards sowie Entwicklung interner Kiosk- und Reporting-Systeme.
* **Netzwerk-Support-Spezialist (Hochschul-IT-Abteilung)**  
  Betrieb, Wartung und Störungsbehebung der campusweiten Netzwerkinfrastruktur.
* **Studium — B.Sc. Geological Engineering**  
  Durch die Zentralstelle für ausländisches Bildungswesen (**ZAB**) offiziell bewertet (*Zeugnisbewertung: entspricht einem deutschen Hochschulabschluss auf Bachelor-Ebene*). Abschlussarbeit über *Geographisch Gewichtete Regression (GWR) in der Geologie* unter Einsatz von **QGIS**, **GeoDa** und **MATLAB**.
* **Sprachen**  
  Englisch (Fließend / Arbeitssprache) | Deutsch (aktiv auf dem Weg zu B2) | Türkisch (Muttersprache).

---

### Kontakt
* **LinkedIn:** [linkedin.com/in/halilsertkaya](https://www.linkedin.com/in/halilsertkaya)
