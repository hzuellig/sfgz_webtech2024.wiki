# Layout
## Elemente gruppieren – div und span Tag
```html
<div class="header">
    <h1>Type on Screen!</h1>
</div>

```
Der `div` Tag erlaubt uns, andere Tags zu gruppieren und die gesamte Gruppe im Layoutfluss zu positionieren, zu schieben, zu stylen. Der `div` selber hat keine inhaltliche Bedeutung, wie zum Beispiel der `h1`!
Nach einem `div` Tag gibt es im Layout einen Zeilenumbruch zum nächsten Element.



```html
<h3>Why I <span class="red">Love</span> Cats</h3>
```
Der `span` Tag erlaubt uns, Teile aus dem Text zu gruppieren und anders zu formatieren. Der Textfluss wird nicht verändert.

***
Repetition: https://de.khanacademy.org/computing/computer-programming/html-css/css-layout-properties/pt/css-grouping-elements

## Document Flow
Der Document Flow ist die Anordnung der Seitenelemente, wie sie durch die Positionierungsanweisungen und die Reihenfolge der HTML-Anweisungen definiert ist, d. h. wie die verschiedenen Elemente den Platz einnehmen und sich umeinander anordnen. Ohne CSS Anweisungen orientiert sich der Document Flow an der Textausrichtung (Westeuropäisch von links nach rechts und oben nach unten). 

Beispiel Document Flow und Textausrichtung
```css
body{
    /*writing-mode: vertical-lr; Testweise Kommentare entfernen*/
}
p{
    border:1px solid salmon;
}

```
```html
<p>
        Absatz 1
</p>
<p>
        Absatz 2
</p>
<p>
        Absatz 3
</p>

```
## Document Flow Westeuropäisch, `writing-mode: horizontal-tb;`
Ob die Elemente unter- oder nebeneinander stehen, hängt von zwei Aspekten ab.
* display Property
* verfügbarer Platz

Probier mal im Beispiel oben, die `width` von `p` auf 40% zu setzen. Theoretisch sollten zwei Elemente nebeneinander Platz haben, aber was beobachtest du? 
Dann ergänze mal das HTML mit `span` Tags, z.Bsp.: `<span>Ich bin hervorgehoben</span>`, gib den `span` Tags auch einen border per CSS, damit du sie siehst. Was beobachtest du nun?

## Unterschied Block Level Elemente und Inline Elemente
Standardmässig hat jedes HTML Element einen Default Wert für die `display` Property, `block` oder `inline`. <br/>
Das Element `p` ist ein Block-Level Element, d.h. sein default Wert ist `block`.<br/> Das Element `span` ist ein Inline-Level Element, d.h. sein default Wert ist `inline`.<br/>
Ein Block-Level-Element beginnt immer in einer neuen Zeile, und die Browser fügen vor und nach dem Element automatisch etwas Platz (einen Rand) hinzu.<br/>
Ein Block-Level-Element nimmt immer die gesamte verfügbare Breite ein (es erstreckt sich nach links und rechts so weit wie möglich).<br/><br/>

Ein Inline-Element beginnt nicht in einer neuen Zeile.
Ein Inline-Element nimmt nur so viel Breite wie nötig in Anspruch.<br/>

@Todo: Studiert <a href="https://www.w3schools.com/html/html_blocks.asp" target="_blank">diese Seite auf w3c</a> und verschafft euch einen Überblick über einige Block-Level und Inline-Level Elemente.


