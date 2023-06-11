## 2.1. Specifikacija korisničkih zahtjeva
### 2.1.1. Svrha (namjena) dokumenta (Tomislav Smetiško)
Ovaj dokument je namijenjen naručitelju aplikacije i svim članovima projektnog tima. Tehnička dokumentacija, korisnicima aplikacije, ali i njezinim kreatorima daje uvid u razvojnu okolinu te detaljnu specifikaciju dizajna proizvoda. Također daje uvid u funkcionalne i nefunkcionalne zahtjeve aplikacije kako bi kasnije bio koristan sustavnim analitičarima, programerima i ostalim stručnim radnicima na ovom projektu.

### 2.1.2. Opseg (Tomislav Smetiško)
Svrha ovog projekta i ove aplikacije je razviti novi sustav za sportske centre. Taj sustav bi služio za olakšano upravljanje sportskim centrom, odnosno olakšao bi i ubrzao najam terena, trenera, priključivanje sportskim aktivnostima te izradu vlastitih. Korisnicima bi omogućio provjeru dostupnosti tih trenera i terena te bi ih korisnici mogli ocijeniti, odnosno ostaviti neku povratnu informaciju koja bi centru poslužila za unaprjeđenje svojih usluga.

### 2.1.3. Definicije, akronimi, skraćenice (Tomislav Smetiško)
U dokumentaciji nismo koristili nikakve posebne pojmove, akronime ili skraćenice.

### 2.1.4. Reference (Tomislav Smetiško)

### 2.1.5. Struktura dokumenta (Tomislav Smetiško)
U dokumentu se nalazi detaljan opis proizvoda, tj. definira se njegova perspektiva. Dalje se definira ciljana grupa korisnika, navode se i opisuju glavne funkcionalnosti koje rješenje treba implementirati. Također se definiraju i ograničenja koja utječu na razvoj programskog rješenja te se navode funkcionalni i nefunkcionalni zahtjevi za programska rješenja koja programerima i dizajnerima moraju pružiti sve potrebne informacije kako bi izradili, odnosno implementirali rješenje.

### 2.1.6. Općeniti opis (Tomislav Smetiško)

### 2.1.6.1. Perspektiva proizvoda
Rent-A-Field zamišljen je kao potpuno samostalna i neovisna aplikacija. Aplikacija se izvodi na računalu moderatora i korisnika. Baza podataka bila bi centralizirana pošto se podaci moraju dijeliti među zaposlenicima i korisnicima. Rent-A-Field nije predviđen za interakciju s nekim drugim vanjskim sustavima te nema potrebu izravno koristiti komunikacijske tehnologije i hardver. 

### 2.1.6.2. Funkcije proizvoda
Glavne funkcije koje softversko rješenje Rent-A-Field sadržava:
•	Najam i rezervacija sportskih terena
•	Najam opreme
•	Najam privatnog trenera
•	Plaćanje
•	Evidencija sportskih terena
•	Izrada samostalne sportske aktivnosti
•	Priključivanje sportskim aktivnostima
•	Izvješće o korištenosti pojedinih trenera i terena

### 2.1.6.3. Karakteristike korisnika
Aplikaciju Rent-A-Field moći će koristiti zaposlenici sportskog centra te sve osobe koje se žele baviti sportom i biti fizički aktivni, a da su pritom stariji od 13 godina. Korisnike možemo podijeliti u dvije korisniče uloge po načinu korištenja aplikacije te različitim pravima koje imaju. Prva korisnička uloga je zaposlenik. Od njega se traži prijava u aplikaciju sa svojim posebnim podacima. Njegova uloga u aplikaciji zahtjeva evidenciju sportskih terena i korisnika te mora imati mogućnost i on sam napraviti rezervaciju za korisnika. Druga korisnička uloga je običan korisnik. Od njih će se također tražiti prijava i registracija u aplikaciju sa svojim korisničkim podacima. Oni će imati mogućnost rezervacije i najma terena, trenera, opreme i slično te će imati i mogućnost plaćana karticom preko same aplikacije. Ni za zaposlenike ni za korisnike nije potrebna prevelika razina računalne i tehničke pismenosti no poželjno je da ona bude što veća.

