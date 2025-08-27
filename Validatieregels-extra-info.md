Hier volgen alle regels en de situaties die getest worden; waar nodig wordt ook een visualisatie van de data gegeven.
Positief betekend dat deze data volgens alle Schematron regels moet slagen. Negatief betekend dat het moet falen.

***

# R.1 - Bestand bevat NLCS Objecten
Er worden 2 bestanden getest:

## Positief
- Een bestand met 1 Aprojectreferentie en 1 ander NLCS object

## Negatief
- Een bestand met alleen 1 Aprojectreferentie
- Een bestand met allen 1 ander NLCS object

# R.2 - Combinatie NLCS Status en Tekeningsoort
De volgende combinaties worden getest:

## Positief
### Bestaande situatie
- Object met status `BESTAAND`

### Deelrevisie
- Object met status `BESTAAND`
- Object met status `REVISIE`
- Object met status `TIJDELIJK`
- Object met status `VERWIJDERD`

### Definitief ontwerp
- Object met status `NIEUW`
- Object met status `BESTAAND`
- Object met status `REVISIE`
- Object met status `TIJDELIJK`
- Object met status `VERWIJDERD`

### Eindrevisie
- Object met status `BESTAAND`
- Object met status `REVISIE`
- Object met status `VERWIJDERD`

## Negatief
### Bestaande situatie
- Object met status `NIEUW`
- Object met status `REVISIE`
- Object met status `TIJDELIJK`
- Object met status `VERWIJDERD`

### Deelrevisie
- Object met status `ONBEKEND`

### Definitief ontwerp
- Object met status `ONBEKEND`

### Eindrevisie
- Object met status `TIJDELIJK`

# R.3 - Geometrie binnen Projectvlak
De volgende situaties worden getest bij het valideren van de verschillende geometrietypen binnen het projectvlak:

## Puntgeometrie
### Positief
- Punt volledig binnen projectvlak
- Punt exact op rand van projectvlak

### Negatief
- Punt volledig buiten projectvlak
- Punt volledig buiten projectvlak in concave deel van polygon

