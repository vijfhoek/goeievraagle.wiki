Goeievraagle maakt, net als bijvoorbeeld de Google Images-resultatenpagina, gebruik van *chips* bovenaan de pagina met termen die in de titels, vragen en antwoorden van vragen voorkomen. Betekenisloze woorden worden uitgefilterd door middel van het *mutual information*-algoritme, wat door Elasticsearch standaard ondersteund wordt.

Zodra er op een chip geklikt wordt, zal de query uitgebreid worden met de term op de chip na de `+`-operator (dus bijvoorbeeld `oplader +telefoon`). Dit verbetert zowel de totale recall als de precisie van de topresultaten.

Ik heb voor chips gekozen in plaats van de voorgestelde word-cloud omdat de chips in een zoekmachine simpeler in gebruik zijn, en minder ruimte in beslag nemen - het is niet voor niets dat ~Goeievraagles grote concurrent~ 's werelds grootste zoekmachine Google hier ook gebruik van maakt.

## Voorbeeld
We zijn op zoek naar waarom de oplader van onze laptop het niet doet. We beginnen met het intypen van de query *"oplader"*. Dit resulteert in veel vragen over opladers van telefoons:

![Voor](https://raw.githubusercontent.com/SijmenSchoon/goeievraagle/master/report/chips_before.png)

Dit is niet wat we zoeken. Gelukkig is er een chip met de term *"laptop"*, die, als we er op klikken, voor de volgende resultaten zorgt:

![Na](https://raw.githubusercontent.com/SijmenSchoon/goeievraagle/master/report/chips_after.png)