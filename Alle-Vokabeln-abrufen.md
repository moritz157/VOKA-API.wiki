#Abrufen aller Vokabeln
##Request
Nötig ist ein HTTP-POST Request auf `http://moritz157.bplaced.net/vok/secure/getVok.php` mit dem POST-Parameter "session-id", welcher die vorher erhaltene session-id enthält.

##Response
Als Antwort vom Server kommt eine JSON-Liste mit allen Vokabeln der Datenbank.

Dies könnte wir folgt aussehen:

`{"substantive":[{"inf_lat":"Imperator", "gen_lat":"Imperatoris", "genus":"m", "ger":"Feldherr", "tags":"Substantiv;Test-Vokabel;", "lektion":"2", "author":"admin"},{"inf_lat":"Servus", "gen_lat":"Servi", "genus":"m", "ger":"Sklave", "tags":"Substantiv;Menschen;", "lektion":"1", "author":"admin"}]}`

**Das oben stehende Beispiel enthält jedoch nur eine Liste mit den gespeicherten Substantiven.**