# HUSST Treffen 19+20 März 2025
Protokollant: Linus Hestermeyer

## Top-0:
- Wir nehmen uns vor, einmal im Quartal eine technische Runde zu machen  
    - Linus lädt hierzu ein

## TOP-1: Verkaufsdaten Absicherung
- AMCON stellt Konzept zur Absicherung von Ergebnisdaten vor  
- Vorgehen  
    - Jeder, der Ergebnisdaten erstellt, muss ein Public-Private-Key-Tupel haben, um die Datei zu verschlüsseln  
    - Es gibt in den Ergebnisdaten jetzt einen 'Signatur'-Block  
        - Dieser wird von Lieferantensystemen erstellt, nachdem eine Datei gefüllt wurde  
        - Es wird ein Hash generiert auf Basis der aktuell enthaltenen Daten  
        - Hierdurch können also nachträgliche manuelle Anpassungen identifiziert werden  
    - Privater + Public Key wird beim Erzeugen genutzt (SHA-256)  
        - Zum Prüfen nur den öffentlichen Schlüssel  
    - Reference URI → Sollte leer sein, sonst kann man Felder hinzufügen und diese  

- Sollte die Signatur als Pflichtfeld im XSD integriert werden?  
    - Gruppe tendiert eher zu "Optional" → René nimmt das mit und baut es in die XSD ein  

- TODO:  
    - 4 Methoden der Verschlüsselung untersuchen  
        - Unterstützen das alle Clients bzw. Codes der HUSST-Mitglieder?  
        - Könnte man beim Pull-Request
    - Beispiel in Github (Wird von René nachgeliefert)

## Top-2: Via-Varianten Matching
- Damit Verbünde den DTV parallel zu ihrem Tarif verkaufen können, müssen wir DTV-Vias zu Verbund-Vias mappen können  
- Bisher ist im DTV nur Findung einer Strecke über Tarifpunkte definiert (anhand der kürzesten Strecke)  
- Um das zu lösen, müssen Kunden uns ein **Mapping** schicken von **Verbundrelation** zu **Liste an DTV-(Teil)Strecken** *ODER* **Streckencodes**  
    - *(Inkl. Reihenfolge, in der die durchfahren werden)*  
- **Benedict** arbeitet einen Lösungsansatz aus  

### Offene Frage
- Welcher DTV-Via-Text wird beachtet? Der vor oder nach der Gleichstellung?

### Lösungsansatz 1
- Zuordnungstabelle von Verbundrelation zu einer Liste an DTV-(Teil)Strecken  
    - Reihenfolge, in der die durchfahren werden können, speichern  

### Lösungsansatz 2
- DTV-Vias vorberechnen, für die ein Kunde das **Mapping** liefert  
    - Jede Verbund-Relation hätte dann einen Verweis auf eine Haltestellen-Liste  
    - Auf Basis dieser Liste könnten wir das dann quasi so nutzen wie den DTV  

## Top-3: HUSST Dokumentation
- Stand von Michael ist auch 3 Jahre alt  
    - Glossar / fachliche Beispiele  
    - Integriert HUSST 3 Specs  
    - Bildet Basisanwendungsfälle ab, um auch Leute (bspw. Berater), die nicht im Thema sind, mal einzuführen  
    - Derzeit auch Beispiele drin, damit *(technische)* Neueinsteiger abgeholt werden  

- Wie sollte diese Word-Doku heißen?  
    - 'Einführung in HUSST'  

- Die Word-Doku wollen wir veröffentlichen  
    - Formatierung des Dokuments (**Linus**)  
    - Veröffentlichen (**AMCON**)  

### Zukünftiges
- Man könnte probieren, diese Word-Doku mit unserer HUSST-Doku (XSD-Doku) zu verknüpfen (Verlinkungen)  
- Aufteilung der XSDs könnte in den Aufbau dieses Dokuments mit einfließen  

### Horst x Linus: XSD-Doku
- Funktioniert soweit so gut  
    - Es braucht noch ReadMes  

- Aufgaben Linus  
    - CSS-Sheet → CI, Dropdown-Menü, StickyHeader für Bereiche  
    - Anzahl & Zuweisung der Doku-Blöcke planen und in GitHub dokumentieren  

- Aufgaben Horst  
    - Diskussion anstoßen zu Datentypen-Problemen (Versorgung vs. Entsorgung)  
    - Restliche Verlinkungen machen → hierfür müssen Hinweise an Horst herangetragen werden, wenn etwas fehlt  

- Blöcke (Nach Prio):  
    1. Versorgung  
        1. TarifAngebot  
            - Root-Elemente  
                - quasi das Inhaltsverzeichnis / Schnellübersicht  
            - Elemente  
            - Enumerationen  
            - Datentypen-Definitionsstand  
        2. Basis  
            - Elemente  
            - Enumerationen  
            - Datentypen  
        3. Technische  
            - Enumerationen  
            - Datentypen  

## Top-4: DynAttribute
- Es wurden einige DynAttribute der verschiedenen Mitglieder besprochen, die wir in den Standard überführen wollen (siehe [DynAttribute](https://github.com/HUSST-de/HUSST/blob/HUSST-AG-TECHNIK-2025-03-20/Version%203/DynAttribute.md))

### Entfernte DynAttribute
- Wir fügen an der Sorte ein Feld 'Sammelbeleg_Type' an, daher husst.Sorte.ZusammengefassteAusgabe nicht mehr nutzen  
- Wir nutzen fortan Dynamische Mengen für Drucktexte
    - DynAttribute mit dem Platzhalter 'XXX' sollen immer mit 3-stelligen Zahlen (001, 002, 098, 099, 100) befüllt werden  

## Top-5: Nächster Workshop
- Termin kommt von Linus
- Agenda-Punkte für nächste Runde:  
    - Mitnahme von Gästen; Kinder-DynAttribute aus der Tabelle (GITHUB) löschen  
    - Pentachronos  
    - Tarif.Sorte.KA.EFS.NichtUebertragbar  
        - Sollten wir das umbenennen zu bspw. 'personalisieren'? Dahinter könnte man dann Regelungen entwickeln, die definieren, *wie* personalisiert werden darf  
        - Aktuell ist Definition wie folgt:  
            Flag für eine Berechtigung, die nur vom Eigentümer der Berechtigung genutzt werden kann und nicht an andere Personen übertragbar ist ("personengebundene Berechtigung")  
    - Tarif.Tarifgebiet.Preisstufen.Typ.Tarifentfernung
        - Nochmals prüfen, ob wir es benötigen  
    -  `Tarife.Sorten.ErlaubteOrtspunkttypen`  
        - Von highQ; müssen wir nochmal mit Martin Ebner gegenprüfen, was dahintersteckt:  
   
