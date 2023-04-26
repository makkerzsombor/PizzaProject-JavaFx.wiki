# Tesztelési Dokumentáció:

Az alap "".sql fájlban található adatokkal a tesztelési dokumentáció.

## Belépés menete:

Belépéskor egy email jelszó párossal tud belépni.
Amennyiben a bevitt mezők valamelyikét nem töltjük felugró ablakban jelzi a program, hogy mind az email mind a jelszó mezőt ki kell tölteni.
### Jó Email és Jelszó páros:
Email: ``` tesztelek@gmail.com ```

Jelszó: ``` Adminadmin1 ```

### Rossz Email / Jelszó:
A felület rossz Email/Jelszó párosnál nem adja meg, hogy melyik a rossz hanem felugró ablakban jelzi, hogy "Az adott Email/Jelszó páros nem egyezik".

Email: ``` tesztelek@gmail.com ```

Jelszó: ``` Adminadmin2 ```

### Rossz jogosultságok:
Amennyiben a felhasználó nem rendelkezik admin jogokkal a felugró ablak üzenete a "Ön nem rendelkezik Admin jogosultsággal" fog megjelenni.

Email: ``` tesztbela@gmail.com ```

Jelszó: ``` Adminadmin1 ```

### Nem található adatbázis/backend
Amennyiben nincs elindítva a backend alkalmazás vagy az adatbázis a program felugró ablakban jelzi, hogy el kell indítani azokat.

## Pizza létrehozás:

Pizza létrehozásakor meg kell adni a pizza nevét, leírását, képét és leírását.
Amennyiben valamelyik mezőt nem töltjük ki a program felugró ablakban jelzi, hogy minden mező kitöltése kötelező, továbbá a képfeltöltés is.

### Használatban lévő pizza név:
Amennyiben már használt pizza nevet szeretnénk megadni új pizza létrehozáskor a program felugró ablakban jelzi, hogy ez a pizza név már használatban van.
 
Név: ``` Húsimádó ```

Leírás: ``` Akármi lehet, ami leírja a pizzát ```

Kép: ``` Válasszon képet, amit fel szeretne tölteni ```

Ár: ``` 1250 ```

### Sikertelen képfeltöltés:
Amennyiben a kép feltöltése sikertelen a program ezt a hibát egy felugró ablak segítségével jelzi.

## Pizza Módosítás:
Pizza módosításkor meg kell változtatni a pizza tulajdonságát, amit változtatni szeretne. Lehetőség van új pizza kép feltöltésre és már fent lévő kép módosítására is.

### Használatban lévő pizza név:
Amennyiben már használt pizza nevet szeretnénk megadni pizza módosításakor a program felugró ablakban jelzi, hogy ez a pizza név már használatban van.

Név: ``` Húsimádó ```

Leírás: ``` Akármi lehet, ami leírja a pizzát ```

Kép Link: ``` Nem kell változtatni képet ```

Kép feltöltés: ``` Nem kell változtatni képet ```

Ár: ``` 1250 ```

## Felhasználó módosítás:
Felhasználó módosításkor a kijelölt felhasználóhoz tartozó összes adatot lehet változtatni (email, vezetéknév, keresztnév, jelszó, jogosultság).

### Foglalt email cím:
Amennyiben az adott email foglalt nem lehet a módosítandó felhasználó emailjét ugyanarra az értékre állítani, ilyenkor a program hibát jelez felugró ablakban.
Használt Email: ``` tesztelek@gmail.com ```

Változtatott Email: ``` tesztelek@gmail.com ```





