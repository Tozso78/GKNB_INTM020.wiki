# 1. UML tervek
## Use Case
![Use Case](https://user-images.githubusercontent.com/15114489/72340719-f4676f80-36c8-11ea-9900-542f6605590b.png)

## Osztály diagramm

![Osztály diagramm](https://user-images.githubusercontent.com/15114489/72341079-b0c13580-36c9-11ea-8a61-7a7f4c3e9080.png)

# 2. Felhasznált 3rd party library-k:
* PyQt5: [Weboldal](https://pypi.org/project/PyQt5/) 
* OpenCV: [Weboldal](https://opencv.org/) 

# 3. A program működéséhez szükséges hardver eszközök:
* Raskberry PI 3
* USB-s Webkamera vagy Raspberry PI camera modul
* RGB led

# 4. A program működéséhez szükséges szofver felételek:
* Python 3.3+

# 5. Fejlesztési kód részletezése
## faceCapture.py

Ez a kód felelős, hogy a webkameráról elmentse a mentett képeket, egy adott mappába

Elindítja a videofelvételt
```python
 camera = cv2.VideoCapture(0)
```
Megnézi, hogy az adott user nevű mappa létezik-e, ha nem akkor létrehozza
```python
if not os.path.exists("face-images/" + name):
        os.makedirs("face-images/" + name)
```

Egy ablakban megjeleníti a webkamera képét, és 'space' billentyű lenyomására elmenti a user mappájába a képet, sorszámozva, illetve 'Esc' billenytű hatására abba hagyja a videofelvételt és meghívja a tréning modult
```python
while True:
        ret, frame = camera.read()
        cv2.imshow("Arc mentes", frame)
        if not ret:
            break
        key = cv2.waitKey(1) & 0xff

        if key == 27:
            break
        elif key == 32:

            img_name = "face-images/" + name + "/{}.png".format(image_counter)
            print(img_name)
            cv2.imwrite(img_name, frame)
            image_counter += 1
    camera.release()
    cv2.destroyAllWindows()
    train()

```

## faceTrainer.py
## faceRecognition.py
## report.py
## logonSystem.py
# 6. Képek a kész projektről