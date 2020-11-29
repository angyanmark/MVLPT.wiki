# A rendszer célja, funkciói és környezete
## Feladatkiírás
A félév során egy open source alkalmazást kell elkészíteni csapatokban. A projekt célja a tanult módszerek alkalmazása a gyakorlatban, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet vásárolni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.

Felhasznált formátumok:
* CAFF fájlformátum
  * tömörítés nélküli animációformátum
  * CIFF képek tárolására alkalmas
  * az animációhoz tartozó metaadatokat tárolja
* CIFF fájlformátum
  * tömörítés nélküli képformátum
  * pixel információkat tartalmaz
  * a képhez tartozó metaadatokat tárolja

Követelmények:
* Funkcionalitás
  * felhasználóknak kell tudni regisztrálni és belépni
  * felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
  * felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
  * a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni
* Szerver oldali funkciókövetelmények
  * CAFF feldolgozási képesség
  * teljesítménymegfontolásokból C/C++ nyelven kell implementálni
  * feladat: a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez
* Kliens oldali követelmények
  * vagy egy webes vagy iOS vagy Android implementáció

A félév során a projektet folyamatosan verziókövetve GitHubon kell fejleszteni. Az egyes mérföldkövek beadása az elkészült commithoz tartozó link leadása lesz a moodle rendszerben. 3 (+1) fázisban lesz a beadás.

## A rendszer által biztosítandó tipikus funkciók
Vázlatosan az alábbi funkciók biztosítását várjuk el a rendszertől:

Felhasználók kezelése:
* regisztráció
* bejelentkezés
* kijelentkezés

Képek kezelése:
* feltöltés
* törlés
* letöltés

## A program környezete
Az alkalmazást ASP.NET Core alapú webalkalmazás formájában valósítottuk meg Angular frontenddel. A felhasználói adatokat SQL adatbázisban tárolja az alkalmazás, az adatelérést az Entity Framework Core biztosítja.

# Megvalósítás
Az alkalmazást a feladatkiírásnak megfelelően egy webes alkalmazásként készítettük el.

Az általunk készített alkalmazást ImageStore névre kereszteltük, arra utalva, hogy a szoftver képet tárolására alkalmas.

A fejezetben áttekintést adunk a program architektúrájáról, bemutatjuk az egyes komponensek feladatait és felelősségeit, továbbá részletesen ismertetjük a használt adatmodellt és a grafikus felhasználói felület felépítését.

## Architektúra
Az ImageStore architektúrája a következő modulokra bontható:
* alkalmazásprogramozási felület (Application Programming Interface, API)
* üzleti logikai réteg (Business Logic Layer, BLL)
* adathozzáférési réteg (Data Access Layer, DAL)
* adatbázis réteg (Database Layer, DB)
* grafikus felhasználói felület (Graphical User Interface, GUI)

Ezeket kiegészítettük még két különálló komponenssel:
* közös funkciók, konstansok, kivételek, osztályok (Common)
* CAFF fájlok feldolgozására alkalmas komponens (Parser)

A szoftver architektúrája:

