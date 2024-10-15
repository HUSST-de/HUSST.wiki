Anwesend:
* Martin Oesterle (almex), zeitweise
* Stefan Hase (AMCON)
* René Tönnies (AMCON)
* Benedict Schwenker (AMCON)
* Michael Schmidt (highQ)
* Horst Neubauer (krauth)
* Zeitweise: Daniel Ott (krauth), Thomas Hornig (HighQ), Christian Paechter und Martin Schweikert  (beide vedisys) Sebastian Theiß (ICA)
* Udo Wiesemann (ICA) (Protokoll)

_Tag 1: 10.11.2024_
# TOP 1: HUSST 3: Parallel anbieten von DTV und Verbundtarif
Problem: In einigen Verbünden darf der DTV auch auf eigentlichen Verbund-Relationen angeboten werden.
Bisher waren DTV-Relationen dort grundsätzlich nicht erlaubt.
Beispiele: 
-	MDV: rabattierte DTV-Produkte, nicht alle DTV-Relationen
-	RVV: Gesamter DTV erlaubt (Regensburg), alle Relationen

Festgelegt wird das durch den Verbund. Daher müsste die Information in den Tarifgebiet-Daten abgelegt werden.
Idee: In den Teilrelationen werden die erlaubten Teilrelationen abgelegt mit eingeschränkten Attributen aus den DTV-Tarifdaten:
-	ID_Tarifgebiet
-	ID_TarifpunktStart
-	ID_TarifpunktZiel
-	ID_Tarifart

Wird eine solche Teilrelation gefunden dann wird auch in der Streckenlogik gesucht.
Markierung: ohne ID_Preisstufe (ist unschön)

=> Problem Via: Es ist nicht einfach ermittelbar, welcher DTV-Via zu welchem Verbund-Via äquivalent ist.
=> Thema bedarf weiterer Überlegung/Forschung

11.10.2024: Horst: Nachtrag DTV/Verbund:
Die Lösung über Teilrelationen funktioniert nicht, da ID_Preisstufe ein Pflichtfeld ist.
Angebots-Verbindungs-Strategie müsste an die Relationen.

## Offene Punkte
-	Wie kann man vernünftig markieren, dass man in die Strecken-Logik springen muss.
Man sucht erst in den Relationen, der Sprung in die Streckenlogik kommt ggf. nachgelagert.
-	Wie entscheide ich, dass ich für eine Start-Ziel-Beziehung nicht in die Streckenlogik springen darf?
-	Einschränkung auf Tarifarten.

=>	Ergebnis: Weitere Abstimmungen erforderlich

# TOP 2: OrtspunkteTG Tabelle in HUSST 3 anpassen
Die Tabelle 
-	enthält die Ortspunkte aus den Tarifgebieten
-	hat einen Verweis auf die Ortspunkte.
Problem: Es werden viele Ortspunkte doppelt angelegt. 
Thema wird am Folgetag weiter diskutiert, siehe unten (Ortspunkte / Bediengebiete)

