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
Ez a kód felelős azért, hogy az elmentett képeken felismerja az arcokat és azokat megtanulja felismerni.

Beállítjuk hogy a képek elemnzésénél a Haar objektum felismerést akarjuk használni az arc felismeréséhez.
```python
  cascade = cv2.CascadeClassifier('cascades/haarcascade_frontalface_default.xml')
```

Az SqlLite adatbázisban megnézzük hogy létezik-e a userData tábla, ha nem akkor létrehozzuk, majd törlünk minden adatot 
```python
 conn = sqlite3.connect('database/logonSystem.db')
    cur = conn.cursor()
    cur.execute('CREATE TABLE IF NOT EXISTS userData (faceid int, name text)')
    cur.execute('DELETE FROM userData')
    conn.commit()
```

Megkeressük hogy helyileg hol van az arcokat tartalmazó mappa
```python
 face_images = os.path.join(os.getcwd(), "face-images")
```

Végig megyünk a képeket tartalmazó mappákon (a mappa neve lesz a felhasználó neve)
A képeket szürkeskálássá alakítjuk (jobb a felismerés így), majd megnézzük hogy találunk-e arcot a képen.
Ha találunk akkor a faceid, és a nevet elmentjük az adatbázisba, majd megtanitjuk a felismert arcot a rendszerre és elmentjük egy yml fileba.
```python
for root, dirs, files in os.walk(face_images):
        for file in files:
            if file.endswith("jpeg") or file.endswith("jpg") or file.endswith(
                    "png"):
                path = os.path.join(root, file)
                person_name = os.path.basename(root)
                if prev_person_name != person_name:
                    face_id = face_id + 1
                    prev_person_name = person_name

                    gray_image = Image.open(path).convert("L")

                    cropped_image = gray_image.resize((550, 550), Image.ANTIALIAS)
                    image = numpy.array(cropped_image, "uint8")

                    # arcfelismerés
                    faces = cascade.detectMultiScale(image, scaleFactor=1.5, minNeighbors=5)
                    for (x, y, w, h) in faces:
                        print(str(face_id) + " : " + person_name)
                        cur.execute("INSERT INTO userData VALUES (" + str(face_id) + ", '" + person_name + "')")
                        roi = image[y:y + h, x:x + w]
                        region_of_interest_array.append(roi)
                        face_id_array.append(face_id)
                        recognizer.train(region_of_interest_array, numpy.array(face_id_array))
                        recognizer.save("face-trainner.yml")
                    conn.commit()
```


## faceRecognition.py
## report.py
## logonSystem.py
# 6. Képek a kész projektről