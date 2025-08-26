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

# R.4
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