_Tag 2: 11.10.2024_
# TOP 3: HUSST-Dokumentation mit "best practice" Beispielen (Entwurf von highQ liegt vor)
Michael präsentiert die aktuelle Dokumentation von highQ für HUSST 3.x, aktuell in Word.
Die Dokumentation sollte nicht nur für HUSST, sondern in Richtung intermodal erstellt werden.
Vorstellung des Entwurfs mit Tabellenbeschreibungen und Fallbeispielen
Idee: Dokumentation als Online-Version erstellen, die dann laufend erweitert und aktualisiert werden kann.
-	Teile aus dem XSD generieren (technisch)
-	Anreichern mit Texten (MarkUp) z.B. mit AsciiDok (https://asciidoc.org/)
-	Build und Release einer Doku über einen Build-Prozess
-	Wichtiger Aspekt sollte die Prozesssicht sein!
-	Für Berater sollte die Dokumentation in Word/PDF verfügbar sein
Beschlüsse: 
-	Michael stellt das Dokument in Github ein, die Änderungen werden dann über ein PR-Ablauf eingepflegt.
-	Ziel für das erste Release: Mitte Januar.
-	Thomas H. nimmt das Thema mit, mit welchem Verfahren wir die Doku pflegen, reviewen, releasen. 
Dies soll dann auch in die Satzung aufgenommen werden

# TOP 4: Absicherung HUSST Ergebnisdaten (z. B. über Hashwert)
Michael berichtet über eine Anforderung vom Kunden.
Beschluss:
-	Verwendung vonXML signature. https://de.wikipedia.org/wiki/XML_Signature
-	Telematrik verwendet dies bereits für HUSST 3.0!
-	AMCON bereitet etwas bis zum nächsten Präsenz-Treffen vor.
-	Signieren der Versorgungsdaten werden erst einmal nicht betrachtet. 
Für Personaldaten könnte das Thema Verschlüsselung relevant werden.

# TOP 5: Dynamische Attribute 
Ziel: Aufnahme der sinnvollen Attribute in die HUSST-Spezifikation
Es fehlen noch Auflistungen der HUSST-Teilnehmer wie in der letzten Husst-Runde besprochen
Beschluss:
-	Bis zum nächsten Online-Meeting stellen alle Ihre bisher verwendeten Attribute ein.
https://github.com/HUSST-de/HUSST/issues/11
-	Stefan erinnert mit der Einladung zum nächsten Meeting an den Issue
# TOP 6: Neue Termine
-	Der nächste Termin im Dezember ist der 15. Januar, 14:00.
-	am 29. Januar: Abstimmungstermin für die Dokumentation. Auch 14:00 Uhr
-	Stefan stellt die Termine ein.
# TOP 7: Ortspunkte / Bediengebiete
Amcon verwendet die Bediengebiete, um das Angebot auf den Endgeräten zu steuern.
Das Bediengebiet ist ein Filter für das Angebot (Sortengruppen, Tarifrelevante Punkte) für einen Verkaufsort.
Es ist eigentlich nicht dafür gedacht, das Angebot pro Vertriebsgerät zu konfigurieren.
## ID_Vertriebswege 
Dafür sind die Vertriebswege definiert worden. Es gibt ID_Vertriebswege für
-	Relationen
-	Sorten
-	Preisstufendirektwahl_Type
Problem: Sie hängen aber direkt an den Tabellen, damit ist eine einfache Konfiguration verschiedener Vertriebswege nicht gut möglich.
Es sei denn, man verwendet dieses Feld bitcodiert, wird nicht betrachtet.
## ID_OTPTyp
OTP = Orts- und TarifrelevantePunkte.
Über OTPTypen können die Angebote ebenfalls eingeschränkt werden. (z.B. OTP-Typ Startwahl, OTP-Typ Zielwahl)
Vertriebsgerät spezifische TarifrelevantePunkte können auch über den ID_OTPTyp gesteuert werden.
## ID_Bediengebiet 
TarifrelevantePunkt.Standortwahl_ID_Bediengebiet bestimmt das Angebot, wenn der Start umgewählt wird.
(Bedeutet eigentlich eine Startort-Umwahl)
Eine Startortumwahl geschieht ausschliesslich über die TarifrelevantenPunkte
## Beschlüsse: 
-	AMCON prüft die Verwendung der ID_Vertriebswege.
-	Sortengruppen, etc. können nur über ID_Bediengebiet gefiltert werden. 
Die Hersteller klären intern, ob wir für die Dialogsteuerung auch eine ID_OTPTyp ähnliche Konstruktion benötigen.
-	Das Vertriebswege-Konzept muss überarbeitet werden!

# TOP 8: HUSST nach HUSST
HUSST wird im XML ausgetauscht. 

# TOP 9: Offene PullRequests 
Offene PRs wurden nicht besprochen, dies erfolgt im Januar im Online-Meeting
