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