# 1. Voeg regel toe aan documentatie/configuratie

In `doc/NLCSValidatieRegels.xml`, voeg de validatieregel en benodigde informatie toe:

```xml
<validatieRegel nummer="R.13" naam="Verplichte kenmerken MSoverdrachtspunt">
	<beschrijving>Ieder overdrachtspunt heeft kenmerken die gevuld moeten zijn.</beschrijving>
	<soort>Verplichte waarde</soort>
	<definitie>
		Ieder MS Overdrachtspunt moet een waarde voor de volgende kenmerken hebben:
		- Identificatie (EAN Code)]
	</definitie>
	<toelichting></toelichting>
	<validatieObjecten>
		<validatieObject><naam>MSoverdrachtspunt</naam></validatieObject>
	</validatieObjecten>
</validatieRegel>
```

Definieer vervolgens binnen welke scope(s) de regel gevalideerd moet worden en welk niveau (`Fout` of `Informerend`) ervoor geldt binnen die scope: 

```xml
<scope naam="Nieuwe en aangepaste objecten Deelrevisie">
	...
	<scopeValidatieRegels>
		...
		<scopeValidatieRegel><nummer>R.13</nummer><niveau>Fout</niveau></scopeValidatieRegel>
		...
	</scopeValidatieRegels>
</scope>
```

# 2. Creëer Schematron implementatie van regel

## 2.1 Abstract pattern

Implementeer de regel als een Schematron abstract pattern in `validation_schemas/abstract_patterns/v11/[regelsoort]/[regelnaam].sch`. Hierbij is het belangrijk om rekening te houden met het volgende:
- De regel moet abstract zijn (`abstract="true"`)
- Geeft de properties die van belang zijn voor het assert rapport mee. Zie [hier](https://github.com/keronic/nlcspp_inhoudelijke_validaties_temp/wiki/Implementeren-NLCS-validatie#4-verwerken-validatierapport) voor de mogelijke waarden
- Gebruik messages (in `localization/messages.xml`) om lokalisatie van de validatieberichten toe te passen. Maak hiervoor gebruik van `keronic:get-translation('message-id')` of `keronic:get-translation-and-replace-placeholders('message-id', ['Foo', 'Bar'])`. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pattern xmlns ="http://purl.oclc.org/dsdl/schematron" id="verplichte-kenmerken-msoverdrachtspunt" abstract="true">
    <rule context="//nlcs:MSoverdrachtspunt">
        <assert id="v11-msoverdrachtspunt-has-identification"
            test="keronic:element-exists-and-not-empty(nlcs:Identificatie)"
            properties="scope rule-number severity object-type object-id">
            <value-of select="keronic:get-translation-and-replace-placeholders('attribute-not-present', ['Identificatie'])"/>
        </assert>
    </rule>
</pattern>
```

## 2.2 Pattern

Maak `validation_schemas/patterns/v11/[regelnummer].sch` aan, die het zojuist gecreëerde abstract pattern implementeert. Hierbij is het belangrijk om rekening te houden met het volgende:
- Om het abstract pattern correct te implementeren moet het `is-a` attribuut overeenkomen met het `id` van het abstract pattern
- Zorg ervoor dat voor elke property in het abstract pattern een waarde wordt gezet

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pattern xmlns="http://purl.oclc.org/dsdl/schematron"
    id="R.13"
    is-a="verplichte-kenmerken-msoverdrachtspunt">
    <param name="rule_number" value="13"/>
    <param name="scope" value="keronic:scope-name(.)"/>
    <param name="severity" value="keronic:rule-severity-within-scope(13, .)"/>
    <param name="object_type" value="name(.)"/>
    <param name="object_id" value="nlcs:Handle"/>
</pattern>
```

## 2.3 Phase en include

```xml
<phase id="R.13">
    <active pattern="R.13"/>
</phase>
```

Zorg er daarnaast voor de referenties naar het pattern en abstract pattern aanwezig zijn.

```xml
<include href="../patterns/v11/R.13.sch"/>

<include href="../abstract_patterns/v11/verplichte_waarde/verplichte_kenmerken_msoverdrachtspunt.sch"/>
```

# 3. Testdata toevoegen
