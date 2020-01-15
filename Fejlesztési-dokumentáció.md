# 1. UML tervek
## Use Case
![Use Case](https://user-images.githubusercontent.com/15114489/72340719-f4676f80-36c8-11ea-9900-542f6605590b.png)

## Osztály diagramm

![Osztály diagramm](https://user-images.githubusercontent.com/15114489/72341079-b0c13580-36c9-11ea-8a61-7a7f4c3e9080.png)

# 2. Áramöri tervek
![Áramköri terv](https://user-images.githubusercontent.com/15114489/72411690-c38c4680-376b-11ea-9a91-4b06bfd50748.png)

![Áramköri terv](https://user-images.githubusercontent.com/15114489/72374477-ae330000-370a-11ea-8e5e-e7504b004333.png)

# 3. Felhasznált 3rd party library-k:
* PyQt5: [Weboldal](https://pypi.org/project/PyQt5/) 
* OpenCV: [Weboldal](https://opencv.org/) 

# 4. A program működéséhez szükséges hardver eszközök:
* Raskberry PI 3
* USB-s Webkamera vagy Raspberry PI camera modul
* RGB led

# 5. A program működéséhez szükséges szofver felételek:
* Python 3.3+

# 6. Fejlesztési kód részletezése
### faceCapture.py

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

### faceTrainer.py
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


### faceRecognition.py
Ez a kód felelés a már megtanított arc felismeréséért

Az eltárolt arcok nevének kiolvasása faceid sorrendben a kiiratáshoz a webkamera képére, az adatbázisból
```python
    conn = sqlite3.connect('database/logonSystem.db')
    cur = conn.cursor()
    cur.execute('CREATE TABLE IF NOT EXISTS userLogon (name text, logonDate text)')
    conn.commit()
    cur.execute('SELECT name FROM userData order by faceid')
    rows = cur.fetchall()

    for row in rows:
        names.append(row[0])
        loggedIn.append(0)
```

Beállítjuk hogy az RGB led vezérlő lábai hányas pinre vannak kötve az eszközön, ezzel tudjuk majd vezérelni hogy a led milyen színnel égjen
```python
  led_red = LED(16)
  led_green = LED(20)
```

Elindítjuk az arcfelismerést.
A kamera által felvett képek szürkeskássá alakítjuk és megnézzük találunk-e rajta arcot.
Ha igen, akkor bekeretezzük, és megnézzük hogy a megtalált arc megvan-e nálunk, ha megvan, akkor bekapcsoljuk a ledet zöld szinnel, a belépés idejét elmentjük az adatbázisba, és küldünk egy emailt a belépés tényéről
Ha nem találtunk ilyen arcot, akkor Unknown feliratot teszünk ki a videora és a piros szinnel kapcsoljuk be a ledet.
Az arcfelismerés addig megy, amig 'Esc'-et nem nyomunk
```python
while True:
        ret, img = camera.read()
        gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
        faces = face_cascade.detectMultiScale(
            gray,
            scaleFactor=1.2,
            minNeighbors=5,
            minSize=(20, 20)
        )

        for (x, y, w, h) in faces:
            cv2.rectangle(img, (x, y), (x + w, y + h), (0, 255, 0), 2)
            face_id, confidence = recognizer.predict(gray[y:y + h, x:x + w])

            if round(100 - confidence) > 40:
                led_red.off()
                led_green.on()
                name = names[face_id - 1]
                confidence = "  {0}%".format(round(100 - confidence))
                if loggedIn[face_id - 1] == 0:
                    print(name)
                    loggedIn[face_id - 1] = 1;
                    cur.execute("INSERT INTO userLogon VALUES ('" + str(name) + "', datetime('now'))")
                    conn.commit()
                    sendemail(name)
            else:
                led_green.off()
                led_red.on()
                name = "unknown"
                confidence = "  {0}%".format(round(100 - confidence))

            cv2.putText(img, str(name), (x + 5, y - 5), font, 1, (255, 255, 255), 2)
            # cv2.putText(img, str(confidence), (x + 5, y + h - 5), font, 1, (255, 255, 0), 1)

        cv2.imshow('Arc felismeres', img)
        key = cv2.waitKey(10) & 0xff  # Press 'ESC' for exiting video
        if key == 27:
            break
```
Ez a funkció végzi az email küldést a meghatározott címre, ami elküldi hogy ki lépett be
```python
def sendemail(name):
    email_user = ''
    email_password = ''

    sent_from = email_user
    to = ['hu@hu.hu']
    subject = 'Sikeres belepes'
    body = 'Sikeres belepes:' + name
    email_text = """\
    From: %s
    To: %s
    Subject: %s

    %s
    """ % (sent_from, ", ".join(to), subject, body)

    try:
        server = smtplib.SMTP('smtpserver', 25000)
        server.ehlo()
        server.login(email_user, email_password)
        server.sendmail(sent_from, to, email_text)
        server.close()

        print
        'Email sent!'
    except:
        print('Hiba történt:' , sys.exc_info()[0])
```

### report.py
Ez a kód jeleníti meg a sikeres belépéseket egy táblázatba

Lekérdezzük az adatbázisból az elmentett adatokat, beállítjuk a táblázat oszlopait majd afejlécének a neveit
és a kinyert adatokból feltöltjük a táblázat sorait
```python
def createTable(self):
        # Create table
        conn = sqlite3.connect('database/logonSystem.db')
        cur = conn.cursor()
        cur.execute('SELECT * FROM userLogon')
        rows = cur.fetchall()
        conn.close()

        currentRow = 0
        self.tableWidget.setRowCount(len(rows))
        self.tableWidget.setColumnCount(2)
        self.tableWidget.setHorizontalHeaderLabels(['Név', 'Belépés dátuma'])

        for row in rows:
            self.tableWidget.setItem(currentRow, 0, QTableWidgetItem(row[0]))
            self.tableWidget.setItem(currentRow, 1, QTableWidgetItem(row[1]))
            currentRow = currentRow + 1
```
### logonSystem.py

Ez a kód felelős az alkalmazás főképernyőjének a megjelenítéséről, ahonnan a program összes funkciója elérhető

Létrehozzuk a fő ablakot, a toolbar-ra a megfelelő ikonokkal, és bekötjük mögé a funkciókat
```python
class MainWindow(QMainWindow):

    def __init__(self):
        super().__init__()
        self.initUI()

    def faceRecognition(self):
        recognize()

    def faceTraining(self):
        name, ok = QInputDialog.getText(self, "Név megadása", "Név")
        if ok:
            capture(name)

    def report(self):
        self.report = report.Report()

    def initUI(self):
        text_edit = QTextEdit()
        self.setCentralWidget(text_edit)

        # Arcfelismerés menü
        recog_act = QAction(QIcon('images/face-recognition.png'), 'Felismerés', self)
        recog_act.setShortcut('Ctrl+F')
        recog_act.setStatusTip('Arc felismerés')
        recog_act.triggered.connect(self.faceRecognition)

        # Traning menü
        training_act = QAction(QIcon('images/face-training.png'), 'Új személy hozzáadása', self)
        training_act.setShortcut('Ctrl+T')
        training_act.setStatusTip('Új személy hozzáadása')
        training_act.triggered.connect(self.faceTraining)

        # Riportok menü
        report_act = QAction(QIcon('images/report.png'), 'Riport', self)
        report_act.setShortcut('Ctrl+R')
        report_act.setStatusTip('Riport')
        report_act.triggered.connect(self.report)

        # Kilépés menü
        quit_act = QAction(QIcon('images/quit.png'), 'Kilépés', self)
        quit_act.setShortcut('Ctrl+Q')
        quit_act.setStatusTip('Kilépés')
        quit_act.triggered.connect(self.close)

        self.statusBar()
        toolbar = self.addToolBar('MainToolbar')
        toolbar.addAction(recog_act)
        toolbar.addAction(training_act)
        toolbar.addAction(report_act)
        toolbar.addAction(quit_act)

        self.setGeometry(300, 300, 800, 600)
        self.setWindowTitle('Beléptető rendszer')
        self.show()


```
# 7. Képek a kész projektről

## Az összeállított rendszer működés közben
![AZ elkészül projekt](https://user-images.githubusercontent.com/15114489/72412162-f7b43700-376c-11ea-8ae4-0a5f8aecd180.png)

## Főképernyő

![Főképernyő](https://user-images.githubusercontent.com/15114489/72328203-caa34e00-36b2-11ea-8d0c-22bb37707593.png)

## Arcfelismerés képernyő

![Arcfelismerés képernyő](https://user-images.githubusercontent.com/15114489/72328669-a2681f00-36b3-11ea-9d3c-e14c552cdc11.png)

## Riport képernyő

![Riport képernyő](https://user-images.githubusercontent.com/15114489/72328809-ece99b80-36b3-11ea-9896-e3b772f7b9a1.png)