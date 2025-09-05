# 1. **Download release**

Download de [meest recente release](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/releases/latest) van de NLCS++ inhoudelijk validatie. Unzip deze en vindt daarin de volgende mappenstructuur:

```console
dist
├───configuration
├───doc
├───localization
└───src
    ├───base
    └───xsl_functions
        ├───geometry_functions
        ├───global_functions
        └───helper_functions
```

# 2. **Configureer validatie**

Pas `configuration/config.xml` aan, de volgende eigenschappen zijn beschikbaar:
- Language: `nl` of `en`

# 3. **Valideer NLCS++ bestand**

Gebruik een XSLT 2.0+ processor om een NLCS++ bestand te valideren. Gebruik hiervoor `src/base/v11.xsl` in combinatie met de NLCS++ XML. De output maakt gebruik van de Schematron Validation Report Language (`.svrl.xml`). 

Hieronder een voorbeeld van valideren met [Saxon-HE](https://github.com/Saxonica/Saxon-HE):

```console
java -jar saxon-he.jar -xsl:src/base/v11.xsl -s:path/to/nlcspp.xml -o:path/to/nlcspp_report.svrl.xml
```

# 4. **Verwerk validatierapport**

Het rapport bevat informatie over de uitgevoerde validaties en gedetailleerde informatie of de falende validaties. Hieronder is een snippet uit een rapport met falende validaties:

```xml
...
<svrl:fired-rule context="//nlcs:MSstation[keronic:rule-within-scope-for-object(3, .)] | //nlcs:ABeschermingsvlak[keronic:rule-within-scope-for-object(3, .)]"/>
<svrl:failed-assert id="assert-area-interacts-with-project-area" test="keronic:area-2d-interacts-with-area-2d($area_pos_list, $project_area_pos_list)" location="/Q{NLCSnetbeheer}NLCSnetbeheerType[1]/Q{NLCSnetbeheer}MSstation[1]">
  <svrl:property-reference property="scope">
    <svrl:text>Bestaande Situatie alle bedrijfstoestanden</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="rule-number">
    <svrl:text>3</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="severity">
    <svrl:text>Fout</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-type">
    <svrl:text>MSstation</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="object-id">
    <svrl:text>611B</svrl:text>
  </svrl:property-reference>
  <svrl:property-reference property="geometry-2d">
    <svrl:text>170.0 120.0 220.0 70.0 180.0 30.0 170.0 120.0</svrl:text>
  </svrl:property-reference>
  <svrl:text>
    Object ligt buiten het projectgebied.
  </svrl:text>
</svrl:failed-assert>
...
```

## 4.1 Afgetrapte regel

In de bovenste regel zien we dat er een regel is afgetrapt, in dit geval voor een `MSstation` of `ABeschermingsvlak`:
```xml
<svrl:fired-rule context="//nlcs:MSstation[keronic:rule-within-scope-for-object(3, .)] | //nlcs:ABeschermingsvlak[keronic:rule-within-scope-for-object(3, .)]"/>
```

## 4.2 Gefaalde validatie

Direct hieronder staat een `svrl:failed-assert` element; het object voldoet niet aan de eisen van de regel:
```xml
<svrl:failed-assert id="assert-area-interacts-with-project-area" test="keronic:area-2d-interacts-with-area-2d($area_pos_list, $project_area_pos_list)" location="/Q{NLCSnetbeheer}NLCSnetbeheerType[1]/Q{NLCSnetbeheer}MSstation[1]">
  ...
</svrl:failed-assert>
```

## 4.3 Validatiebericht

Binnen de `svrl:failed-assert` is meer gedetailleerde informatie over het falen van de validatie te vinden. Bij het onderste `svrl:text` element is het bericht te vinden met een omschrijving van de oorzaak van de falende validatie:
```xml
<svrl:text>
  Object ligt buiten het projectgebied.
</svrl:text>
```

## 4.4 Validatie eigenschappen

Naast het bericht worden er `svrl:property-reference` elementen gegenereerd die meer gedetailleerde informatie over de gefaalde validatie geven:
```xml
<svrl:property-reference property="scope">
  <svrl:text>Bestaande Situatie alle bedrijfstoestanden</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="rule-number">
  <svrl:text>3</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="severity">
  <svrl:text>Fout</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="object-type">
  <svrl:text>MSstation</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="object-id">
  <svrl:text>611B</svrl:text>
</svrl:property-reference>
<svrl:property-reference property="geometry-2d">
  <svrl:text>170.0 120.0 220.0 70.0 180.0 30.0 170.0 120.0</svrl:text>
</svrl:property-reference>
```
Hiervoor zijn de volgende waarden mogelijk:
| Veld          | Omschrijving | 
|---            |---           |
| `scope`       | De [scope](https://keronic.github.io/nlcspp_inhoudelijke_validaties_temp/doc/NLCSValidatieRegels.html#Bestaande%20Situatie%20alle%20bedrijfstoestanden) waarbinnen de regel gevalideerd is |
| `rule-number` | Het [nummer](https://keronic.github.io/nlcspp_inhoudelijke_validaties_temp/doc/NLCSValidatieRegels.html#R.1) van de validatieregel (zonder 'R.') |
| `severity`    | Het niveau van de gefaalde validatie binnen zijn scope (`Fout` of `Informerend`)|
| `object-type` | Het object type waarop de validatie heeft plaatsgevonden |
| `object-id`   | Het object ID (handle) van het object waarop de validatie heeft plaatsgevonden |
| `geometry-2d` | 2D coördinaten waarop de validatie gefaald is (optioneel) |
| `geometry-3d` | 3D coördinaten waarop de validatie gefaald is (optioneel) |