### 2.1.6.4. Ograničenja
Kako bi uopće bilo moguće koristiti aplikaciju, korisnik mora izraditi korisnički račun sa osobnim podacima. Iz tog razloga potrebno je biti u skladu s Zakonom o zaštiti osobnih podataka. 
Aplikacija podržava kartično plaćanje te je iz tog razloga potrebno biti i u skladu s Zakonom o fiskalizaciji u prometu gotovinom.

### 2.1.6.5. Pretpostavke i ovisnosti
Što se tiče vremenskog razdoblja izrade softverskog rješenja, ne očekuju se posebne izmjene u odabranoj tehnologiji koje bi mogle izazvati promjene softverskih zahtjeva.

### 2.1.6.6. Ostalo
Nije potrebno definirati nikakve posebne aspekte problemske domene i budućeg softverskog rješenja.

## 2.1.7 Funkcionalni Zahtjevi (Leon Špiranec)
| zahtjev | obrazloženje | način prikaza | prioritet [1-5] | izvor |
|  :---:  |  :---:  | :---:  |  :---:  |  :---:  |
|FZ-1|Sustav će omogućiti registraciju svim korisnicima te prijavu samo registriranim korisnicima i zaposlenicima |Rent-A-Field mora dozvoliti registraciju za bilo kojeg novog korisnika kako bi mogao izraditi korisnički račun i koristiti aplikaciju te omogučiti prijavu na samo one korisnike koji su prvotno izradili korisnički račun, tj. registrirali se. Zaposlenici već unaprijed imaju zadane podatke za prijavu. Nakon uspješne prijave korisnik dobiva jedinstvenu člansku iskaznicu sa QR kodom preko kojeg će se ubuduće moći prijaviti, bez unosa podataka. | Upisom novih vlastitih podataka treba rezultirati izradom novog računa te omogučiti daljni rad u sustavu. Upis ispravnih korisničkih podataka rezultira uspješnom prijavom i omogućava korisniki daljnji rad u sustavu. Unosom neispravnih korisničkih podataka, nije moguća u prijava u sustav te daljnji rad.|1|Naziv dokumenta kojim je zahtjev propisan ili dionika koji je podnio zahtjev. Nakon uspješne registracije, generira se jedinstveni QR kod za svakog registriranog korisnika i zaposlenika.|
|FZ-2|Sustav će nam omogućiti izradu vlastitih trening programa|Ukoliko korisnik ima želje i ambicije za dijeljenjem i pokazivanjem svog znanja na ostale, moguće je izraditi vlastiti program u koji će se moći priključivati ostali korisnici|Na popisu željeni sportski prostor mora biti u određeno vrijeme dostupan kako bi se rezervirao i izradio vlastiti trening program. Ukoliko je željeni prostor već rezerviran, nije moguće izraditi vlastiti trening program.|5|
|FZ-3|Sustav će nam omogućiti uvid u raspoloživost i popis svih terena|Kako bi korisnici imali uvid u raspoloživost te popis svih prostora, bitno je pravovremeno voditi evidenciju svih dostupnih prostora.|U sustavu je moguće vidjeti dostupnost nekog prostora te shodno tome, korisnik može odabrati neki teren|3|
|FZ-4|Korisnik ima mogućnost odabrati slobodan teren te mu prirodati novonastali događaj |Korisnik bira između slobodnih terena te je u mogućnosti kreirati vlastiti događaj te postaje dostupan za pregled svima i time se ostali korisnici mogu priključiti zadanom događaju|Korisniku je prikazan popis terena na kojima je moguće kreirati vlastiti događaj|-|
|FZ-5|Sustav će zaposlenicima omogućiti evidenciju prostora|Zaposlenici svaki dan moraju voditi plan o terminima sportskih terena, odnosno zaposlenik mora bit u mogućnosti promijeniti dostupnost nekog sportskog terena.|U sustavu je moguće vidjeti popis svih dostupnih sportskih terena, i taj popis mora biti dnevno ažuriran i vidljiv|-|
|FZ-6|Sustav omogućuje zaposlenicima stvaranje novih i brisanje postojećih terena|Ukoliko je aplikacija proširena novim terenima ili dodan je krivi teren, zaposlenik je u mogućnosti kreirati novi ili izbrisati postojeći teren|Zaposlenik ima uvid u popis svih terena te je u mogućnosti ih brisati ili kreirati nove terene |-|
|FZ-7|Sustav će korisnicima omogućiti najam dodatne sportske opreme|Po odabiru određenog sportskog terena, korisniku se mora dati na mogućnost dodatna oprema koja je dopuštena za korištenje u prethodno odabranom sportskom prostoru|Odabirom ili rezervacijom pojedinog sportskog prostora, sustav nam prikazuje dodatnu sportsku opremu koja je dostupna za određeni prostor|-|
|FZ-8|Sustav će nam omogučiti najam privatnog trenera|Ukoliko neki korisnik ima želju priključiti se određenim aktivnostima, no nije upoznat ili spreman sa aktivnostima, sustav nam daje mogućnost uzimanja privatnog trenera koji će korisnika upoznati sa načinom rada i upoznati sa svim aktivnostima|U sustavu na popisu moraju biti prikazani svi dostupni treneri koji se mogu angažirati.|-|
|FZ-9|Sustav će omogućiti online plaćanje rezervacije prostora|Korisnik može platiti rezervaciju prostora online putem kreditne kartice koji omogućava provedbu pojedine transakcije.|Nakon plaćanja odabrane rezervacije, sustav ažurira status plaćene rezervacije u „Plaćena“|-|
|FZ-10|Sustav nam omogućuje kreiranje i ažuriranje cjenika usluga|Zaposlenik ima mogućnost dodavanja novih stavki u cjenik te ažuriranje postojećih, dok korisnik ima opciju samo pregledati cjenik.|Nakon ažuriranja cjenika, prikazuje se poruka o uspješno podacima te novi cjenik ili prikazuje se novo generirani cjenik|-|
|FZ-11|Sustav nam omogućuje stvaranje obrazca za prigovore/poboljšanja|Korisnik ima mogućnost kreiranja obrazca za prigovore/poboljšanja. Zaposlenik prigovor/poboljšanje može prihvatiti ili odbiti uz obrazloženje u komentaru.|Nakon kreiranja sustav pohranjuje podatke te korisnik čeka odgovor administratora|-|
|FZ-12|Sustav nam omogućuje evidenciju termina korisnika|Aplikacija ima mogućnost evidentiranja termina gdje korisnik može evidentirati rezultate odigranih susreta. Također aplikacija nudi mogućnost generiranja osoba u timove za sljedeći termin odigravanja susreta.|Ukoliko je korisnik prisustvovao određenom terminu, ima mogućnost evidentirati rezultat ili dodati određene bilješke za navedeni termin|-|

