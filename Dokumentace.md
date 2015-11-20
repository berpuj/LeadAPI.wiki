##Registrace
K připojení k API potřebujete mít založený účet u společnosti Berpůjčku s.r.o. a vygenerovaný přístupový klíč. 
Pro tyto přístupové údaje nás kontaktujte na email: affiliate@berpujcku.cz

Pro implementační a testovací účely můžete využít testovacích přístupů:  
URL: http://backend.berpujcku.cz/affiliate  
API KEY: 

##Připojení k API a autorizace
Autorizace probíhá formou API klíče, který musí být odesílán v hlavičce každého požadavku pod názvem **X-User-Access-Token**. Po úspěšném připojení obdržíte prázdnou odpověď s kódem **200**, případně chybovou odpověď s popisem, viz. sekce ..