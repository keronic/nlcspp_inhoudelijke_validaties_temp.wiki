# Doc Validation CI

1. **Run tests:** Valideert dat `doc/NLCSValidatieRegels.xml` voldoet aan de eisen van `doc/NLCSValidatieRegels.xsd`.
2. **Install dependencies:** Installeert de benodigde Saxon-HE (en SchXslt2) dependencies.
3. **Generate and compare HTMLs:** Genereert `NLCSValidatieRegels.html` en controleert of deze overeenkomt met de huidige inhoud van het bestand. Indien dit niet het geval is faalt de workflow en worden er instructies gegeven hoe dit opgelost kan worden.

# Rule Coverage CI

1. **Check rule coverage:** Controleert of alle regels uit `doc/NLCSValidatieRegels.xml` gedekt zijn in `validation_schemas/base/v11.sch`. Workflow faalt indien regels niet geïmplementeerd zijn en/of niet bestaande regels in het Schematron bestand aanwezig zijn. Voorbeeld van falende validatie:

<img width="913" height="288" alt="image" src="https://github.com/user-attachments/assets/d765f1c2-b3cd-4b00-8ac2-5dd25e2e561a" />


# Rule Validation CI

# Deliverables CI