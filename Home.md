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
Antal grupper noteres som _n_.
Der laves et array med _n_ antal grupper (_struct group_).
I den først runde placeres der én person i hver gruppe.

Et array dannes med to koordinater, eksempelvis "_Array[i][j]_" af datatypen _int_. Ved i-koordinaten er der n antal personer, som skal placeres i grupper. Ved j-koordinaten er alle grupper, som er angivet ved antal studerende divideret med gruppestørrelsen. Det vil sige, at _Array_ skal deklareres med _Array[n][n]_, da begge sider skal være lige store.
Ved følgende runde tager man de næste n-antal personer i array med alle personer i i-koordinaten.
Herefter kaldes HungarianAlgorithm (beskrevet senere) med matrix array som parameter. Denne funktion kaldes hver gang, nuværende n-antal personer i i-rækken bliver erstattet med de næste n-antal personer.

Der defineres en funktion, som returnerer størrelsen af en gruppe.
Der defineres en funktion, som regner gennemsnittet for hver Belbin type i hver gruppe. Input parametre er en string med Belbin typen og en gruppe (struct).

**Værdier i Array**

I hver kasse bruges en formel til at finde forskellen.

_p_ noteres som person, _g_noteres som gruppe og _pl_ noteres som personlighedstype (Belbin type). Formlen finder summen af forskellene mellem personens Belbin type og gruppens gennemsnitlige Belbin type. Den definerede funktion, som regner gennemsnittet for gruppen Belbin typer bruges til gruppen Belbin type:

Formlen er defineret, og har en gruppe og person som input paramter.
![](https://github.com/MrPekar98/GruppedannelseProgram/blob/master/Udklip.PNG)

Der laves to for-loops, som tæller i op med én, når det andet for-loop, som tæller j op er kørt helt igennem. Når funktionen, som regner ligningen kaldes, kaldes den med det store array med alle personer med index _i_ og med det array, som har alle grupperne med index j.

### Ungarsk algoritme
Her skal de rette personer tilføjes til hver sin gruppe, uden at en person bliver tilføjet til 2 grupper, og uden, at der tilføjes 2 personer til en gruppe på én gang.

**void HungarianAlgorithm(int array)**

Der defineres en hoved funktion til den ungarske algoritme, som tager matrix array ind som input parameter. I denne funktion køres en loop n-antal gange, hvor _n_ er antal personer. I hvert gennemløb kaldes ExchangeHighestValue med array, nuværende i-værdi, som tælles op i loopet og FindHighestValue med samme array og i-værdi. 

**int FindHighestValue(int *array, int i)**

Der defineres en funktion til denne algoritme, som tager Array som input parameter og _i_, som er hvilken person man finder den højeste værdi for.
En integer kaldet _higestValue_ er sat til 0. Herefter laves et for-loop for-loopet går igennem alle værdier i den _i_'te række (row). Hvis den første værdi er større end highestValue, så erstattes med denne værdi. Hvis den næste er større end highestValue, erstattes highestValue med denne værdi. Den process fortsætter, indtil der ikke er flere elementer i denne række (row). Til sidst returneres denne _highestValue_.

**void ExchangeHighestValue(int *array, int i_index, int higestValue)**

Der defineres en ny funktion, som har array, i-index og højeste værdi som input parametre, som finder den højeste værdi i hver række ved brug af et loop og erstatter det med 0. Loopet kører, indtil den finder den højeste værdi i rækken _i-index_. Når denne værdi er fundet erstattes denne højeste værdi med 0. Når denne funktion er kørt igennem er der højst sandsynligt nogle kolonner i Array, som har flere 0'er.

De to ovenstående funktioner kaldes efter det inderste loop er kørt igennem i hoved funktionen til den ungarske algoritme, så funktionen kun bliver kaldt n-antal gange, hvor _n_ er antal grupper i matrix.

**void ChangeZeroes(int *array)**

Der defineres en ny funktion til hoved funktionen til den ungarske algoritme, som kører algoritmen igen, hvis 0 opstår mere end én gang i en kolonne. Funktionen har Array som input parameter. Denne funktion kaldes efter loopet er kørt igennem i hoved funktionen til den ungarske algoritme. I denne algoritme laves et for-loop, som kører igennem alle kolonner. For hver kolonne kører et nyt for-loop igennem alle rækker. En integer variabel kaldet _counter_ tælles op med én for hver gang der opstår et nul. Inde i den if-statement som tester, om værdien, den er noget til er 0, er der en anden if-statement, som er sand, hvis counter er større end 1, altså når counter når op til 2. Når denne nested if-statement er sand, erstattes den værdi (i denne kasse i kolonnen), som loopet er nået til med 1 og der sker et break; i det yderste loop (i nested if-statement), så loopet går videre til næste kolonne. Inden break; i nested if-statement kaldes funktionen FindHighestValue(array) inde i funktionen ExchangeHighestValue(array, (række, hvor loopet stoppede), FindHighestValue(array, (række, hvor loopet stoppede))).