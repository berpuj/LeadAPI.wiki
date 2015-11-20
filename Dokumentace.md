##Registrace
K připojení k API potřebujete mít založený účet u společnosti Berpůjčku s.r.o. a vygenerovaný přístupový klíč. 
Pro tyto přístupové údaje nás kontaktujte na email: affiliate@berpujcku.cz

Pro implementační a testovací účely můžete využít testovacích přístupů:  
URL: http://backend.berpujcku.cz/affiliate  
API KEY: 

##Připojení k API a autorizace
Autorizace probíhá formou API klíče, který musí být odesílán v hlavičce každého požadavku pod názvem **X-User-Access-Token**. Po úspěšném připojení obdržíte prázdnou odpověď s kódem **200**, případně chybovou odpověď s popisem, viz. sekce ..

##Nákup
Sekce nákup slouží k nákupu "leadů" směrem od affiliate partnera ke společnosti Berpujčku s.r.o.

URL: **/application**  
HTTP metoda: **

#####POST data
* **amount** *(required, integer)* - Požadovaná částka žadatele. V rozsahu od 2 000 - 10 000,-Kč. Dochází k zaokrouhlování na nejbližší podobnou částku v případě, že konkrétní požadovaná není v nabídce. Bude-li překročena částka, bude automaticky nastavena částka 10 000,-Kč. Příklad: *Žadatel žádá o půjčku ve výši 3500,-Kč, ale tato částka není v nabídce společnosti, dojde k automatickému výběru částky 4 000,-Kč.*
