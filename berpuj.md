##Registrace
K připojení k API potřebujete mít založený účet u společnosti Berpůjčku s.r.o. a vygenerovaný přístupový klíč. 
Pro tyto přístupové údaje nás kontaktujte na email: affiliate@berpujcku.cz

Pro implementační a testovací účely můžete využít testovacích přístupů:  
URL: http://backend.berpujcku.cz/affiliate  
API KEY: 

##Připojení k API a autorizace
Autorizace probíhá formou API klíče, který musí být odesílán v hlavičce každého požadavku pod názvem **X-User-Access-Token**.  

**Odpověď**  

HTTP kód: **200**  
Tělo: *prázdné*  

HTTP kód: **401**  
Tělo: *json/application*
* **1001** - Přístupový klíč nebyl odeslán v hlavičce požadavku a nemohlo proběhnout ověření.  
* **1002** - Účet se zaslaným přístupovým klíčem nebyl nalezen.
* **1003** - Účet je zablokován. Pro více informací kontaktujte společnost Berpůjčku s.r.o.
* **1004** - Vaše IP adresa není v seznamu povolených, kontaktujte prosím společnost Berpůjčku s.r.o.

##Nákup
Sekce nákup slouží k nákupu "leadů" směrem od affiliate partnera ke společnosti Berpujčku s.r.o.

URL: **/application**  
HTTP metoda: **POST**

**POST data**  
* **amount** *(povinné, integer)* - Požadovaná částka žadatele. V rozsahu od 2 000 - 10 000,-Kč. Dochází k zaokrouhlování na nejbližší podobnou částku v případě, že konkrétní požadovaná není v nabídce. Bude-li překročena částka, bude automaticky nastavena částka 10 000,-Kč. Příklad: *Žadatel žádá o půjčku ve výši 3500,-Kč, ale tato částka není v nabídce společnosti, dojde k automatickému výběru částky 4 000,-Kč.*
* **period** *(povinné, integer)* - Doba výpůjčky. Může nabývat hodnot 20 a 30 dní. Nebude-li se shodovat doba požadované výpůjčky s nabídkou společnosti, dojde k automatickému výběru nejvyšší hodnoty, tzn. 30 dní.
* **first_name / fname** *(povinné, string)* - Křestní jméno žadatele
* **last_name / lname** *(povinné, string)* - Příjmení žadatele
* **birth_number** *(povinné, numericint)* - Validní rodné číslo žadatele. Rodné číslo kontrolujeme nejen z pohledu datového typu, ale také, zda splňuje veškeré pravidla pro rodné číslo, tzn. také dělitelnost aj. 
* **email** *(povinné, string|email)* - Validní emailová adresa uživatele.
* **monthly_income / income** *(povinné, integer)* - Měsíční finanční příjem žadatele.
* **income_type** *(povinné, string)* - Typ příjmu. Může nabývat jedné z hodnot: ***EMPLOYED, PART_TIME_EMPLOYMENT, SELF_EMPLOYED, PENSION, MATERNITY_LEAVE, BENEFITS, SAVINGS, STUDENT, UNEMPLOYED, OTHER***.
* **dependent_children / children** *(povinné, string)* - Počet vyživovacích povinností.
* **distraint** *(povinné, boolean, tinyint)* - Na žadatele je vystavena aktivní exekuce.
* **marital_status** *(povinné, string)* - Rodinný stav. Může nabývat jedné z hodnot: ***SINGLE, MARRIED, PARTNERSHIP, DIVORCED, WIDOWED, SEPARATED***.
* **home_status** *(povinné, string)* - Typ bydlení. Může nabývat jedné z hodnot: ***HOME_OWNER, TENANT, DORMITORY, HOSTEL, MINISTRY, EMPLOYEE_BENEFIT, CO_OWNED***.
* **identity_card_number** *(povinné, numericint)* - Číslo občanského průkazu.
* **city** *(povinné, string)* - Název města trvalého bydliště žadatele.
* **zip** *(povinné, numericint)* - PSČ trvalého bydliště žadatele.
* **street** *(povinné, string)* - Název ulice trvalého bydliště žadatele.
* **house_number** *(povinné, string)* - Číslo popisné trvalého bydliště žadatele.
* **cell_phone** *(povinné, string)* - Telefonní číslo mobilu žadatele. Akceptuje formáty s mezinárodní předvolbou +/00 i bez.
* **bank_account_number** *(povinné, numericint)* - Číslo bankovního účtu žadatele.
* **bank_code** *(povinné, numericint)* - Kód banky bankovního účtu žadatele.
* **employer_name** *(povinné|nepovinné, string)* - Název zaměstnavatele. Povinné pro hodnoty ***income_type*** = ***employed*** | ***part_time_employment***.
* **employer_address** (povinné|nepovinné, string)* - Adresa zaměstnavatele. Povinné pro hodnoty ***income_type*** = ***employed*** | ***part_time_employment***.
* **employer_phone** *(povinné|nepovinné, string)* - Telefon do zaměstnání. Povinné pro hodnoty ***income_type*** = ***employed*** | ***part_time_employment***. 

**Odpověď**  

HTTP kód: **200**  
Tělo: **application/json**
* **id** - ID leadu
* **state** - Aktuální stav, může nabývat jedné z hodnot: **PENDING**, **APPROVED**, **DENIED**, **ACTIVATED**.