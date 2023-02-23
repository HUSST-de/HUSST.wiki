# Husst Arbeitsgruppe Technik - Arbeitstreffen 10.02.2023 - Cloppenburg / 13.10.2022 - Heidelberg
Thema: Abbildung Deutschlandtarif 
## Vorstellung DTV Abbildung Amcon
Fabian stellt die wesentlichen Herausforderungen des DTV vor und 
die Abbildung, die Amcon dazu verwendet hat.

## Entwurf einer Husst-DV Erweiterung
* eigene Wegermittlung über ein Streckenmodell in Abgrenzung zum bisherigen Relationenmodell
* das Streckenmodell ist Tarifgebiet bezogen
* neben dem Relationscode erhält verweist der Ortspunkt optional auf Streckencodes. Je Tarifgebiet auf maximal einen.
  Der Relationscode wird optional.
* Grundentfernung, Streckenentfernung und NE-Strecken werden alle über die Entity Strecke abgebildet.
* Der Bahnhofsstatus (Hast, Ast o. Nast) oder NE-Bahnhof, wird über den Streckencodetyp modelliert.
* Vertriebseinschränkungen der Strecke wird über die Streckenart abgebildet.
* Vertriebseinschränkungen durch die Bahnhöfe / Haltepunkte wird über den Streckencodetyp abgebildet.

### Deutschlandtarif: Ermittlung Direkter Weg
#### erlaubte Teilstreckenkombinationen
- Ast->Ast
- NAst->NAst
- NAst->Ast
- NAst->Ast->NAst
- NAst->Ast->Ast->NAst
- NAst->Ast->Ast
#### Ermittlungsregeln
- Aus allen möglichen Kombinationen der erlaubten Teilstreckenkombinationen, ist die kürzeste Entfernung anzubieten.
- Entweder davor oder danach ist optional eine NE-Bf Verbindung möglich.
- Ob eine NAst/Ast->NE-Bf  alleine verkaufbar sind, ist an der NE-Bf Strecke definiert

#### Preisberechnung
Die <i>Wegstrecke_in_Metern</i> der Preisstufen der einzelnen Teilrelationen werden
für die gesamte Reiseverbindung zu einer <i>Gesamt-Wegstrecke_in_Metern</i> aufaddiert. 
Zu dieser <i>Gesamt-Wegstrecke_in_Metern</i> wird als passende Preisstufe diejenige gesucht, 
deren <i>Wegstrecke_in_Metern</i> exakt gleich oder am wenigsten größer ist, als die
<i>Gesamt-Wegstrecke_in_Metern</i>.

Ist der <i>Gesamt-Wegstrecke_in_Metern</i> größer als die größte <i>Wegstrecke_in_Metern</i> 
Angabe einer Preisstufe ist die Verbindung im DTV nicht erlaubt.

### Deutschlandtarif: Via-Verbindungen
Durch eine aktive Definition von Via-Punkten sind weitere Kombinationen erlaubt.
Die Ermittlungslogik addiert dazu je Via-Punkt einen weiteren direkten Weg:

  (Start -> ViaPunkt1) + (ViaPunkt1 -> ViaPunkt2) + (ViaPunkt2 -> Ziel)

Es sind maximal drei ViaPunkte im DTV erlaubt.


### Beispiele zur Ermittlung des direkten Weges

