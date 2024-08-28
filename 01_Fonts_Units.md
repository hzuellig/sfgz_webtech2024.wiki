# Fonts

## font-family Attribut
Die Eigenschaft font-family gibt eine Liste von Schriftarten an, von der höchsten Priorität bis zur niedrigsten. Der Browser checkt der angegebenen Reihenfolge nach, ob er die Schrift besitzt. Falls nicht geht er weiter.<br/>
Ohne Anführungszeichen: Font Familie auf dem Rechner geladen.
Mit Anführungszeichen: Generischer Name, Schrift wird von Font Server oder über CSS mitgeliefert.<br/>

```css
.serifen{
     font-family: Georgia, serif;
}
.serifenlos{
     font-family: "Gill Sans", sans-serif;
}
```

### Web Safe Fonts 
Was sind websichere Schriftarten?<br/>
Websichere Schriftarten sind Schriftarten, die universell in allen Browsern und auf allen Geräten installiert sind. Allerdings gibt es keine 100%ig sicheren Schriftarten. Es besteht immer die Möglichkeit, dass eine Schriftart nicht gefunden wird oder nicht richtig installiert ist. -> https://www.cssfontstack.com/ <br/>

Daher ist es sehr wichtig, immer Ausweichschriften zu verwenden. <br/>

Das bedeutet, dass du in der Eigenschaft font-family eine Liste ähnlicher "Ersatzschriftarten" hinzufügen solltest. Wenn die erste Schriftart nicht funktioniert, probiert der Browser die nächste aus, und die nächste, und so weiter. Beende die Liste immer mit einem generischen Schriftfamiliennamen.<br/>


## Fonts einbinden
Adobe Fonts: https://fonts.adobe.com/fonts <br/>
Google Fonts <br/>
Wenn du keine der Standard-Schriftarten in HTML verwenden möchtest, kannst du Google Fonts verwenden.<br/>
https://fonts.google.com/ <br/>
Google Fonts generiert dir einen CSS @import Befehl, um die Schrift von ihrem Server zu laden. <br/>
Du bekommst auch ein Beispiel der Syntax, um die Font einem Element zuzuweisen.
```html
<head>
<style>
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Mono&family=Roboto:wght@100&display=swap');
body {
  font-family: 'Roboto', sans-serif;

}
</style>
</head>

```
Andere Font Anbieter <br/>

Fontlizenzen <br/>
Mieten pro Monat<br/>
https://typekit.com<br/>
https://fonts.com <br/>

Fonts einmalig kaufen<br/>
https://urwpp.de<br/>

Views kaufen<br/>
https://linotype.com<br/>
https://fontshop.com<br/><br/>

Gratis Fonts <br/>
https://velvetyne.fr/ <br/>
https://typotheque.genderfluid.space/index.html<br/>

Fonts finden:<br/>
https://fontsinuse.com/<br/>

Fonts aus Bildern erkennen:<br/>
https://www.whatfontis.com/<br/>

### @font-face Anweisung
Die CSS Regel @font-face legt eine benutzerdefinierte Schriftart fest, mit der Text angezeigt werden soll; die Schriftart kann entweder von einem Remote-Server oder von einer lokal auf dem eigenen Computer installierten Schriftart geladen werden. Das Attribut `src` gibt Verweise auf Font-Ressourcen an, einschließlich Hinweisen auf das Font-Format und die Technologie. Es ist erforderlich, damit die @font-face-Regel gültig ist.

```css
@font-face {
    font-family: "Open Sans";
    src: url("/fonts/OpenSans-Regular-webfont.woff2") format("woff2");
}
```
Welches Fontformat sollte man benutzen? <br/>
Die Web Open Format-Datei WOFF ist eine ausschließlich für das Internet bestimmte, komprimierte Version der oben genannten Formate. Dies bedeutet, dass die Schriftarten schneller heruntergeladen werden, wenn sie auf einer Website angezeigt werden. 
<br/>
Es gibt eine neue Version von WOFF, WOFF 2.0, die eine verbesserte Komprimierung bietet. WOFF 2.0 ist das beste Format für das Web. <br/>
Die Website caniuse https://caniuse.com/?search=woff2 zeigt, dass alle modernen Browser WOFF 2.0 unterstützen. <br/>