## 2.1.8 Nefunkcionalni zahtjevi (Leon Špiranec)
#### 2.1.8.1 Izgled sofwera 
Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja.
	Svi elementi u sustavu moraju biti jasno vidljivi te jasno prikazivati svoje funkcionalnosti.
	Sustav će pratiti pratiti formalan/korporativni stil grafičkog sučelja.
	Aplikacija podržava pomoć korisnicima u bilo kojem trenutku.
#### 2.1.8.2 Upotrebljivost softwera
Aplikacija treba znati raditi s pogreškama koje se eventualno mogu dogoditi u svakodnevnom korištenju aplikacije. 
	Sustav bi trebao biti u mogućnosti moći nadograditi eventualnim dodatnim funkcionalostima, te bi također trebao imati mehanizam za održavanje i nadogradnju.
#### 2.1.8.3 Perfomanse softwera
Svaka funkcionalnost aplikacije treba biti dostupna u bilo kojem trenutku
	Sustav će biti dostupan 24 sata na dan 365 dana u godini
Podaci se moraju procesuirati, pohranjivati i izmjenjivati dovoljno velikom brzinom za nesmetan rad.
Aplikacija je nužna obraditi određene podatke u što kraćem vremenskom intervalu.
#### 2.1.8.4 Izvođenje softwera i okruženje
Sustav treba raditi na računalima sa Windows 11 operacijskim sustavom ili niže.
#### 2.1.8.5 Sigurnost i privatnost 
Potrebno je dobro osigurati i zaštititi osjetljive podatke od trećih, zlonamjernih strana. U aplikaciji stoga postoji prijava u sustav za koju je potrebno unijeti ispravnu kombinaciju korisničkog imena i lozinke.

