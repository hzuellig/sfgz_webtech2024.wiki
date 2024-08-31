
## Box Modell
Das Box-Modell beschreibt, wie sich ein Element in Bezug auf seine Nachbarelemente anordnet, wie der Abstand zustande kommt, ob ein Umbruch folgt, etc. 
Das Box Modell ist schichtenartig aufgebaut, von innen nach aussen: `width`, `border`, `padding`, `margin` 

```css 
div {
  background-color: lightgrey;
  width: 300px;
  border: 15px solid green;
  padding: 50px;
  margin: 20px;
}

```
* padding, border und margin werden zur Breite des Contents (width) hinzu addiert
* padding wird in der Farbe des Backgrounds angezeigt
* margin gibt Abstand zu anderen Elementen

https://www.w3schools.com/css/tryit.asp?filename=trycss_boxmodel <br/>
<img src="images/boxmodel.png" alt="Box Model">

@Todo: Versuche einmal, einem Inline-Level (`span`) Element eine `width`, `margin`, `padding` zu geben. Was beobachtest du?

*** 