### Variable Fonts
Variable Schriftarten sind eine Weiterentwicklung der OpenType-Schriftspezifikation, die es ermöglicht, viele verschiedene Variationen einer Schriftart in eine einzige Datei zu integrieren, anstatt für jede Breite, jedes Gewicht oder jeden Stil eine eigene Schriftdatei zu haben. Bei statischen Fonts wird eine Schriftart als mehrere einzelne Schriftarten produziert, wobei jede Schriftart eine bestimmte Kombination aus Breite, Gewicht und Stil repräsentierte. So gibt es separate Dateien für "Roboto Regular", "Roboto Bold" und "Roboto Bold Italic" - was bedeutet, dass man am Ende 20 oder 30 verschiedene Schriftdateien haben kann, um eine komplette Schrift zu repräsentieren (bei einer großen Schrift, die auch verschiedene Breiten hat, kann es ein Vielfaches davon sein).<br/>
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Fonts/Variable_Fonts_Guide <br/>
Variable Fonts auf Google: https://fonts.google.com/?vfonly=true <br/>

Font Playground: https://play.typedetail.com/ <br/><br/>

Repetition auf Khan Academy:
https://de.khanacademy.org/computing/computer-programming/html-css/css-text-properties/pt/css-font-family-property



## Hands-On
Finde die Fonts (oder im Ausdruck möglichst ähnliche), die in deinem Ausgangsmedium verwendet wurden. Bette sie ein, entweder über Google Fonts, Systemschriften oder über ein Font File in deinem Repository. Wende sie in Grösse und Schriftschnitt an. Arbeite mit den unterschiedlichen Masseinheiten. <br/>
Schau dir auf W3C https://www.w3schools.com/css/default.asp auch die folgenden Text Attribute an: <br/> `letter-spacing`, `line-height`, `text-align` und baue eine Seite, auf der du eine typografisch möglichst genaue Übersetzung eines Auszugs erstellst. 

*** 




## Masseinheiten
CSS werte können verschiedene Einheiten annehmen. Einige Grössen-/Längeneinheiten können wie folgt kategorisiert werden:

* fixe Einheiten (immer gleich)
* flexible Einheiten (abhängig von Kontext)

Fixe Einheiten, sind fest, und eine Länge, die in einer dieser Einheiten ausgedrückt wird, erscheint in genau dieser Größe.
|Abkürzung|Grösse | 
--- | --- | 
cm|  | 
mm|  |  
in| inches (1in = 96px = 2.54cm)| 
px| pixels (1px = 1/96th of 1in) |  
pt| points (1pt = 1/72 of 1in) |  
pc| picas (1pc = 12 pt) |  
```css
h1 {
  font-size: 32px;
  line-height: 48px;
}
```


Absolute Längeneinheiten sind für die Verwendung am Bildschirm nicht zu empfehlen, da die Bildschirmgrößen so stark variieren. Sie können jedoch verwendet werden, wenn das Ausgabemedium bekannt ist, z. B. für das Drucklayout.<br/>

CSS Pixel (px) sind relativ zum Anzeigegerät. Bei Geräten mit niedriger Pixeldichte entspricht 1px einem Gerätepixel (Punkt) der Anzeige. Für Drucker und hochauflösende Bildschirme bedeutet 1px mehrere Gerätepixel. <br/><br/>

Flexible Einheiten, geben ein Mass relativ zu einer anderen Längeneigenschaft an. Flexible Einheiten skalieren besser zwischen verschiedenen Rendering-Medien.

Eine Auswahl:
|Abkürzung|Grösse | 
--- | --- | 
%| Relativ zum Parent-Element | 
em| 1em entspricht der aktuellen Schriftgrösse des jeweiligen Elements | 
rem| Entspricht der Schriftgrösse des Root-Elements (HTML) | 
vw| 1% der Fensterbreite (Viewport) | 
vh| 1% der Fensterhöhe (Viewport) | 

https://www.w3schools.com/cssref/css_units.php