![image](https://github.com/user-attachments/assets/12d90a90-1411-4edb-a497-255b7be808dc)

## Lijngeometrie
### Positief
- Lijn volledig binnen projectvlak (in concave deel van polygon)
- Lijn met één punt volledig binnen en één punt volledig buiten projectvlak
- Lijn met punten volledig buiten maar ribbe binnen projectvlak
- Lijn met één punt buiten en één punt exact op rand projectvlak 
- Lijn met een ribbe exact op ribbe van projectvlak maar ook punten buiten projectvlak

### Negatief
- Lijn volledig buiten projectvlak

![image](https://github.com/user-attachments/assets/b53620bd-2136-4aa2-89a4-33eb23a1cb8b)

## Vlakgeometrie
### Positief
- Vlak volledig binnen projectvlak
- Vlak waarvan alle punten binnen het projectvlak liggen maar een ribbe buiten het projectvlak valt
- Vlak waarvan alle punten buiten het projectvlak liggen maar een ribbe binnen het projectvlak valt
- Vlak sluit projectvlak volledig in

### Negatief
- Vlak volledig buiten projectvlak 

![image](https://github.com/user-attachments/assets/176c8398-e885-4564-bcc8-0f780b5c90d4)

# R.4 - Lijn geometrie
De volgende situaties worden getest op lijnen en polygons

## Lijngeometrie
### Positief
* Lijnsegmenten tussen 10cm en 50cm
* Hoeken tussen lijnsegmenten <45 graden
![image](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/blob/main/doc/screenshots/r4/r4_line_correct.png)

### Negatief
* Lijnsegmenten >50cm
![image](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/blob/main/doc/screenshots/r4/r4_line_too_long.png)

* Lijnsegmenten < 10 cm
![image](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/blob/main/doc/screenshots/r4/r4_line_too_short.png)

* Hoeken tussen lijnsegmenten >45 graden
![image](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/blob/main/doc/screenshots/r4/r4_line_too_steep.png)

## Polygongeometrie
### Positief
* Lijnsegmenten tussen 10cm en 50cm
![image](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/blob/main/doc/screenshots/r4/r4_polygon_correct.png)

### Negatief
* Lijnsegment >50cm
![image](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/blob/main/doc/screenshots/r4/r4_polygon_line_too_long.png)

* Lijnsegment <10cm
![image](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/blob/main/doc/screenshots/r4/r4_polygon_line_too_short.png)

_Note: In deze foto zijn 4 punten aanwezig, door de korte afstand lijkt het op 3_

# R.5 - GisId en AssetId
De volgende situaties worden getest:
## Positief
- Bestaand object met zowel GisId als AssetId
- Revisie object met zowel GisId als AssetId
- Tijdelijk object zonder GisId en zonder AssetId
- Nieuwe objecten zonder GisId en zonder AssetId
- Verwijderd object met zowel GisId als AssetId

## Negatief
### Bestaand object
- Zowel geen GisId als AssetId
- Geen GisId; wel een AssetId
- Wel een GisId; geen AssetId

### Nieuw object
- Zowel een GisId als AssetId

### Revisie object
- Zowel geen GisId als AssetId

### Tijdelijk object
- Zowel een GisId als AssetId

### Verwijderd object
- Zowel geen GisId als AssetId

# R.6 - Inmeetwijze en Nauwkeurigheid Assets Elec
De volgende situaties worden getest:
## Positief
- Alle objecten hebben Nauwkeurigheid en Inmeetwijze

## Negatief
- Geen Nauwkeurigheid; wel Inmeetwijze
- Wel Nauwkeurigheid; geen Inmeetwijze
- Zowel geen Nauwkeurigheid als Inmeetwijze

# R.7 - Subnettype gevuld voor LS en MS Kabel
De volgende situaties worden getest:

## Positief
- LSkabel met Subnettype
- MSkabel met Subnettype
- LSmof met Subnettype

## Negatief
- LSkabel zonder Subnettype
- MSkabel zonder Subnettype
- LSmof zonder Subnettype

# R.8 - Verplichte kenmerken Kabels
De volgende situaties worden getest:

## Positief
- LSkabel met alle attributen ingevuld
- MSkabel met alle attributen ingevuld
- HSkabel met alle attributen ingevuld

## Negatief
### LSkabel
- LSkabel zonder Aardingsysteem
- LSkabel zonder Bovengronds
- LSkabel zonder Fabrikant
- LSkabel zonder FaseAanduiding
- LSkabel zonder Functie
- LSkabel zonder KabelOpbouw
- LSkabel zonder met "KEUZE ONTBREEKT IN LIJST" voor Uitvoering waar het OmschrijvingUitvoering attribuut vervolgens niet is ingevuld
- LSkabel zonder Spanningsniveau
- LSkabel zonder Uitvoering
- LSkabel zonder Verbindingsnummer

### MSkabel
- MSkabel zonder Aardingsysteem
- MSkabel zonder Bovengronds
- MSkabel zonder Fabrikant
- MSkabel zonder FaseAanduiding
- MSkabel zonder Functie
- MSkabel zonder KabelOpbouw
- MSkabel zonder met "KEUZE ONTBREEKT IN LIJST" voor Uitvoering waar het OmschrijvingUitvoering attribuut vervolgens niet is ingevuld
- MSkabel zonder Spanningsniveau
- MSkabel zonder Uitvoering
- MSkabel zonder Verbindingsnummer

### HSkabel
- HSkabel zonder Aardingsysteem
- HSkabel zonder Bovengronds
- HSkabel zonder Fabrikant
- HSkabel zonder FaseAanduiding
- HSkabel zonder Functie
- HSkabel zonder KabelOpbouw
- HSkabel zonder met "KEUZE ONTBREEKT IN LIJST" voor Uitvoering waar het OmschrijvingUitvoering attribuut vervolgens niet is ingevuld
- HSkabel zonder Spanningsniveau
- HSkabel zonder Uitvoering
- HSkabel zonder Verbindingsnummer

# R.9 - Aanlegdatum gevuld
De volgende situaties worden getest:

## Positief
- Objecten met een ingevulde DatumAanleg waar de datum in de toekomst ligt

## Negatief
### MSkabel
- MSkabel zonder DatumAanleg
- MSkabel met een DatumAanleg in het verleden

### MSmof
- MSmof zonder DatumAanleg
- MSmof met een DatumAanleg in het verleden

### MSoverdrachtspunt
- MSoverdrachtspunt zonder DatumAanleg
- MSoverdrachtspunt met een DatumAanleg in het verleden

### MSstation
- MSstation zonder DatumAanleg
- MSstation met een DatumAanleg in het verleden

# R.10 - Verplichte kenmerken moffen
De volgende situaties worden getest:

## Positief
- LSmof met alle verplichte velden ingevuld
- MSmof met alle verplichte velden ingevuld
- HSmof met alle verplichte velden ingevuld

## Negatief
### LSMof
- LSmof zonder Functie
- LSmof zonder Bovengronds
- LSmof zonder Verbindingnummer

### MSmof
- MSMof zonder CrossBondingAanwezig
- MSmof zonder Functie
- MSmof zonder NaamMonteur
- MSmof zonder Verbindingnummer

### HSmof
- HSMof zonder CrossBondingAanwezig
- HSmof zonder Functie
- HSmof zonder NaamMonteur
- HSmof zonder Verbindingnummer

# R.11 - Verplichte kenmerken LSoverdrachtspunt
De volgende situaties worden getest:

## Positief
- LSoverdrachtspunt met alle verplichte velden ingevuld

## Negatief
- LSoverdrachtspunt zonder EigenRichting
- LSoverdrachtspunt zonder Functie
- LSoverdrachtspunt zonder FaseAanduiding
- LSoverdrachtspunt zonder Aardingsysteem 

# R.12 - Verplichte kenmerken OVLoverdrachtspunt
De volgende situaties worden getest:

## Positief
- OVLoverdrachtspunt met alle verplichte waarden ingevuld

## Negatief
- OVLoverdrachtspunt zonder Aansluitset
- OVLoverdrachtspunt zonder Mastnummer

# R.13 - Verplichte kenmerken MSoverdrachtspunt
De volgende situaties worden getest:

## Positief
- MSoverdrachtspunt met alle verplichte waarden ingevuld

## Negatief
-MSoverdrachtspunt zonder Identificatie

# R.14 - Verplichte kenmerken Stations en Kasten
De volgende situaties worden getest:

## Positief
- LSkast met alle verplichte waarden ingevuld
- MSstation met alle verplichte waarden ingevuld
- HSstation met alle verplichte waarden ingevuld

## Negatief
### LSkast
- LSkast zonder Nummer
- LSkast zonder Functie

### MSstation
- MSstation zonder Nummer
- MSstation zonder Functie

### HSstation
- HSstation zonder Nummer
- HSstation zonder Functie

# R.15 - Verplichte kenmerken mantelbuis
De volgende situaties worden getest:

## Positief
- Amantelbuis met alle verplichte waarden ingevuld

## Negatief
- Amantelbuis zonder Materiaal
- Amantelbuis zonder Diameter
- Amantelbuis zonder Thema

# R.24 - Fase MS Kabel
De volgende situaties worden getest

## Positief
### 3 Fasen
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

### L1
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn

### L2
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn

### L3
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn

### N
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

## Negatief
- MSkabel met een FaseAanduiding waar de eerste 2 characters `1x` zijn

### L1
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

### L2
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

### L3
- MSkabel met een FaseAanduiding waar de eerste 2 characters `3x` zijn

# R.27 - Mantelbuis past in mantelbuis
De volgende situaties worden getest:

## Positief
- Een Amantelbuis met bijbehorende AmantelbuisInhoud waar de diameter groter is dan die van de inhoud

## Negatief
- Een Amantelbuis met bijbehorende AmantelbuisInhoud waar de diameter kleiner is dan die van de inhoud

# R.28 - Mantelbuis Inhoud aanwezig
De volgende situaties worden getest:

## Positief
- Een Amantelbuis met Status `IN BEDRIJF` met bijbehorende AmantelbuisInhoud
- Een Amantelbuis met Status `RESERVE` zonder bijbehorende AmantelbuisInhoud

## Negatief
- Een Amantelbuis met Status `IN BEDRIJF` zonder bijbehorende AmantelbuisInhoud
- Een Amantelbuis met Status `RESERVE` met bijbehorende AmantelbuisInhoud

# R.29 - Verplaatsing goed vastgelegd
De volgende situaties worden getest:

## Positief
- MSkabel met goed vastgelegde verplaatsing
- LSkabel met goed vastgelegde verplaatsing

## Negatief
- LSkabel met status `VERWIJDERD` waar alsnog een verplaatsing voor is gedocumenteerd
- LSkabel waar geen GisId match voor is om de verplaatsing mee te documenteren
- MSkabel met status `VERWIJDERD` waar alsnog een verplaatsing voor is gedocumenteerd
- MSkabel waar geen GisId match voor is om de verplaatsing mee te documenteren