## 2.2 Specifikacija dizajna proizvoda (Petar Šemiga)
### 2.2.1 Namjena aplikacije
Aplikacija Rent-A-Field namijenjena je za pojedince koji treniraju u sportskim centrima te žele mogućnosti rezervacije i najma prostora imati olakšane i čim brže izvedive. Cilj aplikacije je korisnicima omogućiti pronalazak slobodnih prostora i slobodnih termina u trenutku kad im je potrebno te tako smanjiti gubljenje vremena na pozive i e-mailove.

### 2.2.2 Namjena dokumenta 
Namjena dokumenta je detaljnija razrada ranije navedenih funkcionalnosti koje moraju zadovoljavati opis svojim radom. Taj isti dokument će obuhvaćati sve bitne aspekte koje se odnose na funkcionalnosti same aplikacije kako bi u budućnosti taj dokument bio razumljiv te bi ga drugi programeri mogli koristiti na daljnjem razvoju aplikacije.

### 2.2.3 Opseg projekta
Opseg ovog projekta opisuje rezervaciju i najam sportskih terena te priključivanje nekom od već rezerviranih prostora. Cilj projekta je izrada aplikacija koja će svojom jednostavnošću i dizajnom očarati korisnike i probiti se na tržištu. Baza podataka koja će biti korištena se nalazi na udaljenom serveru.
### 2.2.4 Pohrana podataka
Ovdje će biti navedene tablice podataka u koje će se spremati različiti podaci:

•Korisnici – svaki korisnik koji će se koristiti aplikacijom će biti registriran i pohranjen u bazu podataka. Korisnik će biti identificiran imenom, prezimenom, email adresom i brojem mobitela

•Zaposlenici – kao i korisnik, zaposlenik će biti registriran u aplikaciji i uz sve atribute koje sadržava korisnik dodatno će imati mjesto gdje je zaposlen, radno vrijeme i ulogu.

•Sportski prostor – Svaki od sportskih prostora sadržava ime, adresu, sliku, datum i vrijeme u kojima je moguć najam i rezervacija prostora.

•Rezervacija – Svaka rezervacija napravljena kroz aplikaciju bit će spremljena u bazu podataka, a sastojat će se identifikacijskog broja, datuma i duljine (u satima) rezervacije i korisnika koji je rezervirao.

