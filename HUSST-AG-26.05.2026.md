# Protokoll Technsiche HUSST Runde 26. Mai 2026

## Organisatorisches
- vor Ort Treffen am 29.9 in Freiburg - Mehr infos folgen

## HUSST IDBT
- Ist eine losgelöste Gruppe - Gruppe Vertrieb & Entsorgung (Wir) sind eine eigene Gruppe
- Jedes UInternehmen sollten einen Ansprechpartener stellen für
  - Tarif und Vertriebsdaten
  - ID-Based Ticketing

## Referenzierung von Transaktionen
- https://github.com/HUSST-de/HUSST/pull/79
- Weiteres Feedback + Approves sind erwünscht

## Übersetzungen in HUSST
- AMCON hat in HUSST3 nun eine Möglichkeit Texte zu übersetzen **ohne** Anpassungen an HUSST
- Es werden Dynattribute generiert zur Übersetzung dieser sowie zur Übersetzung von Namensfeldern von Standard-Objekten
  - SorteNameTranslation
  - SortengruppeNameTranslations
  - PreisstufeNameTranslation
  - OrtspunktNameTranslation
- Feedback
  - Es gibt einen Typ „Sprachtexte“ der language-attribute hat
  - Idee: Sprachtexte werden statt String verwendet
  - Wunsch: Sich längerfristig von DynAttributen lösen

## HUSST Dokumentation
- Linus wird eine ReadMe für das Repo erstellen
  - hier wird auch die neue HUSST Doku verlinkt / öffentlich integriert werden.

## Linieninformationen in Entsorgungsdaten
- Aktuell nur numerisch, muss aber hier und da alpha-numerisch entsorgt werden
- Martin wird hierzu einen PR aufmachen