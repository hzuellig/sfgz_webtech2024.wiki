# Grid
Im Unterschied zu Flexbox ist bei Grid die Alignierung über Zeilen und Spalten möglich – also in zwei Richtungen. 
Durch die Platzierung im Grid ist es auch möglich, mit Weissraum im Raster zu arbeiten.  
<br/><br/>
<img src="images/grid.png" width="300"/><br/>
Mit Grid sind auch Überlagerungen von Elementen möglich (mit Flexbox alleine nicht). 
<br/><br/>
<img src="images/grid-ueberlagerung.png" width="300"/><br/>

# Einführung Grid 
Wei bei Flexbox wird auch bei Grid die Property `display:grid` für das Parent Element gesetzt. Dann wird der Raster (Anzahl und Breite von Zeilen und Spalten) definiert. Im Chrome und im Firefox kann man sich den Grid anzeigen lassen. Die Spalten und Zeilen sind durchnummeriert, die Nummern beginnen bei 1.
```css
.parentcontainer{
    display:grid; 
    grid-template-columns: 1fr 1fr 1fr; /* 3 Spalten fr für fraction */
    /*grid-template-columns: repeat(3, 1fr); Alternative Schreibweise für oben mit repeat*/
    grid-template-rows: 1fr 1fr 1fr; /* 3 Zeilen */
    
}
.child{
    border:1px dotted blue;
    padding:1rem;
    margin:1rem;
}
```
```html
<div class="parentcontainer">
    <div class="child special">1</div>
    <div class="child">2</div>
    <div class="child">3</div>
    <div class="child">4</div>
</div>
```
<br/>
<img src="images/grid-chrome.png" width="600"/><br/>
Standardmässig werden die Kindelemente von links nach rechts und oben nach unten eingefüllt. 
Die Kindelemente können aber auch explizit platziert werden. Diese Angaben gibt man beim Kind selber ein. Die Angaben `grid-column: 1 / 3;` und `grid-row: 1 / 3;` beziehen sich auf die Nummern der Spalten und Zeilen. Das Element soll den Grid von Spalte 1 bis 3 ausfüllen. <br/>


```css
.parentcontainer{
    display:grid; 
    grid-template-columns: 200px 1fr 1fr; 
    grid-template-rows: 200px 1fr 1fr; /* 3 Zeilen */
}
```

```css
.special {
            grid-column: 1 / 3;
            grid-row: 1 / 3;
            /* grid-area: 1 / 3 / 1 / 3; Kurzschreibweise Area row-start/col-start/row-end/col-end*/
            background-color:rgba(0,0,255,0.3)
        }
```
<br/>
<img src="images/grid-chrome2.png" width="600"/><br/>

*** 

### Fraction Unit fr
Grideinteilungen können mit jeder beliebigen Längeneinheit definiert werden. Grid führt auch eine zusätzliche Längeneinheit ein, um die Erstellung flexibler Einteilungen zu erleichtern. Die neue Längeneinheit `fr` (fraction) nimmt den verfügbaren Platz nach Abzug aller fixer Angaben und teilt ihn gemäss dem Anteil an der Summe der `fr` auf. Im ersten Beispiel oben ist das ein Drittel des verfügbaren Platzes pro Einheit -> es sind drei `fr` insgesamt und kein fixes Mass. <br/>

Im zweiten Beispiel wird `fr` mit fixem Mass kombiniert: vom verfügbaren Platz gehen fix 200px an die erste Spalte (bzw. Zeile). Vom restlichen Platz bekommen die zweite und dritte je die Hälfte. Ein Use Case dazu könnte ein Logo sein, dem man im Grid eine fixe Spaltenbreite zuweist. Die restlichen Spalten wären flexibel. <br/>
Ausgezeichnetes Grid Cheatsheet: https://yoksel.github.io/grid-cheatsheet/

## Layout Areas definieren 
<img src="images/grid-areas.png" width="600"/><br/>


