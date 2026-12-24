# Spielzeug-Preisindex

Täglicher Preisindex für Spielzeug aus deutschen Onlineshops. Der Index misst, wie sich die Preise erfasster Spielzeuge Tag für Tag verändern, und wird von [spielzeugunter.de](https://spielzeugunter.de/spielzeug-preisindex) veröffentlicht.

**Stand der Daten:** 23. Dezember 2026 (22 Messtage, 2. Dezember 2026 = 100). Aktuelle Werte und die vollständige CSV-Datei: <https://spielzeugunter.de/spielzeug-preisindex/daten.csv>

## Daten

`data/spielzeug-preisindex.csv` enthält die Tageswerte:

| Spalte | Bedeutung |
|---|---|
| `datum` | Messtag (ISO-Datum) |
| `index` | Indexwert; 2. Dezember 2026 = 100 |
| `produkte` | Zahl der erfassten Spielzeuge |
| `median_eur` | Medianpreis in Euro |
| `verglichen` | Spielzeuge mit Preis an diesem und am vorherigen Messtag |
| `guenstiger` | davon günstiger als am Vortag |
| `teurer` | davon teurer als am Vortag |

## Methodik

Grundlage sind die Produktfeeds deutscher Spielzeug-Onlineshops, mit denen spielzeugunter.de über das Partnerprogramm Awin zusammenarbeitet. Amazon ist nicht enthalten. Pro Produkt und Tag zählt der niedrigste erfasste Preis. Ein Tag geht erst in den Index ein, wenn er abgeschlossen ist. Der Index vergleicht nur Produkte, die an zwei aufeinanderfolgenden Messtagen einen Preis hatten, und verkettet den geometrischen Mittelwert ihrer Preisänderungen. Neue oder ausverkaufte Produkte verschieben ihn deshalb nicht. Der Medianpreis zeigt das gesamte Sortiment und ändert sich auch, wenn Produkte hinzukommen oder wegfallen.

Die Zahlen beschreiben die erfassten Shops, nicht den gesamten Spielzeugmarkt in Deutschland. Weitere Details: <https://spielzeugunter.de/spielzeug-preisindex>

## Zitieren

> Quelle: Spielzeug-Preisindex von spielzeugunter.de, Stand 23. Dezember 2026, <https://spielzeugunter.de/spielzeug-preisindex>

## Lizenz

Die Daten stehen unter der Lizenz [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](LICENSE). Bei Weitergabe oder eigener Darstellung bitte den Quellenhinweis mit Link auf <https://spielzeugunter.de/spielzeug-preisindex> nennen.
