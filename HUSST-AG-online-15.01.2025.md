Anwesend:
* Benedict Schwenker (AMCON)
* Martin Ebner (AMCON)
* Udo Wiesemann (ICA)
* Michael Schmidt (highQ)
* Simon Gumbert (highQ)
* Horst Neubauer (krauth) (Protokoll)

# TOP 1: Dynamische Attribute
die folgenden dynamische Attribute werden in den Husst-Standard aufgenommen:
* Sorten
  * Entwertung (verschiedene Werte, muss, nicht, wahlweise)
  * AnzeigeKurz
  * AnzeigeLang
  * KundendisplayKurz
  * KundendisplayLang
  * Drucktext2
  * Drucktext3
  * Sammelbeleg
  * AnzahlAbschnitte
  * AnzahlBerechtigungen
* Preise
  * Drucktext
  * Mitnahme.Kinder (Min/Max?)
* Preisstufen
  * Drucktext
* Teilrelationen
  * Via.Referenz + Rück

# TOP 2: HUSST 3: Parallel anbieten von DTV und Verbundtarif
Problematik  siehe [Protokoll 10.10.2024-TOP 1](HUSST-AG-Meeting-in-Dortmund-10.-11.10.2024#top-1-husst-3-parallel-anbieten-von-dtv-und-verbundtarif)

## Lösung:
Relationen_Type wird ergänzt um optionales Element ID_TarifartStrecke.

## Beschreibung:
Die ID_TarifartStrecke ermöglicht oder verhindert eine parallele Suche in den Streckentarifen.
* das Vertriebsgerät muss parallel in der Streckenlogik suchen, wenn ID_TarifartStrecke gesetzt ist,
* das Vertriebsgerät darf nicht in der Streckenlogik suchen, wenn ID_TarifartStrecke leer bzw. nicht angegeben ist, 
  unabhängig davon, ob die Relation mit Teilrelationen verknüpft ist, oder nicht.

Die Lösung ist abwärtskompatibel und zählt nur die Unterversionsnummer hoch.
  
# TOP 3: Via-Varianten Matching
zum Nachdenken: Wie können Via-Varianten verschiedener Tarifmodelle gemappt werden?