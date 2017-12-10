# Gruppedannelse program
## **Parametre**
Enumeration med personlighedstypekategorier: visionary = 1, idealist, conductor og troubleshooter.

Structs:
* belbinTestData:
    Indeholder personlighedstyper.
* person:
    Indeholder navn, køn, personlighedstypekategori og belbinTestData.
* group:
    Indeholder et array med medlemmer af gruppen (members[6]).
    Indeholder også gennemsnitsværdien for personlighedstyperne af datatypen int.

## Algoritme
PersonDataAssignment overfører al data fra en tekstfil til array med alle personer og deres værdier for personlighedstyper.

### Tekstfil indskrivning
Skrives med personer nedad _i_ siden. Der er mindst ét mellemrum mellem hver værdi. Værdierne skal angives i følgende rækkefølge:

Navn, køn (M eller F), plant, monitor evaluator, specialist, shaper, implementer, completer/finisher, coordinator, teamworker og resource investigator.

### Generering af matrix
Antal grupper noteres som _n_.
Der laves et array med _n_ antal grupper (_struct group_).
I den først runde placeres der én person i hver gruppe.

Der defineres en funktion, som returnerer størrelsen af en gruppe (int GroupSize(group Group)) (group er datatypen på det gruppe struct).
Der defineres også en funktion, som regner gennemsnittet for hver Belbin type i hver gruppe (void CalculateAverage). I et for-loop som kører det antal gange, som der er gruppemedlemmer regner gruppens gennemsnitsværdi for hver personlighedstype. I gruppens struct er der gennemsnitsværdier deklareret, som mangler at blive initialiseret. Disse bliver nu initialiseret med deres gennemsnitsværdi i gruppen. Input parametre er gruppen (struct) of array størrelsen.

Et array dannes med to koordinater, eksempelvis "_MatrixArray[i][j]_" af datatypen _matrix_ (matrix struct). Ved i-koordinaten er der n antal personer, som skal placeres i grupper. Ved j-koordinaten er alle grupper, som er angivet ved antal studerende divideret med gruppestørrelsen. Det vil sige, at _MatrixArray_ skal deklareres med _MatrixArray[n][n]_, da begge sider skal være lige store.

Der laves et for-loop, som ved hvert gennemløb skifter n-antal personer med de næste n-antal personer. Ved hvert gennemløb er der et nyt for-loop, som går igennem alle rækker. Inden i dette for-loop laves et tredje for loop, som går igennem alle elementerne i rækken. Ved hvert element bruges nedenstående formel til at regne værdierne for hver "_kasse_".

Når alle rækker er kørt igennem, og inden n-antal personer bliver erstattet med den næste n-antal personer, kaldet HungarianAlgorithm (beskrevet senere) med matrix array som parameter. Denne funktion kaldes hver gang, nuværende n-antal personer i i-rækken bliver erstattet med de næste n-antal personer, altså efter det to inderste loops' gennemløb.

**Værdier i Array**

I hver kasse bruges en formel til at finde forskellen.

_p_ noteres som person, _g_noteres som gruppe og _pl_ noteres som personlighedstype (Belbin type). Formlen finder summen af forskellene mellem personens Belbin type og gruppens gennemsnitlige Belbin type. Den definerede funktion, som regner gennemsnittet for gruppen Belbin typer bruges til gruppen Belbin type:

Formlen er defineret, og har en gruppe og person som input paramter.
![](https://github.com/MrPekar98/GruppedannelseProgram/blob/master/Matrix%20formel.png)

Der laves to for-loops, som tæller i op med én, når det andet for-loop, som tæller j op er kørt helt igennem. Når funktionen, som regner ligningen kaldes, kaldes den med det store array med alle personer med index _i_ og med det array, som har alle grupperne med index j. Ligningen i funktionen bruger CalculateAverage til at finde gruppens gennemsnit for de forskellige personligheds typer.

### Ungarsk algoritme
**Hoved funktion til algoritmen (void HungarianAlgorithm(matrix *MatrixArray))**

Der defineres en hoved funktion, som samler alle funktioner til den ungarske algoritme i én funktion. Denne funktion har kun matrix array, som formel parameter.

Der laves her et for-loop, som går igennem hver række. Ved hvert loop gennemløb kaldes nedenstående funktion _FindHighestValues_ med input parametrene MatrixArray og den variabel, som bliver talt op i loopet.

Efter dette for-loop til step 1 laves et nyt for-loop til step 2, som går igennem alle kolonner. I hvert gennemløb er der en if-statement, som tester, om der er mere end ét 0 i en kolonne ved kald af funktionen MoreZeroesExistRow. Hvis dette er sandt, så køres step 1 igen ved at kalde FindHighestValues med input parametrene MatrixArray og MoreZeroesExistRow(MatrixArray, (variabel, som tælles op i dette for-loopet)). I dette for-loop til step 2 er der også en _counter_ der er sat til 0. Denne _counter_ tælles op med 1 for hver gang en if-statement er sand i loopet. Når for-loopet til step 2 er kørt færdigt er der en ny if-statement og else-statement. Hvis _counter_ er lig med 0, skal der springes videres til _Tilføjelse af personer til grupper_, ellers går algoritmen videre til step 3 (inde i else-blokken).

**Step 1**

Der defineres en funktion FindHighestValues:

**void FindHighestValues(matrix *MatrixArray, int row)**

Denne funktion skal finde de højeste værdi for en person (række i matrix), og minusse alle værdierne i rækken med den højeste værdi, så man ender med mindst én værdi, der er 0 og resten er negative.

Der laves et for-loop, som går igennem alle elementerne i rækken _row_. En integer _counter_ er sat til -100. Hvis værdierne i rækken ikke er 0 og er højere end _counter_, sættes counter lig med værdien i denne "_kasse_". Herefter, når for-loopet har kørt igennem alle elementerne i rækken kaldes ZeroHighestValue med MatrixArray, rækkenummer _row_ og counter.

**void SubstractByHighestValue(matrix *MatrixArray, int row, int value)**

Der laves en for-loop, som går igennem alle værdierne i rækken _row_. Alle værdierne skal trækkes fra med _value_.

**Step 2**

Der skal tjekkes, om der er flere 0'er i samme kolonne. Hvis dette er tilfældet, skal step 1 køres igen. De fleste gange vil der komme et fuldendt resultat ved dette step, men efter step 1 er kørt skal step 2, hvor der laves denne kontrol køres, da det godt kan opstå, at det ikke løser problemet. Hvis at gentage step 1 én gang ikke virker, går algoritmen videre til step 3.

I dette step laves en if-statement og en else-statement. Hvis der ikke er flere en et 0 i en kolonne, så springes der til _Tilføjelse af personer til grupper_, som er det sidste step efter step 4, hvor personerne bliver tilføjet til grupperne. Denne if-statement sker i hoved funktionen til denne algoritme efter step 1 er kaldt (efter for-loopet).

Der defineres en funktion:

**int MoreZeroesExistRow(matrix *MatrixArray, int column)**

Denne funktion er en boolean, som returnerer, om der er mere end et 0 eller ej. Man angiver en input parameter for _column_, så funktionen ved, hvilken kolonne den skal kigge i. I funktionen er der deklareret en int counter, som er sat til 0. Funktionen bruger et for-loop til at gå alle elementerne igennem i den bestemte kolonne. Hver gang et element i kolonnen er 0 tælles _counter_ op med 1. Hvis _counter_ er større end 1, så returneres rækkenummeret, altså den variabel, der bliver talt op i for-loopet (typisk _i_). Hvis loopet kører helt i bund uden at møde mere end et 0, så returneres 0.

I denne if-statement, som der tidligere blev beskrevet i dette step tjekkes der, om denne funktion (MoreZeroesExistPosition) er sand. Enten returnerer funktionen 0 (falsk) eller rækkenummeret på, hvor det andet 0 findes (sand). Hvis denne if-statement er sand, så køres step 1 én gang til og kun én gang til.

**Step 3**

Der defineres en void funktion. Denne void funktion har to for-loops. Det yderste for-loop går igennem alle kolonner, men det inderst for-loop går igennem alle elementerne i hver kolonne. Der er defineret en int _counter_, som er sat til 0. Hver gang der er et element i en kolonne, som er 0, tælles counter op med 0. Hver gang denne _condition_ er sand (værdien er 0), så er der en ny if-statement (nested if-statement) efter, at counter er blevet talt op med en, som tester, som counter er lig med 1. Hvis dette er sandt, sættes dette elementets mark medlem i dens struct lig med 'A'. Ellers, hvis counter er større end 1 sættes elementets mark medlem i dens struct lig med 'U'. Denne funktion kaldes i hoed funktionen til den ungarske algoritme.

Der defineres en ny void funktion, som kaldes efter det yderste for-loop i den ovennævnte void funktion er kørt igennem. I denne void funktion er er to for-loops, hvor den yderste går igennem alle rækker og det inderste for-loop går igennem alle elementerne i hver række. Der deklareres en int _counter_, som sættes lig med 0. Der er en if-statement i det inderste for-loop, som tester, om elementet loopet er nået til er 0. Hvis dette er sandt tælles counter op med en. Herefter i denne if-statement laves der en ny if-statement (nested if-statement), som tester, om counter er lig med 1, og om elementets mark medlem fra dens struct ikke er lig med 'U'. Hvis dette er sandt sættes elementets mark element lig med 'A'. Ellers, hvis counter er større end en, sættes elementets mark medlem fra dens struct lig med 'U'.

Der defineres nu en ny void funktion, som kaldes i hoved funktionen til den ungarske algoritme lig efter ovennævnte funktion er blevet kaldt. I denne funktion skal nogle rækker og kolonner markeres med "streger".
I denne funktion laves to for-loops. Det yderste for-loop går igennem alle rækker, mens det inderste for-loop går igenne, hver rækkes elementer. Der defineres en int _counter_. I det inderste for-loop er der en if-statement, som tester, om elementets mark medlem er lig med 'A'. Hvis dette er sandt, tælles _counter_ op med en. Når det inderste for loop er kørt igennem er der en ny if-statement, som tester, om _counter_ er lig med 0. Hvis dette er sandt laves et nyt for loop, som går igennem alle elementerne i samme række og sætter deres mark medlem til 'X'.

**Step 4**

**Tilføjelse af personer til grupper**

**void AddPerson(matrix *MatrixArray)**

Der defineres en funktion (AddPersons), som tager MatrixArray, som input parameter. Der er et for-loop, som går igennem alle grupper (kolonner). Inde i dette for-loop er er der et andet for-loop, som går igennem alle personerne. Hvis der er en person, som har værdien 0, så tilføjes denne person til gruppen. Grupperne ligger i et array (array af grupper). Hvis _i_ er variablen, der bliver talt op i det yderste for-loop og _groups_ er navnet på det array, som indeholder grupperne, så tilføjes personen således:

groups[i].members[GroupSize(groups[i])] = person; (Se under Generering af matrix).