## 2.3 Dizajn softverskog sustava (Tomislav Smetiško)
![era drawio](https://github.com/foivz/pi23-psemiga-lspiranec-tsmetisko/assets/92980414/6368c586-4b0e-4977-9132-86ec095d9263)

•Slučaj korištenja „Registracija i prijava“ (Leon Špiranec)

•Slučaj korištenja „Prijava za izradu vlastitih trening programa“ (Leon Špiranec)

•Slučaj korištenja „Izbor i pregled terena“ (Leon Špiranec)

•Slučaj korištenja „Kreiranje događaja“ (Petar Šemiga)

•Slučaj korištenja „Evidencija termina“ (Petar Šemiga)

•Slučaj korištenja „Stvaranje i brisanje terena“ (Petar Šemiga)

•Slučaj korištenja „Najam sportske opreme“ (Tomislav Smetiško)

•Slučaj korištenja „Najam privatnog trenera“ (Tomislav Smetiško)

•Slučaj korištenja „Plaćanje“ (Tomislav Smetiško)

•Slučaj korištenja „Kreiranje i ažuriranje cjenika“ (David Milanović)

•Slučaj korištenja „Stvaranje obrazca za prigovore/poboljšanja“ (David Milanović)

•Slučaj korištenja „Evidencija termina korisnika“ (David Milanović)

## 2.4 Arhitektura sustava (Petar Šemiga)
Softversko rješenje koje nudi Rent-A-Field biti će prikazano od visoke prema nižoj razini apstrakcije, a sama aplikacija konstantno komunicira s bazom podataka te pruža vanjski API putem kojeg se može plaćati karticom.

## 2.5 Detaljna specifikacija funkcionalnosti registracije i prijave, prijave za izradu vlastitih trening programa te izbora i pregleda terena (Leon Špiranec)

### 2.5.1 Slučaj korištenja registracije zaposlenika i članova
#### 2.5.1.1 Opis
Slučaj korištenja Registracija mogu aktivirati samo neregistrirani korisnici. Popunjavanjem ove forme neregistrirani korisnici registriraju se u sustav te dobivaju sve mogućnosti registriranog korisnika koje su opisane u dijagramima slučajeva korištenja. Nakon uspješne registracije, korisnik dobiva člansku iskaznicu sa jedinstvenim QR kodom kojim će se ubuduće moći prijaviti u sustav bez potrebnog unosa podataka.

#### 2.5.1.2 Scenarij korištenja
1. Korisnik ulazi u formu registracija
2. Korisnik popunjava formu za unos podataka
3. Sustav provjerava ispravnost unesenih podataka te dodaje korisnika u listu registriranih korisnika
4. Sustav generira personaliziran QR kod.
![Use Case Diagramregggg](https://user-images.githubusercontent.com/100964230/235373267-1c741f2e-7630-4b3a-809a-6e16e4651854.jpg)
#### 2.5.1.3 Logika scenarija
Unutarnja logika slučajeva korištenja biti će opisana dijagramom slijeda i dijagramom aktivnosti.
**dijagram aktivnosti**
![dijagram_aktivnosti_registracija vpd](https://user-images.githubusercontent.com/92997803/167312491-be8fc0f6-da21-480f-95b9-59391fdc2bc1.jpg)
**dijagram klasa**
![noviklasa](https://user-images.githubusercontent.com/100964230/235373184-903312b1-2c30-41d7-92a2-0f078a6e236e.jpg)

## 2.5.2 Slučaj korištenja prijave zaposlenika i članova
#### 2.5.2.1 Opis
Slučaj korištenja Prijava mogu aktivirati samo registrirani korisnici. Popunjavanjem ove forme registrirani korisnici prijavljuju se u sustav te dobivaju sve mogućnosti koje pripadaju njegovoj ulozi te su opisane u dijagramima slučajeva korištenja.

#### 2.5.2.2 Scenarij korištenja
1. Korisnik ulazi u formu prijava
2. Korisnik popunjava formu za unos podataka
3. Sustav pokreće početnu formu i daje korisniku ovlasti ovisno o njegovoj ulozi
Preko dijagrama slučaja korištenja prikazat ćemo kako registrirani korisnik dolazi u interakciju sa sustavom za prijavu. Na slici ispod prikazan je dijagram slučajeva korištenja Prijava.
![Use Case Diagram rega](https://user-images.githubusercontent.com/100964230/235372971-95cc61e9-c2d5-47a3-8b43-2eeff8579613.jpg)
#### 2.5.2.3 Logika scenarija
Unutarnja logika slučajeva korištenja biti će opisana dijagramom slijeda i dijagramom aktivnosti.
**dijagram aktivnosti**
![dijagram_aktivnosti_prijava](https://user-images.githubusercontent.com/92997803/167312695-db8727a4-a8cf-4c3c-a0aa-dfd8b4e63913.jpg)
**dijagram slijeda**
![dijagram_slijeda_prijava](https://user-images.githubusercontent.com/92997803/167312703-7193c5ae-e791-46a9-b49b-6a294df9ea69.jpg)

## 2.5.3 Slučaj korištenja prijave za izradu vlastitih trening programa
#### 2.5.3.1 Opis
Korisnik kroz aplikaciju može izraditi i svoje vlastite trening programe u koje se kasnije mogu priključivati i ostali korisnici aplikacije.
#### 2.5.3.2 Scenarij korištenja
1. Korisnik pristupa formi za prijavu za izradu vlastitih trening programa
2. Otvara se forma sa obrascem za izradu programa
3. Korisnik ispunjava obrazac
4. Sustav dodaje program na popis vlastitih trening programa
#### 2.5.3.3 Logika scenarija
Dijagram aktivnosti - Prijava za izradu vlastitih trening programa![2533prva](https://user-images.githubusercontent.com/100964230/235368796-4b8f3011-46fb-47d2-aaed-e649bb181800.jpg)

Dijagram slijeda - Prijava za izradu vlastitih trening programa![2533druga](https://user-images.githubusercontent.com/100964230/235368811-3551c094-bc5c-4064-9f78-6a3f17d33957.jpg)

## 2.5.4 Slučaj korištenja izbora i pregleda terena
#### 2.5.4.1 Opis
Korisnik dobiva uvid u raspoloživost i popis svih terena
#### 2.5.4.2 Scenarij korištenja
1. Korisnik pristupa formi za popis terena 
2. Korisnik bira datum i vrijeme željenog termina
3. Aplikacija prikazuje raspoložive terene u odabrano vrijeme.
4. Korisnik odabire željeni teren
5. Aplikacija otvara novu formu odabranog terena
#### 2.5.4.3 Logika scenarija
![Dijagram aktivnosti - Izbor i pregled terena] 
![activity_diagram_fz3](https://user-images.githubusercontent.com/92997803/235346148-c2f6d396-5f55-4c5a-81ff-ec5835d01dad.jpg)
![Dijagram slijeda - Izbor i pregled terena] 
![sequence_diagram_fz3](https://user-images.githubusercontent.com/92997803/235346171-8ea92525-12b2-4029-978b-9d85bb495e91.jpg)

## 2.6 Detaljna specifikacija funkcionalnosti kreiranje i ažuriranje cjenika, stvaranje obrasca za prigovore/poboljšanja i evidencija termina korisnika (David Milanović)

### 2.6.1 Slučaj korištenja kreiranje i ažuriranje cjenika
#### 2.6.1.1 Opis
Zaposlenik ima mogućnost dodavanja novih stavki u cjenik te ažuriranje postojećih, dok korisnik ima opciju samo pregledati cjenik.
#### 2.6.1.2 Scenarij korištenja
1. Zaposlenik otvara formu s cjenikom
2. Odabire mogućnost dodavanja nove stavke u cjenik
3. Popunjava sva polja koja su obavezna
4. Nakon popunjavanja, sustav pohranjuje promjene
5. Korisnik ima mogućnost pregleda cjenika
![Use Case Diagram1](![Use Case Diagram novi cjenik1](https://github.com/foivz/pi23-psemiga-lspiranec-tsmetisko/assets/100964230/ea2818e4-42d4-4e5f-805a-f7bb530e2d5a))
#### 2.6.1.3 Logika scenarija
Dijagram slijeda
![Sequence Diagram1](https://user-images.githubusercontent.com/100964230/235296647-4409929e-9e06-43fe-94b3-08151c7b38f8.jpg)
Dijagram klasa
![Class Diagram1](https://user-images.githubusercontent.com/100964230/235297463-698a6eab-ee6b-4c97-ab14-2f79fd255401.jpg)


### 2.6.2 Slučaj korištenja stvaranje obrasca za prigovore/poboljšanja

#### 2.6.2.1 Opis 
Korisnik ima mogućnost kreiranja obrasca za prigovore/poboljšanja. Zaposlenik prigovor/poboljšanje može prihvatiti ili odbiti uz obrazloženje u komentaru.
#### 2.6.2.2 Scenarij korištenja
1. Korisnik otvara formu za kreiranje obrasca za prigovore/poboljšanja
2. Kreira novi obrazac 
3. Označava na koji dio se odnosi prigovor/poboljšanje (Usluga, Oprema, Prostor...)
4. Dodavanje komentara
5. Nakon kreiranja, sustav pohranjuje podatke te korisnik čeka odgovor administratora.
![Use Case Diagram2](https://user-images.githubusercontent.com/100964230/235294719-b8c7e2b6-cea1-4b37-a6c0-73c9b1a12d7b.jpg)
#### 2.6.2.3 Logika scenarija
Dijagram aktivnosti
![Activity Diagram2](https://user-images.githubusercontent.com/100964230/235295594-421c942f-b3db-41bf-b4f6-031b6cf8b1bd.jpg)

### 2.6.3 Slučaj korištenja evidencija termina korisnika

#### 2.6.3.1 Opis 
Aplikacija ima mogućnost evidentiranja termina gdje korisnik može evidentirati rezultate odigranih susreta. Također aplikacija nudi mogućnost generiranja osoba u timove za sljedeći termin odigravanja susreta.
#### 2.6.3.2 Scenarij korištenja
1. Korisnik otvara formu za evidenciju termina
2. Korisnik odabire željeni odrađeni termin te unosi podatke o rezultatu
3. Sustav pohranjuje podatke.
4. Korisnik odabire željeni sport te unosi imena u polja predviđena za to (broj polja je u ovisnosti od odabranog sporta)
5. Sustav generira unesena imena u različite timove po principu randomizacije
![Use Case Diagram3](https://user-images.githubusercontent.com/100964230/235369357-3a13f796-476c-407a-992a-7c94056c2054.jpg)
#### 2.6.3.3 Logika scenarija
Dijagram aktivnosti
![Activity Diagram3](https://user-images.githubusercontent.com/100964230/235295643-2a026994-7bf9-4277-81aa-fa71f6f86367.jpg)
Dijagram slijeda
![Sequence Diagram3](https://user-images.githubusercontent.com/100964230/235296258-bc00793b-26dc-4260-a07b-8156c00ffeae.jpg)

## 2.7 Detaljna specifikacija funkcionalnosti najma sportske opreme, najma privatnog trenera i plaćanja usluga (Tomislav Smetiško)
### 2.7.1 Slučaj korištenja najma sportske opreme
#### 2.7.1.1 Opis
Ova funkcionalnost dostupna je svim prijavljenim korisnicima. Korisnik, ukoliko to želi ili mu je potrebno za trening, može iznajmiti dodatnu sportsku opremu.
#### 2.7.1.2 Scenarij korištenja
1. Korisnik pristupa formi za najam sportske opreme
2. Otvara se forma gdje postoji prikaz dostupne sportske opreme
3. Korisnik odabire željenu opremu
4. Odabir se pohranjuje u bazu podataka
#### 2.7.1.3 Logika scenarija
Najam sportske opreme – dijagram aktivnosti
![najam opreme](https://user-images.githubusercontent.com/92980414/235068753-cf18eb7c-e665-44ec-bdae-eea49f473ba8.png)

Najam sportske opreme – dijagram slijeda
![najam opreme2](https://user-images.githubusercontent.com/92980414/235068887-74ac8a36-c55e-4596-9de7-d0152f0fc4f2.png)


### 2.7.2 Najam privatnog trenera
#### 2.7.2.1 Opis
Ova funkcionalnost dostupna je svim korisnicima prijavljenim u sustav. Svaki korisnik, ukoliko to želi, može unajmiti privatnog trenera koji će mu pomoći u treningu.
#### 2.7.2.2 Scenarij korištenja
1. Korisnik pristupa formi za odabir privatnog trenera
2. Otvara se forma gdje je moguće vidjeti te odabrati privatnog trenera
3. Korisnik odabire trenera
4. Odabir se sprema u bazu podataka
#### 2.7.2.3 Logika scenarija
Najam privatnog trenera – dijagram aktivnosti
![najam trenera](https://user-images.githubusercontent.com/92980414/235068969-d2199335-5a3a-4a2a-aebe-1f83c32c693b.png)

Najam privatnog trenera – dijagram slijeda
![najam trenera2](https://user-images.githubusercontent.com/92980414/235069049-52ea7d9a-42ce-48f0-b94a-5295a0bba614.png)



### 2.7.3. Slučaj korištenja plaćanja rezervacija
#### 2.7.3.1 Opis
Iznajmljeni prostor, opremu ili trenera korisnik može platiti karticom putem aplikacije.
#### 2.7.3.2 Scenarij korištenja
1. Korisnik pristupa formi za plaćanje
2. Otvara se forma s prikazom rezervacije
3. Korisnik odabire rezervaciju koju želi platiti
4. Otvara se forma za plaćanje
5. Korisnik plaća rezervaciju

#### 2.7.3.3 Logika scenarija
Plaćanje – dijagram aktivnosti
![placanje](https://user-images.githubusercontent.com/92980414/235069091-b74abc76-82b2-4aed-999e-a5b459bae614.png)

Plaćanje – dijagram slijeda
![placanje2](https://user-images.githubusercontent.com/92980414/235069118-040f1c76-d11c-4536-b853-cc61326f60f5.png)

## 2.8 Detaljna specifikacija funkcionalnosti kreiranja događaja, evidencije termina i stvaranje i brisanje terena(Petar Šemiga)
### 2.8.1 Slučaj korištenja kreiranje događaja
#### 2.8.1.1 Opis
Ova funkcionalnost omogućava kreiranje događaja kojem se pridodaje slobodan teren te taj događaj postaje dostupan za pregled svima i time se ostali korisnici mogu priključiti zadanom događaju.
#### 2.8.1.2 Scenarij korištenja
1. Korisnik pristupa formi prikaza slobodnih terena
2. Korisnik odabire jedan od slobodnih terena
3. Otvara se forma za kreiranje događaja
4. Događaj se sprema u bazu podataka

#### 2.8.1.3 Logika scenarija
Unutarnja logika slučajeva korištenja biti će opisana dijagramom aktivnosti i dijagramom slijeda.

**dijagram aktivnosti**
![dijagramaktivnosti1](https://user-images.githubusercontent.com/92997956/235319659-74f31e72-afbe-42c2-a406-61029b8ff5c9.JPG)

**dijagram slijeda**
![dijagramslijeda1](https://user-images.githubusercontent.com/92997956/235321827-0e1f787c-25b6-48f7-a7e0-649ff0fd2494.JPG)


### 2.8.2 Slučaj korištenja evidencija termina
#### 2.8.2.1 Opis
Ova funkcionalnost dostupna je svim zaposlenicima i oni su u mogućnosti ažurirati dostupnost svakog, dodavati nove i brisati stare termine.
#### 2.8.2.2 Scenarij korištenja
1. Zaposlenik pristupa formi evidencije termina
2. Zaposlenik odabire dodavanje, brisanje ili ažuriranje termina
3. Zaposlenik izvršava jednu od mogućnosti
4. Aplikacija pohranjuje ažurirane podatke u bazu podataka

#### 2.8.2.3 Logika scenarija
Unutarnja logika slučajeva korištenja biti će opisana dijagramom aktivnosti i dijagramom slijeda.

**dijagram aktivnosti dodavanja termina**
![dijagramaktivnosti2 1](https://user-images.githubusercontent.com/92997956/235319674-20d13e9e-14e1-4eb5-b78f-8dc3675f0969.JPG)

**dijagram slijeda dodavanja termina**
![dijagramslijeda2 1](https://user-images.githubusercontent.com/92997956/235321837-13d582b6-26a7-4e06-abf5-5f3cc9f49c1a.JPG)

**dijagram aktivnosti ažuriranja termina**
![dijagramaktivnosti2 2](https://user-images.githubusercontent.com/92997956/235319699-8ed98282-dd01-402a-ac0c-70185d67e880.jpg)

**dijagram slijeda ažuriranja termina**
![dijagramslijeda2 2](https://user-images.githubusercontent.com/92997956/235322388-96ddaeb1-4ce4-408f-8c45-2c7ef7604c98.JPG)

**dijagram aktivnosti brisanja termina**
![dijagramaktivnosti2 3](https://user-images.githubusercontent.com/92997956/235319736-a4fde6f8-2153-41ed-ae9f-9aee112c7fa7.JPG)

**dijagram slijeda brisanja termina**
![dijagramslijeda2 3](https://user-images.githubusercontent.com/92997956/235322391-b6ba6e8f-a349-41dc-b533-dd4769edfff4.JPG)

### 2.8.3 Slučaj korištenja stvaranje i brisanje terena
#### 2.8.3.1 Opis
Ova funkcionalnost dostupna je svim zaposlenicima i oni su u mogućnosti kreirati novi teren ili izbrisati postojeći u slučaju nekorištenja ili nekih drugih komplikacija.
#### 2.8.3.2 Scenarij korištenja
1. Zaposlenik pristupa formi prikaza svih terena
2. Zaposlenik dodaje novi ili odabire postojeći teren
3. Ovisno o odabiru može ispuniti podatke o novom ili izbrisati postojeći teren
4. Aplikacija pohranjuje ažurirane podatke u bazu podataka

#### 2.8.3.3 Logika scenarija
Unutarnja logika slučajeva korištenja biti će opisana dijagramom aktivnosti i dijagramom slijeda.

**dijagram aktivnosti dodavanja terena**
![dijagramaktivnosti3 1](https://user-images.githubusercontent.com/92997956/235319763-d19371cd-e12b-4525-a3af-3d5fb1e1ddbf.jpg)

**dijagram slijeda dodavanja terena**
![dijagramslijeda3 1](https://user-images.githubusercontent.com/92997956/235321884-fbca7d73-f400-4a28-b294-81c6cec3d74f.JPG)

**dijagram aktivnosti brisanja terena**
![dijagramaktivnosti3 2](https://user-images.githubusercontent.com/92997956/235319784-e2ad8663-376c-4d71-8d46-69b700f3c149.JPG)

**dijagram slijeda brisanja terena**
![dijagramslijeda3 3](https://user-images.githubusercontent.com/92997956/235321892-835891b3-c799-4034-9cf0-a133aa67706f.JPG)

