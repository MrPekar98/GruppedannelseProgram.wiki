# Gruppedannelse program
## **Parametre**
Enumeration med personlighedstypekategorier: visionary = 1, idealist, conductor og troubleshooter.

Structs:
* belbinTestData:
    Indeholder personlighedstyper.
* person:
    Indeholder navn, køn, personlighedstypekategori og belbinTestData.
* group:
    Indeholder et array med medlemmer af gruppen.

## Algoritme
PersonDataAssignment overfører al data fra en tekstfil til array med alle personer og deres værdier for personlighedstyper.

### Tekstfil indskrivning
Skrives med personer nedad _i_ siden. Der er mindst ét mellemrum mellem hver værdi. Værdierne skal angives i følgende rækkefølge:

Navn, køn (M eller F), plant, monitor evaluator, specialist, shaper, implementer, completer/finisher, coordinator, teamworker og resource investigator.

### Generering af matrix
Et array med to koordinater, eksempelvis "DataArray[i][j]".  Antal grupper noteres som _n_. Ved i-koordinaten er der n antal personer, som skal placeres i grupper. Ved j-koordinaten er alle grupper, som er angivet ved antal studerende divideret med gruppestørrelsen.