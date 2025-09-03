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

   Voert de validatie van de regel-specifieke testdata uit. Hierbij wordt voor elke regel zowel de slagende als falende testdata (respectievelijk te vinden in `templates/v11/[regelnummer]/passing` en `templates/v11/[regelnummer]/failing`) gebruikt en wordt er voor elke test een validatierapport gegenereerd. 

4. **Upload validation results**

   Upload de validatierapporten als een artifact, wat nuttig zijn bij het debuggen van de tests en workflow zelf.

5. **Validate test reports** 
   
   Controlleert of elk validatierapport van de slagende testdata geslaagd is (geen falende asserts bevat), en elk validatierapport van de falende testdata gefaald is (op zijn minst één falende assert bevat). 

_Voorbeeld falende run (artifact wordt ook geüpload bij een succesvolle run):_

<img width="1348" height="630" alt="image" src="https://github.com/user-attachments/assets/2d72d4aa-e686-419d-8e91-84075f1a65e1" />


# Deliverables

1. **Install dependencies** 

   Installeert de benodigde Saxon-HE en SchXslt2 afhankelijkheden.

2. **Add scope checks:** 

   Maakt kopieën van de bestanden in `validation_schemas/abstract_patterns` waarbij aan elke context (bijvoorbeeld `nlcs:MSkabel`) een filter wordt toegevoegd dat controleert of de validatie van de regel uitgevoerd moet worden afhankelijk van de scope van de context. Deze kopieën worden in `validation_schemas/abstract_patterns_scope_checks` opgeslagen. 

   Vervolgens wordt er een kopie gemaakt van het Schematron basisbestand `validation_schemas/base/v11.sch` die gebruikt maakt van de zojuist gekopieërde `abstract_patterns_scope_check` bestanden. Deze kopie wordt in `validation_schemas/base_scope_checks/v11.sch` opgeslagen.

3. **Transpile Schematron to XSL**

   

