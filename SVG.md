Tijdens het college op maandag hebben wij wat geleerd over SVG. Hieronder heb ik code geschreven om te oefenen met SVG.
```
<svg viewbox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
      // Onderste laag. Gele cirkel
      <circle cx="50" cy="50" r="50" fill="yellow" />

      // witte cirkel en witte lijn aan de linker kant
      <line x1="15" y1="20" x2="40" y2="15" stroke="white" stroke-width="3" />
      <circle cx="30" cy="35" r="10" fill="white" />

      // witte cirkel en witte lijn aan de rechter kant
      <line x1="60" y1="15" x2="85" y2="20" stroke="white" stroke-width="3" />
      <circle cx="70" cy="35" r="10" fill="white" />

      // mondje onderaan met tekst  
      <line x1="35" y1="80" x2="75" y2="75" stroke="white" stroke-width="5" />
      <text x="10" y="95" font-size="8">Iets te simpele SVG-code</text>
</svg>
```
En hieronder is het resultaat van de SVG code te zien

![smiley drawed in svg](https://github.com/RoyCsuka/assets/blob/master/svg-simley.png)