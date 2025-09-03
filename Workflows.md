# Doc Validation CI

1. **Run tests** 
   
   Valideert dat `doc/NLCSValidatieRegels.xml` voldoet aan de eisen van `doc/NLCSValidatieRegels.xsd`.

2. **Install dependencies** 

   Installeert de benodigde Saxon-HE (en SchXslt2) afhankelijkheden.

3. **Generate and compare HTMLs** 

   Genereert `NLCSValidatieRegels.html` en controleert of deze overeenkomt met de huidige inhoud van het bestand. 

_Voorbeeld falende run:_

<img width="1364" height="263" alt="image" src="https://github.com/user-attachments/assets/3cb3512c-c9f7-40fc-993d-318cfb5670cf" />

# Rule Coverage CI

1. **Check rule coverage** 

   Controleert of alle regels uit `doc/NLCSValidatieRegels.xml` gedekt zijn in `validation_schemas/base/v11.sch`. Workflow faalt indien regels niet geïmplementeerd zijn en/of niet bestaande regels in het Schematron bestand aanwezig zijn.

_Voorbeeld falende run:_

<img width="913" height="288" alt="image" src="https://github.com/user-attachments/assets/d765f1c2-b3cd-4b00-8ac2-5dd25e2e561a" />

# Rule Validation CI

1. **Install dependencies** 

   Installeert de benodigde Saxon-HE en SchXslt2 afhankelijkheden.

2. **Transpile phases to XSL** 

   Transpileert de Schematron bestanden naar een apart XSL bestand per fase (regel). Hierdoor is het mogelijk om per regel geïsoleerd te testen.  

3. **Validate templates** 

   Voert de validatie van de regel-specifieke testdata uit. Hierbij wordt voor elke regel zowel de slagende als falende testdata (respectievelijk te vinden in `templates/[versie]/[regelnummer]/passing` en `templates/[versie]/[regelnummer]/failing`) gebruikt en wordt er voor elke test een validatierapport gegenereerd. 

4. **Upload validation results**

   Upload de validatierapporten als een artifact, wat nuttig zijn bij het debuggen van de tests en workflow zelf.

5. **Validate test reports** 
   
   Controlleert of elk validatierapport van de slagende testdata geslaagd is (geen falende asserts bevat), en elk validatierapport van de falende testdata gefaald is (op zijn minst één falende assert bevat). 

# Deliverables CI