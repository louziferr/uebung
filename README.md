## 🧭 Übungsaufgabe: Git und GitHub

### **Ziel**

Du lernst, ein Git-Repository zu erstellen, Änderungen zu verfolgen, Branches zu verwenden und dein Projekt auf GitHub zu veröffentlichen.

---

### **Aufgabenstellung**

#### **Teil 1: Lokales Repository**

1. Erstelle auf deinem Computer einen neuen Ordner mit dem Namen

   ```bash
   mein-projekt
   ```

2. Öffne den Ordner in deiner Kommandozeile oder deinem Terminal und initialisiere ein neues Git-Repository:

   ```bash
   git init
   ```

3. Erstelle eine neue Datei namens `README.md` und schreibe eine kurze Beschreibung deines Projekts hinein (z. B. „Mein erstes Git-Projekt“).

4. Füge die Datei zum Git-Index hinzu und erstelle deinen ersten Commit:

   ```bash
   git add README.md
   git commit -m "Initialer Commit: README hinzugefügt"
   ```

---

#### **Teil 2: Änderungen und Versionierung**

5. Erstelle eine weitere Datei namens `index.html` und füge ein einfaches HTML-Grundgerüst hinzu.
6. Überprüfe mit `git status`, welche Dateien geändert wurden.
7. Füge die Änderungen hinzu und commite sie mit einer passenden Nachricht.

---

#### **Teil 3: Branches**

8. Erstelle einen neuen Branch namens `feature-seite`:

   ```bash
   git branch feature-seite
   git checkout feature-seite
   ```
9. Füge in der `index.html` einen neuen Absatz hinzu und committe die Änderung.
10. Wechsle zurück zum Haupt-Branch (`main`) und merge die Änderungen:

    ```bash
    git checkout main
    git merge feature-seite
    ```

---

#### **Teil 4: Zusammenarbeit über GitHub**

11. Gehe auf [https://github.com](https://github.com) und erstelle ein neues Repository (z. B. **mein-projekt**).

12. Verbinde dein lokales Repository mit GitHub:

    ```bash
    git remote add origin https://github.com/<dein-benutzername>/mein-projekt.git
    git branch -M main
    git push -u origin main
    ```

13. Überprüfe auf GitHub, ob dein Projekt erfolgreich hochgeladen wurde.

---

### **Bonusaufgabe 💡**

* Erstelle eine `.gitignore`-Datei und füge darin Dateien oder Ordner ein, die nicht versioniert werden sollen (z. B. `node_modules/`, `*.log`).
* Simuliere eine Zusammenarbeit: Erstelle auf GitHub eine neue Branch, ändere etwas in der Weboberfläche und führe dann ein `git pull`, um die Änderungen lokal zu übernehmen.