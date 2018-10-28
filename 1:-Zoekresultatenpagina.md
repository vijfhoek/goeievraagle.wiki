De zoekresultatenpagina geeft een overzicht van de zoekresultaat, gesorteerd op hun relevantie. Op deze pagina is bovenaan de zoekbalk te vinden, en daaronder een lijst van resultaten.

## Zoekresultaat
![Zoekresultaat](https://raw.githubusercontent.com/SijmenSchoon/goeievraagle/master/report/serp_result.png)

Elk resultaat heeft de titel van de vraag. Daaronder v.l.n.r. de link naar de vraag, de categorie en de relevantiescore. Tot slot, op de derde regel, staat de datum en tijd waarop de vraag gesteld is, en een korte beschrijving van de vraag (indien aanwezig).

## Paginering
Er worden telkens maximaal tien resultaten opgehaald. Om de volgende resultaten te bekijken wordt onderaan de pagina naar de volgende pagina gelinkt:

![Paginering](https://raw.githubusercontent.com/SijmenSchoon/goeievraagle/master/report/serp_pagination.png)

## Evaluatie
De zoekresultatenpagina ziet er goed uit naar mijn idee. Er zijn wel wat kleine verbeteringen mogelijk:

- Momenteel maak ik geen gebruik van de highlight-functionaliteit van Elasticsearch. Dit zou een betere beschrijving geven, aangezien Elasticsearch hier aangeeft waar de termen in de tekst voorkomen.

- Er is geen auto-complete van de zoekterm. Ik ben niets tegengekomen in Elasticsearch, maar het zal vast mogelijk zijn.

- Er is geen "Bedoelde je XYZ"-optie. Dit is mogelijk met Elasticsearch.