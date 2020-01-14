# Felhasználói dokumentáció

## 1. A program használatához szükséges csomagok
* Python 3.3+
* PyQt5
```
pip install PyQt5
```
* Cv2
```
pip install opencv-contrib-python
```
## 2. A program indítása

A program indítása a logonSystem.py file-al történik.

A program indítása után megjelenik a fő képernyő:

(kép)

## 3. Új személy hozzáadása

Ezen az ablakon lehet a rendszerrel megtanítatni, hogy milyen arcokat ismerjen fel.

Az új személy hozzáadása ablak, az Új személy hozzáadása gomb-ra (kép) kattintással nyílik meg:

(kép)

Itt meg kell adni a felismerendő személy nevét.
A név megadása után megjelenik a kamera képe:

(kép)

A 'SPACE' gomb megnyomásával, a program képeket készít a felismerendő személyről.

A pontos felismeréshez célszerű 3-4 képet készíteni.

Amikor befejeztük a képek készítését, az 'ESC' billenytű megnyomása után, a eltárolya a személy és a hozzátartozó felismerési adatok.

## 3. Arcfelismerés

Ezen az ablakon történik a személyek felismerése.

Az Arcfelismerés ablak, a Felismerés gomb-ra (kép) kattintással nyílik meg: 

(kép)

Ha sikeres a felismerés, akkor a személy arca zöld kerettel jelölődik és a keret felett megjelenik a személy neve.

A sikeres belépés ténye, loggolódik az adatbázisba, a raspberry pi eszközön a led zölden világít.

Ha az adott személyt nem sikerült felismerni, akkor a képen a Unknown (Ismeretlen) felirat jelenik meg, és az eszközön a a led pirosan világít.

## 4. Arcfelismerés

Ezen az ablakod látszódnak a belépési információk, ami tartalmazza a belépett személy nevét, és a belépés dátumát

Az Riportablak, a Riport gomb-ra (kép) kattintással nyílik meg: 

(kép)


## 5. Kilépés

A programból a kilépés, a kilépés gombbal (kép) történik.


