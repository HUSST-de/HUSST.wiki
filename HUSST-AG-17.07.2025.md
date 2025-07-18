# Todos
- DynAttribute einbinden in Standard

# Top-0: Überlauf vom letzten Treffen
- Das nächste Treffen findet Online statt am 28. AUgust um 14:00 - Linus lädt ein
- Wir nehmen uns folgendes im git mit:
  - Mitnahme von Gästen; Kinder-DynAttribute aus der Tabelle (GITHUB) löschen
- René(AMCON) erstellt einen PR für die Verschlüsselung 
- Wir versuchen über github zu klären ob folgende Dynamische Attributen in den Standard aufgenommen werden:
  - Tarif.Sorte.KA.EFS.NichtUebertragbar
    - Sollten wir das umbenennen zu bspw. 'personalisieren'? Dahinter könnte man dann Regelungen entwickeln, die definieren, wie personalisiert werden darf
    - Aktuell ist Definition wie folgt:
     - Flag für eine Berechtigung, die nur vom Eigentümer der Berechtigung genutzt werden kann und nicht an andere Personen übertragbar ist ("personengebundene Berechtigung")
   - Besprechung vom 17.7
     - Frage: können wir uns hier an KA anlehnen?
  - Tarif.Tarifgebiet.Preisstufen.Typ.Tarifentfernung
    - Nochmals prüfen, ob wir es benötigen
    - Besprechung vom 17.7
      - wird in den Standard aufgenommen
      - ist aber integer kein string
      - Beschreibung: 'wir sprechen von einer entfernung in Metern' -> mit aufnehmen
  - Tarife.Sorten.ErlaubteOrtspunkttypen
    - Von highQ; müssen wir nochmal mit Martin Ebner gegenprüfen, was dahintersteckt:
    - heute:
      - Martin nimmt sich das nochmal mit

# Top-1: Git
Offene Pull-Requests wurden gemerged.

# Top-2: Via-Varianten Matching
- https://github.com/HUSST-de/HUSST/compare/master...Konzept-Via-Matching
Beschluss:
  - wir machen das ganze Strecken basiert
  - Benedict ändert noch ein paar Sachen und öffnet einen PR für das Thema 

# Top-3: Stornos in HUSST Entsorgung
- Es gibt derzeit noch kein klares Konzept um Stornos in HUSST anzulegen
- Lösung:
  - Die DOku WebShopBezahlung_Type.TerminalId wird erweitert - hier wird der Terminal/Hardware bezug aufgelößt und erweiter auf PaymentProvider, damit Webshop-Stornierungen abgebildet werden können.
  - Thema liegt bei Amcons Accounting Team

# Top-4: HUSST Technische Doku
- Datensatz_Type
  - in Doku noch irreführen -> hier sollten Choice-elemente nicht als *Pflichtfelder markiert werden
  - Thema liegt bei Horst
- Es gibt eine CSS die nun das Styling grundlegend übernimmt - kann man aber noch anpassen
- Die Doku kann nun auf Linux durch ein Skript gebaut werden 
  - Windows macht Horst noch fertig (ToADoc.bat)
  - Im Script selber passiert CSS Magie, damit es links in der Doku ein schönes Dropdown Menü gibt
- Es wurden Aufgaben zur Dokumentation unter den Teilnehmern aufgeteilt. Dazu hat Linus eine Excel mit HighQ, ICA und Krauth geteilt.
  - In den XSDs des Technischen Doku-Branches müssen annotation-documentation blöcke hinzugefügt werden
- Anpassungen/Optimierungen bei der Generierung
  - Choice-elemente nicht als *Pflichtfelder markiert werden; Ist in Datensatz_Type irreführend als Pflichtfeld generiert
  - Links müssen vervollständigt werden
    - Horst muss über jeden fehlenden Link informiert werden damit er die nachpflegen kann
    - ggf. kann Horst im Protokoll noch erklären wie wir Links einpflegen können
  - Doppelte Datentypen bei Ver- und Entsorgung müssten verbessert werden, ggf. xsd anpassung möglihc?

# Top-5: Ausblick
## AMCON braucht HUSST Internationalisierung 
## Pentachronos