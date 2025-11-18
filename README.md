# media-queries-crash-kurs
erste schritte in CSS mit MediaQueries

## Einführung

```css

@media ( Bedingung ){

/* Hier kommen die CSS Anweisungen hin, die interpretiert werden,
wenn die Bedingung erfüllt ist.
*/
}
```
## Terminal wichtigste Befehle
|Befehl|Bedeutung|
|---|---|
|`dir`, `ls` | Inhaltsverzeichnis anzeigen|
|`cd` | Verzeichnis wechseln|
 
### GIT
|Befehl|Bedeutung|
|---|---|
|`git clone` | Klont ein Git-Repo|
|`git add`| Alle Dateien ins Repo übernehmen|
|`git commit -m "Text zum Commit"`| Commit erstellen|
|`git push`| Commit ins Remote Repo übernehmen|
|`git pull`| Daten vom Remote Repo ziehen|



### Typische Bedingungen

|Bedingung|Bedeutung|
|---|---|
|`max-width`|Stile gelten bis zu dieser Größe|
|`min-width`|Stile gelten ab dieser Größe|
|`orientation`| Bildschirmausrichtung `landscape` oder `portrait`|
|`screen`| Für Bildschirme gültig|
|`print`| Für Drucken gültig|
|`not`| Invertiert die Bedingung|

### Einfaches Beispiel

```css 
/*style.css*/
html,body {

width: 100%;
height: 100%;
background-color: green;
}
/* Alles bis zu einer maximalen Breite von 1024px*/

@media (max-width: 1024px){

    html, body {
        background-color: red;
    }
}

```

## Types of Breakpoints in Bootstrap

- xs (Extra small): For screens smaller than 576px.
- sm (Small): For screens 576px and up.
- md (Medium): For screens 768px and up.
- lg (Large): For screens 992px and up.
- xl (Extra large): For screens 1200px and up.
- xxl (Extra extra large): For screens 1400px and up.


### 2. Horizontal, Vertikal

Zeige an, ob der Bildschirm Querformat oder Hochformat ist.

### 3. Ausdrucken

Wenn die Seite ausgedruckt wird, soll der `large`-Inhalte ausgegeben werden und das Aussehen angepasst werden:

- Hintergrund weiss
- Schriftfarbe schwarz
- Bilder weg

### 4. 3-Spalten-Layout

Setze ein 3 Spalten-Layout mit `flex`oder `grid`um.

Anforderungen:
- `x-large` und größer: 3 Spalten
- `medium`und `large`: 2 Spalten
- `small`und kleiner: 1 Spalte