Goeievraagle maakt gebruik van de [*Query String Query*-functionaliteit](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html) van Elasticsearch. Dit is een zeer krachtige manier van geavanceerd zoeken en ondersteunt features zoals [AND/OR/+/-](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#_boolean_operators), het [boosten](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#_boosting) van bepaalde termen, [reguliere expressies](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#_regular_expressions) voor de power-users en nog veel meer.

Ik hou het hier bij links naar de documentatie van Elasticsearch - zij kunnen het veel beter uitleggen dan ik. Alle syntaxissen die hier genoemd worden, kunnen ingevuld worden in de zoekbalk van Goeievraagle.

## Evaluatie
Het gebruikmaken van de query-string-query-functionaliteit is de snelste manier om geavanceerd zoeken te implementeren voor Elasticsearch.

Het zou eventueel nog mogelijk zijn om velden toe te voegen voor een paar belangrijke onderdelen van geavanceerd zoeken, maar ook Google heeft deze optie in een menuutje verstopt en promoot het gebruik van de keywords in de zoekbalk.