# Husst Arbeitsgruppe Technik - Arbeitstreffen 13.10.2022 - Heidelberg
Thema: Abbildung Deutschlandtarif 
## Vorstellung DTV Abbildung Amcon
Fabian stellt die wesentlichen Herausforderungen des DTV vor und 
die Abbildung, die Amcon dazu verwendet hat.

## Entwurf einer möglichen Husst-DV Erweiterung
* eigene Wegermittlung über ein Streckenmodell in Abgrenzung zum bisherigen Relationenmodell
* neben dem Relationscode erhält der Ortspunkt zusätzlich einen Streckencode, beide sind/werden optional
* Grundentfernung, Streckenentfernung und NE-Strecken werden alle über die Entity Streck abgebildet.
* Der Bahnhofsstatus (Hast, Ast o. Nast) oder NE-Bahnhof, wird über den Streckencodetyp modelliert.
  * Frage: Ist der Bahnhofsstatus (Hast, Ast o. Nast) am Streckencode wirklich korrekt, oder sollte er in den Tarifpunkt, 
    weil er bei mehreren parallelen Streckenmodellen unterschiedlich sein kann?

## weiteres Vorgehen
* bis zum nächsten Frühjahr soll die Arbeit an dieser Abbildung ruhen, um besser abzusehen, welche Veränderungen das 
   49-Euro-Ticket mit sich bringen wird
  
  
*Entwurf einer möglichen Husst-DV Erweiterung zur Abbildung des Deutschlandtarifs - ER-Diagramm*

![Husst-AG-Technik 2022-10-13](https://user-images.githubusercontent.com/28151942/195658682-8e86490e-9bca-4ad7-9bbd-43c6e6045c38.png)

```
@startuml
  '!include %getenv("KTPLANTUML")/ktLib/Themes/ktStyleHusst.puml!ktStyleHusst

  title "= Entwurf einer möglichen Husst-DV Erweiterung\nzur Abbildung des Deutschlandtarifs"
  footer "\n Ergebnis Arbeitstreffen 13.10.2022 - Heidelberg"

  'handwritten dokumentiert den Entwurfsstatus des aktuellen Vorschlags
  ' Lesbarkeit? skinparam handwritten true

  skinparam linetype ortho
  

  /'
  Zero or One 	|o--
  Exactly One 	||--
  Zero or Many 	}o--
  One or Many 	}|--

  '/

  package Haltestellen {
    entity "Ortspunkt"              as OP {
      ID_Relcode
      ID_Streckencode
    }
    note top of OP : ID_Relcode war\nbisher ein Pflichtfeld
  }

  package Tarif {
    entity "Tarifart"               as TA {
      * ID_Tarifart
      * ID_Tarifgebiet
    }
    entity "Tarifpunkt"             as TP {
      * ID_Tarifpunkt
      * ID_Tarifgebiet
    }
    entity "Teilrelation"           as TR {
      * ID_Teilrelation
      * ID_Tarifart
      * ID_Preisstufe
    }
    entity "Preisstufe"             as PST {
      * ID_Preisstufe
      * ID_Tarifgebiet
      Wegstrecke_in_Meter
    }
  }

  package Relationen {
    entity "Relation"               as R {
      * ID_Relation
      * ID_RelcodeStart
      * ID_RelcodeZiel
      * ID_Teilrelation
      ID_Via
    }
    entity "Relationscode"          as RC {
      * ID_Relcode
      * ID_Tarifpunkt
    }
    entity "Relationszuordnungen"   as RZ {
      * ID_Relation
      * ID_Teilrelation
    }
    entity "Vias" as Via {
      * ID_Via
      * Anzeigetext
    }
  }
  
  package Strecken {
    entity "Streckencode"           as SC {
      * ID_Streckencode
      * ID_Streckencodetyp
      * ID_Tarifpunkt
    }
    note right of SC::ID_Streckencodetyp
      hier oder
      am Tarifpunkt?
    end note

    entity "Strecke"                as STR {
      * ID_Strecke
      * ID_Streckencode_START
      * ID_Streckencode_ZIEL
      * Entfernung
        ID_Streckenvia
    }
    
    entity "Streckenzuordnung"      as STRZ {
      * ID_Strecke
      * ID_Teilrelation
    }
    
    entity "Gleichstellungstyp"     as GT {
      * ID_Gleichstellungstyp
      * ID_Tarifgebiet
      * Bezeichnung
    }
    
    entity "GleichstellungTarifart" as GSTA {
      * ID_Gleichstellungstyp
      * ID_Tarifart
    }
    
    entity "Gleichstellung"         as GS {
      * ID_Gleichstellung
      * ID_Streckencode
      * ID_Streckencode_Gleichstellung
      * ID_Gleichstellungstyp
      * EntfernungAb
      * Bezeichnung
    }
    
    entity "Streckenvias"           as StrV{
      * ID_Streckenvia
      * Anzeigetext
    }
  }
  
  OP        |o--||      RC                   
  OP        |o--||      SC                   
           
  RC        }|--|{      TP                   
           
  R         }|--||      RC                   
  R         }|--||      RC                   
  R         }o--||      Via                   
  R         ||--|{      RZ                   
           
  RZ        }|--||      TR                  
           
  GS        }|--||      GT
  GS        }|--||      SC
  GS        }|--||      SC
  GT        ||--|{      GSTA                  
  GSTA      }|--||      TA                  
           
  STR       ||--||      SC                   
  STR       ||--||      SC                   
  STR       }o--|{      StrV                   
  STR       ||--|{      STRZ                   
           
  STRZ      }|--||      TR                   
           
  TR        }|--||      PST                   
  TR        }|--||      TA                                                                                      
           
  SC        }|--|{      TP                   
  
@enduml
