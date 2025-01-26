- [Uvodno o projektu](#uvodno-o-projektu)
- [Mogućnosti servisa](#mogućnosti-servisa)
- [Upute za upload resursa](#upute-za-upload-resursa)
- [Upute za pokretanje detekcije plagijata](#upute-za-pokretanje-detekcije-plagijata)
- [Moguća poboljšanja i budući rad](#moguća-poboljšanja-i-budući-rad)

## Uvodno o projektu
Cilj ovog projekta je bio napraviti servis koji će olakšati korištenje jednog od najpopularnijih alata za detekciju plagijata - JPlag.
Servis korisnicima omogućuje jednostavno definiranje i pokretanje usporedbe između dva ili više koda te spremanje rezultata usporedbe za kasniji pregled.

## Mogućnosti servisa
1. Upload resursa za detekciju plagijata:

    1.1. Upload ZIP arhive koja u sebi sadrži resurse za detekciju plagijata.

    1.2. Upload resursa za detekciju plagijata definiranjem GitHub ili GitLab repozitorija.

2. Definiranje i pokretanje usporedbe između rješenja studentskih zadaća:

    2.1. Filtriranje datoteka koje se izuzimaju iz usporedbe (velike datoteke poput slika koje bi oduzele previše vremena za usporedbu).

    2.2. Definiranje programskog jezika u kojem su rješenja napisana.

    2.3. Mogućnost usporedbe gdje se rješenja studentskih zadaća promatraju kao čisti teskt te se ne provodi geneiranje sintaksnog stabla
         specifičnog za pojedini programski jezik (korisno za usporedbu rješenja jednostavnih zadaća gdje se očekuje veliki broj slično riješenih zadaća te gdje bi
         usporedba na razini sintaksnog stabla donijela puno lažno pozitivnih plagijata).

    2.4. Definiranje koda koji se ne smije uspoređivati (korisno kada studenti zadaće rade na temelju predloška kojeg je definirao nastavnik).

    2.5. Usporedba ovogodišnjih rješenja zadaća s prošlogodišnjima (ako se neka rješenja označe kao "stara" ta rješenja se neće
         međusobno uspoređivati, ali zato će se svako ovogodišnje rješenje usporediti sa svakim prošlogodišnjim te tako otkriti prepisivanje između godina).

## Upute za upload resursa
Upload resursa za usporedbu dostupan je putem REST API-ja na putanji `/upload`. Model objekta koji se mora predati u tijelu definiran je na sljedeći način u Kotlinu:
```kotlin
data class SolutionUploadRequest(
    val zipFile: MultipartFile?,
    val repoUrl: String?,
    val branch: String?,
    val folderPath: String,
    val solutionProvider: SolutionProviderName,
    val typeOfResource: String,
    val filter: List<String>?
)
```
> ### Napomena
> Sve putanje koje se koriste u ovom odjeljku relativne su s obzirom na putanju do `resources` direktorija u projektu jer je to mjesto gdje se svi resursi 
> trenutno spremaju.

> ### Napomena
> Korištenjem ovog *endpointa* korisnik definira unaprijed resurse koji će mu biti dostupni za korištenje prilikom pokretanja detekcije plagijata.

\* Parametar `zipFile` je opcionalan i koristi se za navođenje putanje do zip arhive.

\* Parametar `repoUrl` je opcionalan i koristi se za navođenje URL-a do repozitorija (GitHub ili GitLab).

\* Parametar `branch` je opcionalan i koristi se za navođenje grane repozitorija (obvezan ukoliko je predan parametar `repoUrl`).

\* Parametar `folderPath` je obvezan te služi za specificiranje imena direktorija na serveru u kojem će se spremiti resurs (postoji i mogućnost 
definiranja putanje gdje će se resurs spremiti, npr. `web2/labos1/`).

\* Parametar `solutionProvider` je obvezan te služi za specificiranje načina dobavljanja resursa (moguće vrijednosti: `local`, `git`).

\* Parametar `typeOfResource` je obvezan te služi za specificiranje tipa resursa koji se uploada (moguće vrijednosti: `students`, `whitelist`).
Ovaj parametar na kraju služi za bolje organiziranje resursa na datotečnom sustavu servera. Ako je `typeOfResource` postavljen na `students` i
`solutionProvider` na `git`, resurs će se spremiti na putanju `git/students/folderPath/`, a ako je postavljen na `whitelist`, resurs će se spremiti na putanju
`git/whitelist/folderPath/`.

\* Parametar `filter` je opcionalan i služi za filtriranje datoteka koje se izuzimaju iz usporedbe (npr. velike datoteke poput slika koje bi oduzele previše vremena za usporedbu).

### Primjeri korištenja REST API-ja:
1. Upload ZIP datoteke sa studentskim rješenjima zadaća:
     
    ```bash
    curl --location 'http://localhost:8080/upload' \
    --form 'zipFile=@"putanja/do/ziparhive.zip"' \
    --form 'folderPath="nazivDirektorijaNaServeru"' \
    --form 'solutionProvider="local"' \
    --form 'typeOfResource="students"' \
    --form 'filter="package.json"' \
    --form 'filter="package-lock.json"'
    ```
2. Upload datoteka predloška definiranog od strane nastavnika koji se nalazi na GitHub repozitoriju:

    ```bash
    curl --location 'http://localhost:8080/upload' \
    --form 'repoUrl="https://github.com/githubtraining/hellogitworld.git" \
    --form 'folderPath="nazivDirektorijaNaServeru"' \
    --form 'solutionProvider="git"' \
    --form 'typeOfResource="whitelist"' \
    --form 'filter="package.json"' \
    --form 'filter="package-lock.json"'
    ```
## Upute za pokretanje detekcije plagijata
Pokretanje detekcije plagijata dostupno je na putanji `/run` putem REST API-ja. Modeli objekta koji se moraju predati u tijelu definirani su na sljedeći način u Kotlinu:
```kotlin
data class JPlagRunRequest(
    val solutions: List<JPlagSolutionRun>,
    val language: String,
    val subject: String,
    val fileKey: String
)
data class JPlagSolutionRun(
    val path: String,
    val solutionProvider: SolutionProviderName,
    val typeOfResource: String,
    val useAsOldSubmission: Boolean
)
```
> ### Napomena
> Sve putanje koje se koriste u ovom odjeljku relativne su s obzirom na putanju do `resources` direktorija u projektu jer je to mjesto gdje se svi resursi
> trenutno spremaju.
> ### Napomena
> Bitno je zapamtiti `folderPath`, `solutionProvider` i `typeOfResource` koji su korišteni prilikom uploada resursa ako se isti žele koristiti za detekciju plagijata.

Parametri objekta **JPlagRunRequest**:

\* Parametar `solutions` je obvezan i služi za specificiranje liste resursa tipa `JPlagSolutionRun` koji će se koristiti prilikom detekcije plagijata.

\* Parametar `language` je obvezan i služi za specificiranje programskog jezika u kojem su rješenja napisana. (Java, C, C++, Python, JavaScript, 
TypeScript, text, ... mogućnost dodavanja novih po potrebi)

\* Parametar `subject` je obvezan i služi za specificiranje predmeta za koji se rješenja uspoređuju. (parametar se koristi za definiranje imena
direktorija u kojem će se rezultati detekcije plagijata spremiti)

\* Parametar `fileKey` je obvezan i služi za specificiranje imena ZIP arhive u kojoj će se nalaziti rezultati detekcije plagijata. (ako je 
parametar `subject` postavljen na `web2`, a `fileKey` na `lab1`, rezultati će se spremiti u arhivu `web2/lab1.zip`)
)

Parametri objekta **JPlagSolutionRun**:

\* Parametar `path` je obvezan te odgovara parametru `folderPath` koji je korišten prilikom uploada resursa.

\* Parametar `solutionProvider` je obvezan te odgovara parametru `solutionProvider` koji je korišten prilikom uploada resursa.

\* Parametar `typeOfResource` je obvezan te odgovara parametru `typeOfResource` koji je korišten prilikom uploada resursa.

\* Parametar `useAsOldSubmission` je opcionalan i služi za definiranje rješenja kao starih (sva rješenja označena 
kao stara neće se međusobno uspoređivati, ali će se svako novo rješenje usporediti sa svakim 
starim te tako otkriti prepisivanje između godina).

### Primjeri korištenja REST API-ja:

> ### Napomena
> Sva studentska rješenja, uključujući nova i stara, potrebno je organizirati u direktorije na sljedeći način: `root/student1`, `root/student2`, ...
> 
> Studentskih rješenja, novih i starih, može biti proizvoljan broj, a predložaka (`whitelist` tip resursa) može biti samo jedan.
> 
> Predložak mora biti organiziran na način da nema poddirektorije, te ga je najbolje predati da izgleda kao rješenje samo jednog studenta (`root/template`).

```bash
    curl --location 'http://localhost:8080/run' \
    --header 'Content-Type: application/json' \
    --data '{
      "solutions": [
        {
          "path": "web2/labos2/",
          "solutionProvider": "local",
          "resourceType": "students",
          "useAsOldSubmission": false
        },
        {
          "path": "web2/labos2/2022",
          "solutionProvider": "local",
          "resourceType": "students",
          "useAsOldSubmission": true
        },
        {
          "path": "web2/labos2/template",
          "solutionProvider": "local",
          "resourceType": "whitelist",
          "useAsOldSubmission": false
        }
      ],
      "language": "javascript",
      "subject": "web2",
      "fileKey": "drugiLabos"
    }'
```
Nakon što je usporedba gotova, rezultat se nalazi u datoteci `resources/web2/drugiLabos.zip`. Navedena datoteka se može 
uploadati na [JPlag Report Viewer](https://jplag.github.io/JPlag/) kako bi se rezultati pregledali.

## Moguća poboljšanja i budući rad
1. Implementacija korisničkog sučelja za jednostavnije korištenje servisa.
2. Ugradnja JPlag Report Viewera u frontend aplikaciju kako bi se rezultati detekcije plagijata mogli pregledati unutar aplikacije bez potrebe
za odlazak na drugu stranicu.
3. Izlaganje više mogućnosti JPlaga putem REST API-ja. (npr. mogućnost definiranja drugačijeg algoritma grupiranja sličnih rješenja)

