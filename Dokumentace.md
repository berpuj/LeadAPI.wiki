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

##Nový lead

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
* **education** ***(nepovinné, string)*** - Dosažené vzdělání žadatele. Může nabývat jedné z hodnot: ***PRIMARY***, ***SECONDARY_PROFESSIONAL***, ***SECONDARY_HIGH_SCHOOL***, ***UNIVERSITY_BACHELOR***, ***UNIVERSITY_MASTER***, ***UNIVERSITY_PHD***, ***OTHER***.
* **gender** ***(nepovinné, string)*** - Pohlaví žadatele. Může nabývat jedné z hodnot: ***MAN***, ***FEMALE***.
* **address_time** ***(nepovinné, integer)*** - Doba pobytu na aktuální adrese.
* **district** ***(nepovinné, string)*** - Název městské části trvalého bydliště žadatele.
* **phone** ***(nepovinné, string)*** - Druhé telefonní číslo žadatele. Akceptuje formáty s mezinárodní předvolbou +/00 i bez.
* **contact_city** ***(nepovinné, string)*** - Název města kontaktní adresy žadatele.
* **contact_district** ***(nepovinné, string)*** - Název městské části kontaktní adresy žadatele.
* **contact_zip** ***(nepovinné, numericint)*** - PSČ kontaktní adresy žadatele.
* **contact_street** ***(nepovinné, string)*** - Název ulice kontaktní adresy žadatele.
* **contact_house_number** ***(nepovinné, string)*** - Číslo popisné ulice kontaktní adresy žadatele.
* **bank_account_prefix** ***(nepovinné, numericint)*** - Předčíslí bankovního účtu žadatele.
* **job** ***(nepovinné, string)*** - Pracovní pozice žadatele nebo obor podnikání.
* **return_url** ***(nepovinné, url)*** - URL, která bude zavolána po schválení/zamítnutí půjčky a je tedy alternativou k metodě pro manuální ověření stavu.
* **affil_data** ***(nepovinné, string)*** - Pole pro vaše data. Pokud se v dokumentaci nenachází pole, které vyžadujete při zpětném odkupu leadu, toto je prostor určený právě těmto datům. Doporučením je posílat jako application/json řetězec, při dodržení bude následně při odkupu leadu tento řetězec v odpovědi serveru přeložen do podoby "klíč -> hodnota", nebude-li kolidovat klíč s některým klíčem, který se nachází v dokumentaci.

**Odpověď**  

HTTP kód: **200**  
Tělo: **application/json**
* **id** - ID leadu
* **state** - Aktuální stav, může nabývat jedné z hodnot: **PENDING**, **APPROVED**, **DENIED**, **ACTIVATED**.