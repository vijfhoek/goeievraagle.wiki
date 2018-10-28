Goeievraagle maakt, net als bijvoorbeeld de Google Images-resultatenpagina, gebruik van *chips* bovenaan de pagina met termen die in de titels, vragen en antwoorden van vragen voorkomen. Betekenisloze woorden worden uitgefilterd door middel van het *mutual information*-algoritme, wat door Elasticsearch standaard ondersteund wordt.

![Chips](https://raw.githubusercontent.com/SijmenSchoon/goeievraagle/master/report/chips.png)

Zodra er op een chip geklikt wordt, zal de query uitgebreid worden met de term op de chip na de `+`-operator (dus bijvoorbeeld `oplader +telefoon`). Dit verbetert zowel de totale recall als de precisie van de topresultaten.