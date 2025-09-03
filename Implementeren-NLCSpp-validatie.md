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

# 3. **Genereer validatierapport voor NLCS++ bestand**

   Gebruik een XSL Transformer om een NLCS++ bestand te valideren. Gebruik hiervoor `src/base/v11.xsl` in combinatie met de NLCS++ XML. Het outputformaat is `.svrl.xml`. 

   Hieronder een voorbeeld van valideren met Java en [Saxon-HE](https://github.com/Saxonica/Saxon-HE):

   ```console
   java -jar saxon-he.jar -xsl:src/base/v11.xsl -s:path/to/nlcspp.xml -o:path/to/nlcspp_report.svrl.xml
   ```

# 4. **Verwerken validatierapport**
   
   