![image](https://user-images.githubusercontent.com/47695008/100552208-f22ce600-3285-11eb-80fc-11f767eba541.png)

A fejezet hátralévő részében az egyes komponensek feladatait és felelősségeit ismertetjük.

### Közös működés (Common)
Az ImageStore.Backend.Common projekt tartalmazza a többi projekt által használt konstansokat, kivételeket, illetve alkalmazás konfigurációs osztályokat. Ezen felül itt kaptak helyet az API kommunikációban használt DTO-k (Data Transfer Object-ek) is.

### Alkalmazásprogramozási felület (API)
Az ImageStore.Backend.Web projekt tartalmazza a backend indítási konfigurációját, valamint az API végpontok definícióját (kontrollerek). A Swagger Codegen eszköz ezek alapján képes (többek között) TypeScript-es klienst generálni, ami a frontend fejlesztése során nagyban gyorsította a munkánkat.

### Üzleti logikai réteg (BLL)
Az ImageStore.Backend.Bll projekt tartalmazza az üzleti logikát megvalósító Service osztályokat és ezek interfész leíróit. Ezeket az interfészeket hívják meg az API kontrollerek.

### CAFF fájlok feldolgozása (Parser)
A CAFF parser feladata, hogy a neki parancssori paraméterként beadott CAFF-fájlból generáljon egy előnézeti képet.

A CAFF fájl feldolgozása során fontos szerepet kapott a fájl validálása, hogy a megfelel-e a formátum leírásának. A parser C++ nyelven íródott, és ha valamiféle hibával találkozik a program visszatérési értéke -1 lesz. Ha a feldolgozás sikerült, akkor a lodepng könyvtár segítségével egy PNG előnézeti képet generál, és azt a standard outputra írja HEX encode-olva.

### Adathozzáférési réteg (DAL)
Az ImageStore.Backend.Dal projekt tartalmazza az adatbázis felépítéséhez használt entitásokat, ezek felkonfigurálását, valamint a DB létrehozáshoz szükséges migrációkat és a seedeléshez használt osztályokat.

Az adatbázist code-first elven készítettük, azaz az entitások és a köztük felállított kapcsolatok alapján az Entity Framework-re bíztuk az adattáblák generálását. Az elkészült rendszer ER diagramja az “Adat- és adatbázisterv” fejezetben látható.

### Adatbázis réteg (DB)
Az alkalmazás backend-je MS SQL adatbázis felett fut. Ennek konfigurálása az ImageStore.Backend.Web projektben, a Startup.cs fájlban található.

### Grafikus felhasználói felület (GUI)
Az ImageStore.Frontend mappában található az Angular alapú webes kliens forráskódja és a futtatáshoz szükséges függőségek.

A felhasználói felület megvalósításában az Angular Material UI komponens könyvtár nyújtott nagy segítséget. Felhasználásával igyekeztünk modern, reszponzív felületeket kialakítani.

A grafikus megjelenéshez nem készítettünk előre terveket, hanem on-the-fly jelleggel, korábbi tapasztalataink alapján vázoltuk fel a felületeket.

#### Képernyőképek

Bejelentkező képernyő:

![image](https://user-images.githubusercontent.com/47695008/100552219-0670e300-3286-11eb-8e9a-ad00ffdfcd80.png)

Feltöltött képek megtekintése:

![image](https://user-images.githubusercontent.com/47695008/100552228-1ab4e000-3286-11eb-9b8a-7f737a1ffc63.png)

Kommentek:

![image](https://user-images.githubusercontent.com/47695008/100552236-2b655600-3286-11eb-9d5e-b9a613ce6bfb.png)

## Adat- és adatbázisterv
### Az adatbázis entitás-relációs diagramja

![image](https://user-images.githubusercontent.com/47695008/100552258-50f25f80-3286-11eb-96df-f2ca3f53fb44.png)

### Entitások
* Comment
  * Tartalmazza egy komment dátumát és szövegét. Idegen kulcs mutat a kommentelő felhasználóra és a kommentelt képre.
* Image
  * Tartalmazza egy képfájl nevét és metaadatait. Idegen kulcs mutat a képet feltöltő felhasználóra.
* User
  * Beépített ASP.NET-es felhasználó entitás, kiegészítve a megfelelő navigation property-kkel. Tartalmazza egy felhasználó adatait.

# Tesztelés
A felhasznált harmadik féltől származó csomagoknak előtte alaposan utána néztünk és próbáltunk megbizonyosodni arról, hogy a lehető legbiztonságosabbat választjuk ki az elérhető megoldások közül. Ahol ezt nem sikerült kielégítően bizonyítani, ott saját megoldásokat alkalmaztunk inkább.

## Backend
A backend alkalmazásunk az OWASP .NET tippjeit figyelem előtt tartva készült.

### Roslynator
A backend fejlesztése közben folyamatosan figyelemmel voltunk a Roslynator által javasolt refaktorálási javaslatokra, ezzel elősegítve a kódunk minőségének megtartását és fejlesztését.

### Postman
A Postman fejlesztői eszköz segítségével minden API végpontunkat teszteltük különböző hitelesítési adatokkal így kizárva az authorizáció esetleges elmulasztását valamelyik végponton.

## Frontend

### ESLint + Prettier
A frontend fejlesztése közben a kódunkat egységes szabályok szerint formáztuk a Prettier segítségével és az Angular eslint szabályokat követeltük meg minden fejlesztőtől.

# Telepítési leírás
Lásd [README.md](https://github.com/angyanmark/MVLPT/blob/main/README.md), a projekt gyökérmappájában.

# A program készítése során felhasznált eszközök
* Visual Studio 2019
  * Felhasználás: fejlesztőkörnyezet, backend fejlesztéséhez
* Visual Studio Code
  * Felhasználás: fejlesztőkörnyezet, frontend fejlesztéséhez
* Swagger UI/Swagger Codegen
  * Felhasználás: API tesztelés és TypeScript API kliens generálása
* Angular Material
  * Felhasználás: UI komponens könyvtár, frontend fejlesztéshez
* Google Dokumentumok
  * Felhasználás: dokumentáció elkészítése
* GitHub
  * Felhasználás: verziókezelés
* Postman
  * Felhasználás: API tesztelés
* ESLint + Prettier, Roslynator
  * Felhasználás: Kódformázás
* Protractor
  * Felhasználás: E2E teszt

# Összefoglalás
Munkánk során megterveztük, implementáltuk illetve dokumentáltuk az ImageStore nevű online képtároló rendszert. Az elkészített alkalmazás segítségével CAFF kiterjesztésű képeket tárolhatunk és jeleníthetünk meg PNG formátumban.

A megvalósított alkalmazás 3 rétegű architektúrát használ: adatbázis réteg, üzleti logikai réteg és felhasználói felület. Az alkalmazás az adatokat SQL adatbázisban, az erőforrásokat pedig fájlrendszerben tárolja. A grafikus felhasználói felületet az Angular keretrendszerrel valósítottuk meg. Az alkalmazás képes a felhasználók képeinek rendszerezett tárolására.

Munkánk során részletes terveket készítettünk – részük jelen dokumentum tartalmát képezik – és jelentős mennyiségű implementációs munkát is végeztünk. Ennek eredményeképpen egy jól működő és megbízható alkalmazást készítettünk el, amely az elvárt alapvető igényeknek megfelel, feladatát képes ellátni.

# Továbbfejlesztési lehetőségek
Az ImageStore alkalmazással kapcsolatban számos továbbfejlesztési lehetőséget látunk.

Néhány továbbfejlesztési lehetőség:
* Felhasználókezelés bővítése:
  * Ismerős jelölő rendszer
  * Profilok módosíthatósága
* Fájlkezelési lehetőségek bővítése
  * Több metaadat támogatása, ezek automatikus kinyerése a fájlokból

A fejlesztés folyamán is odafigyeltünk ezekre a továbbfejlesztési lehetőségekre és igyekeztünk olyan tervezői döntéseket hozni, amelyek segítik a program fejlesztésének folytatását.