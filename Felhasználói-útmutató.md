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

![Főképernyő](https://user-images.githubusercontent.com/15114489/72328203-caa34e00-36b2-11ea-8d0c-22bb37707593.png)

## 3. Új személy hozzáadása

Ezen az ablakon lehet a rendszerrel megtanítatni, hogy milyen arcokat ismerjen fel.

Az új személy hozzáadása ablak, az Új személy hozzáadása gomb-ra (![Új személy hozzáadása](https://user-images.githubusercontent.com/15114489/72328315-00483700-36b3-11ea-93f3-0aafef4afa82.png)) kattintással nyílik meg:

![Név megadása](https://user-images.githubusercontent.com/15114489/72328427-2f5ea880-36b3-11ea-94a7-39ca93c8d36a.png)

Itt meg kell adni a felismerendő személy nevét.
A név megadása után megjelenik a kamera képe:

Zso![Arc mentés](https://user-images.githubusercontent.com/15114489/72328526-5b7a2980-36b3-11ea-8551-63c968fa52aa.png)

A 'SPACE' gomb megnyomásával, a program képeket készít a felismerendő személyről.

A pontos felismeréshez célszerű 3-4 képet készíteni.

Amikor befejeztük a képek készítését, az 'ESC' billenytű megnyomása után, a eltárolja a személy és a hozzátartozó felismerési adatok.

## 3. Arcfelismerés

Ezen az ablakon történik a személyek felismerése.

Az Arcfelismerés ablak, a Felismerés gomb-ra (![Felismerés](https://user-images.githubusercontent.com/15114489/72328596-7cdb1580-36b3-11ea-83e1-349d5469a669.png)) kattintással nyílik meg. 

Ha sikeres a felismerés, akkor a személy arca zöld kerettel jelölődik és a keret felett megjelenik a személy neve.
![Arc felismerés](https://user-images.githubusercontent.com/15114489/72421827-8632b380-3781-11ea-9abc-0c3e3c6aa57c.png)

A sikeres belépés ténye, loggolódik az adatbázisba, a raspberry pi eszközön a led zölden világít.

![Arc felismerés](https://user-images.githubusercontent.com/15114489/72422208-4cae7800-3782-11ea-9629-9dbb7957e82e.png)


Ha az adott személyt nem sikerült felismerni, akkor a képen a Unknown (Ismeretlen) felirat jelenik meg, 

![Arc felismerés](https://user-images.githubusercontent.com/15114489/72421905-afebda80-3781-11ea-86f2-215214d9c51a.png)

és az eszközön a a led pirosan világít.

![Arc felismerés](https://user-images.githubusercontent.com/15114489/72422107-1c66d980-3782-11ea-96c4-391593096116.png)



## 4. Riportolás

Ezen az ablakod látszódnak a belépési információk, ami tartalmazza a belépett személy nevét, és a belépés dátumát

Az Riportablak, a Riport gomb-ra (![Riport](https://user-images.githubusercontent.com/15114489/72328732-c3c90b00-36b3-11ea-807a-5a3fc1a28f6f.png)) kattintással nyílik meg: 

![Riport ablak](https://user-images.githubusercontent.com/15114489/72328809-ece99b80-36b3-11ea-9896-e3b772f7b9a1.png)


## 5. Kilépés

A programból a kilépés, a kilépés gombbal (![Kilépés](https://user-images.githubusercontent.com/15114489/72328868-08ed3d00-36b4-11ea-99fa-07af15968e83.png)) történik.