```css
 .parent {
            display: grid;
            grid-template-areas:
                "head head head"
                "aside main main"
                "aside foot foot";
        }

```
Über die property `grid-template-areas`kann man Layoutbereiche festlegen und benennen. Im obigen Beispiel ein Raster von 3*3 Feldern. Im CSS wird Zeile für Zeile aufgeführt, jeder Begriff steht für eine Spalte. Soll eine Feld leer bleiben, so setzt man einen Punkt. Im Bsp. unten ist das erste Feld der mittleren Zeile leer.
```css
 .parent {
            display: grid;
            grid-template-areas:
                "head head head"
                ". main main"
                "foot foot foot";
        }

```
Dann kann einer Klasse ein Bereich zugewiesen werden.

```css
.header {
            grid-area: head;
        }

.aside {
            grid-area: aside;
        }

.main {
            grid-area: main;
        }

.footer {
            grid-area: foot;
        }
```
***
# Übungen 
Praxis: Mache die vier Übungen auf Mozilla. https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Grid_skills 
Zum Nachlesen kannst du diese Seite und das Cheatsheet benutzen. 

* https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Grids <br/>
* https://yoksel.github.io/grid-cheatsheet/

Analog zu flexboxfroggy gibt es CSS Grid Garden:
<br/>
https://cssgridgarden.com/#de <br/>

# Tutorial Plakat bauen
In diesem Tutorial baut ihr das untenstehende Typoplakat von Josef Müller Brockmann mit der Überlagerung der beiden Wörter in CSS Grid auf.<br/>
<img src="images/typo-grid-vorlage.png" width="400"/><br/>

Grid erstellen, wir nehmen die Einheit `vw`, um die Grösse der Einteilungen abhängig vom Viewport zu machen. Für die Zeilen nehmen wir ebenfalls `vw`, damit sich der Raster flexibel in Bezug auf eine Grösse verhaltet. So können wir sicherstellen, dass die Proportionen der Grideinheiten konsistent bleiben, wenn sich die Fenstergrösse ändert. Die Vermassung der Vorlage ergab ein Verhältnis von Breite zu Höhe von 1.3, das ergibt 14:1.3 -> gerundet 10.75 <br/>
Um die Helvetica zu ersetzen, nehmen wir die Roboto. Die Fontgrösse machen wir hier ebenfalls abhängig vom Viewport (nicht zu empfehlen für Laufschrift). Für die Grösse ergibt das Pröbeln `32vw`. 

```css
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@700&display=swap');
body{
    background-color:black;
}
.brockmanngrid{
    display:grid;
    grid-template-columns: repeat(7,14vw); /* https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns*/
    grid-template-rows: repeat(7,10.75vw);
}
.der {
    grid-column: 1 / 5;
    grid-row: 3 / 6;
    font-family: 'Roboto', sans-serif;
    font-weight: 700;
    font-size: 32vw;
    color: #62a792;
    }
        
    .film {
        grid-column: 3 / 8;
        grid-row: 3 / 6;
        font-family: 'Roboto', sans-serif;
        font-weight: 700;
        font-size: 32vw;
        color: #f3f6e5;
    }

```
Im HTML bauen wir einen Container, dem wir die Klasse brockmanngrid geben und zwei Kind-Elemente, die die beiden Worte platzieren:
```html
    <div class="brockmanngrid">
        <div class="der">
            der
        </div>
        <div class="film">
            Film
        </div>
    </div>  
```
Probiere analog die informativen roten Texblöcke zu setzen und zu stylen! Mache drei Infoeinheiten und vergib drei Klassen `ort`, `datum`, `opening`. Die rote kleine Schrift definieren wir in `em`, um sie lesbar zu halten. Du kannst eine Klasse `.redfont` erstellen und sie den neuen Kind-Elementen zuweisen. 
```css
.redfont {
            font-family: 'Roboto', sans-serif;
            font-weight: 300;
            color: #de130f;
            font-size: 1em;
        }
```
Ein Element kann mehrere Klassen haben. Du trennst die Namen dann einfach mit einem Leerschlag.
```html
<div class="ort redfont">
            Kunstgewerbemuseum Zürich <br/> Ausstellung
</div>
```
Für die Alignierung innerhalb der Grid Zellen benutzt du das ausgezeichnete Cheat Sheet: 
https://yoksel.github.io/grid-cheatsheet/#section-column-align
Dort findest du die Properties, um Inhalt mittig oder am unteren Rand auszurichten. 

### Fertige Lösung?


