# Power BI Übungen

Meine ersten Dashboards auf dem Weg zum Data Analyst.
Tools: Power BI Desktop, DAX, Power Query, SQL

## 1. Firma Übung

![Firma Dashboard](Firma%20%C3%9Cbung%20.png)

**Daten:** Beispiel-Datenbank aus dem SQL-Kurs von freeCodeCamp (Mitarbeiter, Filialen, Kunden, Verkäufe)

**Was ich herausgefunden habe**
- Scott verkauft am meisten: 282.000
- Der größte Kunde ist Lackawana Country mit 267.000
- In Scranton bringt jeder Euro Gehalt 1,91 € Umsatz, in Stamford nur 0,31 €

**Was ich benutzt habe:** Datenmodell mit 4 Tabellen, `IF`, Measure mit `DIVIDE` und `SUM`

## 2. Sales Dashboard

![Sales Dashboard](Sales%20Dashboard.png)

**Daten:** erfundene Übungsdaten, 3.024 Verkaufszeilen von 2003 bis 2005
**Vorlage:** nachgebaut nach dem [Tutorial der Data Science Academy](https://www.youtube.com/watch?v=l_B6MYGNk3w)

**Was ich herausgefunden habe**
- Gesamtumsatz: 9,94 Mio., davon 35 % aus den USA
- Im November ist der Umsatz am höchsten
- Der stärkste Wochentag ist der Donnerstag

**Was ich benutzt habe:** berechnete Spalten, `WEEKDAY`, `SWITCH`, Datumshierarchie, Matrix, Landkarte