![Husst-AG-Technik nast ast nest 2023-02-10](https://user-images.githubusercontent.com/28151942/220987534-e3403ab1-fac4-476a-b170-bc7a4f9cf467.png)

|  direkter Weg | Verbindung   |Grund|
| ------------ | -------- | -------- |
| gültig  | NAst-4 -> Ast-1| |
| gültig  | NAst-4 -> Ast-1| |
| gültig  | NAst-4 -> Ast-1 -> Ast-3| |
| gültig  | NAst-4 -> Ast-1 -> Ast-3 -> NAst-5| |
| gültig  | NAst-4 -> Ast-1 -> Ast-3 -> NAst-5 -> NE-Bf-6| |
| gültig  | Ast-1 -> Ast-3| |
| ungültig  | NAst-4 -> Ast-1 -> Ast-2 -> Ast-3|keine drei Ast ohne Via-Punkt|
| ungültig  | NAst-5 -> NE-Bf-6 -> NAst-7|NE-Bf nie Mittelstrecke|
| ungültig  | NAst-4 -> Ast-1 -> Ast-2 -> Ast-3 | keine drei Ast ohne Via-Punkt|


## Sortengruppen
Mit der Husst Standardsortengruppe 1 "Verkaufssortengruppe Relation"
werden alle Sorten zusammengefasst, die aufgrund von Serviceklasse, Rabattklasse und Fahrgasttyp
untereinander austauschbar sind. 

## NE-Strecken
Für NE-Strecken sind andere Tarifarten vorzusehen als für reguläre Strecken.
Die Sorten für NE-Strecken sind getrennt von den Sorten für reguläre Strecken.
Reguläre Sorten und NE-Sorten müssen in einer Sortengruppe kombiniert werden.
Wenn eine Relation über zwei Teilstrecken geht, die nur für unterschiedliche 
Tarifarten einen Sortentreffer aus der Sortengruppe erzielen, sind die beiden
Preisanteile zu einem Gesamtpreis zu kombinieren.

Auf dem Ausdruck sind für beide Sorten jeweils eine Produktzeile auszugeben.

## weiteres Vorgehen
* Bis zum A-Treffen Feb 2023 lassen sich keine Veränderungen erkennen, die durch die Einführung des 49-Euro-Tickets auf den DTV zukämen, deshalb haben wir die Arbeit am Modell wieder aufgenommen.
* Die beim A-Treffen Feb 2023 fertiggestellte Erweiterung der Husst Datenstruktur wird in den nächsten Tagen in eine Husst 3.2 Version gegossen.

## ER-Diagramm
![Husst-AG-Technik 2023-02-10](https://user-images.githubusercontent.com/28151942/220659102-68124c2c-5312-476a-ab48-c36fc60eb6c4.png)

### Alternative 1 - konsequent mit Tarifstrecken Prefix
**_Hinweis: verworfen_**
![Husst-AG-Technik 2023-02-10 alt-1](https://user-images.githubusercontent.com/28151942/220659239-07dd99b0-da27-4b64-b8df-18dc4abf708b.png)

### Alternative 2 - konsequent mit TStrecken Prefix
**_Hinweis: verworfen_**

Diese Variante auch ohne ID_Tarifgebiet in 
* TStreckengleichstellungTarifart
* TStreckenzuordnung
![Husst-AG-Technik 2023-02-10 alt-2](https://user-images.githubusercontent.com/28151942/220659294-0369e226-f20c-461a-b61a-ca728a34c45d.png)

```
@startuml
  ' !include %getenv("KTPLANTUML")/ktLib/Themes/ktStyleHusst.puml!ktStyleHusst

  title "= Husst-DV V3.2\nErweiterung zur Abbildung des Deutschlandtarifs"
  footer "\n Ergebnis Arbeitstreffen 10.02.2023/13.10.2022 - Husst-AG-Technik.2023-02-10.md"

  'handwritten dokumentiert den Entwurfsstatus des aktuellen Vorschlags
  ' Lesbarkeit? skinparam handwritten true

  skinparam linetype ortho
  !$SMALLFONTSIZE = 14

  /'
  Zero or One 	|o--
  Exactly One 	||--
  Zero or Many 	}o--
  One or Many 	}|--

  '/

  package Haltestellen {
    entity "Ortspunkt"              as OP {
      ID_Relcode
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
  
  package Tarifstrecken {
		together {
			entity "OrtspunktStreckencode" as OPSC {
				* ID_Ortspunkt
				* ID_Streckencode
				* ID_Tarifgebiet
			}
			
			entity "Streckencode"           as SC {
				* ID_Streckencode
				* ID_Tarifpunkt
				* ID_Tarifgebiet
					ID_Streckencodetyp
				---
				<size:$SMALLFONTSIZE><i>analog zum Relationscode
				<size:$SMALLFONTSIZE><i>kombiniert einen ID_Streckencode
				<size:$SMALLFONTSIZE><i>zu einem oder mehreren ID_Tarifpunkten
			}

			entity "DefStreckencodetyp" as SCT #lightblue {
				* ID_Streckencodetyp
					Bezeichnung
				--Husst-Type--
				<size:$SMALLFONTSIZE><i>1 = HAST Hauptanstoßbahnhof
				<size:$SMALLFONTSIZE><i>2 = NAST Nichtanstoßbahnhof
				<size:$SMALLFONTSIZE><i>3 = NE-Haltespunkt
			}
		}

		together {
			entity "DefStreckenart"  as STRA  #lightblue {
				* ID_Streckenart
					Bezeichnung
				--Husst-Type--
				<size:$SMALLFONTSIZE><i>1 = keine Sonderverkaufslogik
				<size:$SMALLFONTSIZE><i>2 = Strecke nur kombiniert 
				<size:$SMALLFONTSIZE><i>     mit ID_Streckenart=1 verkaufbar
				<size:$SMALLFONTSIZE><i>3 = nur als Einzelstrecke verkaufbar
			}

			entity "Strecke"                as STR {
				* ID_Strecke
				* ID_Tarifgebiet
				* ID_StreckencodeStart
				* ID_StreckencodeZiel
				* Entfernung
					' ID_Streckenvia 
					ID_Via
					ID_Streckenart				
			}
			
			entity "Streckenzuordnung"      as STRZ {
				* ID_Strecke
				* ID_Tarifgebiet
				* ID_Teilrelation
			}
		}	
    
    entity "Gleichstellungstyp"     as GT {
      * ID_Gleichstellungstyp
      * ID_Tarifgebiet
        Bezeichnung
    }
    
    entity "GleichstellungTarifart" as GSTA {
      * ID_Gleichstellungstyp
		  * ID_Tarifgebiet
      * ID_Tarifart
    }
    
    entity "Gleichstellung"         as GS {
      * ID_Gleichstellung
		  * ID_Tarifgebiet
      * ID_Streckencode
      * ID_StreckencodeGleichstellung
      * ID_Gleichstellungstyp
      * EntfernungAb
        Bezeichnung
    }
    
		/'
    entity "Streckenvias"           as StrV{
      * ID_Streckenvia
		  * ID_Tarifgebiet
        Anzeigetext
    }
		'/
  }
   
  OP        |o--||      RC                   
           
  RC        }|--||      TP                   
           
  R         ||--|{      RC
  R         ||--|{      RC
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
  'STR       }o--||      StrV      
	STR       }o--||      Via
  STR       ||--|{      STRZ                   
           
	STRA      ||--o{      STR				 
					 
  STRZ      }|--||      TR                   
           
  TR        }|--||      PST                   
  TR        }|--||      TA                                                                                      
           
  SC        }|--|{      TP                   
	
	OPSC      }|--||      OP
	OPSC      }|--||      SC

  SCT				||--o{      SC
  
@enduml
