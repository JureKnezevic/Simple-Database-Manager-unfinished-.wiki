Simple database manager app (nedovršeno)

***
Ukratko o aplikaciji:

- Poanta aplikacije je da pruža korisniku mogućnost da kroz grafičko sučelje jednostavno kreira bazu podataka i tablice 

_Bitna bilješka: aplikacija je nedovršena, i nekoliko funkcija fali. Poanta aplikacije mi je bila da se osobno upoznam sa JDBC i SceneBuilderom. Aplikacija je pravljena iz obrazovnih razloga_

***

Aplikacija se sastoji od nekoliko prozora od kojih svi imaju svoju funkciju, počevši od login prozora.
Korisnik unosi svoje SQL podatke i server adresu i ukoliko su podatci ispravni vidit će dostupne baze podataka.

![](https://i.imgur.com/S7rjsdp.png)

***

U prvom prozoru nakon prijave imamo izbor bazi podataka na koje korisnik može klinuti.
Također imamo opcije za brisanje (Delete mode tipka).
Korisnik također iz ovog prozora može i napraviti novu bazu pomoću prostora za unošenje teksta pri vrhu aplikacije.

Pri dnu prozora imamo opcije za promjenu layouta, tj broj prikazanih redova i stupaca.
I ispod toga na samom dnu prozora korisnik ima mogućnost ručno upisati SQL querry za obavljanje radnji.

![](https://i.imgur.com/BPgyQ4W.png)

Primjer delete funkcije, i promjene layouta (5 stupaca, 2 retka).
Ukoliko korisnik sada stisne na tipku otvoriti će se novi prozor u kojem mora potvrditi brisanje.

![](https://i.imgur.com/26Qho93.png)

***

Nakon što izaberemo bazu korisnik može odabrati tablicu koju želi otvoriti ili obrisati, osim toga korisnik ima opciju napraviti novu tablicu.

Pri dnu prozora imamo opcije za promjenu layouta, tj broj prikazanih redova i stupaca.
I ispod toga na samom dnu prozora korisnik ima mogućnost ručno upisati SQL querry za obavljanje radnji.

![](https://i.imgur.com/INbYDEl.png)

Prozor u kojem korisnik može kreirati novu tablicu na jednostavan način.

U primjeru smo nazvali tablicu "Test_tablica" i pritiskom na tipku "Add a column" 3 puta dobijemo 3 nova redka od kojih svaki predstavlja jedan stupac u tablici.

![](https://i.imgur.com/Fd1ecuf.png)

***

Kada otvorimo tablicu, možemo dodavati podatke na 2 načina:

1) Pritiskom na "Add a new row" gumb pojavi se novi redak i korisnik moze upisivati podatke za svaki redak
Aplikacija prepoznaje ako je stupac AUTO INCREMENT tako da korisnik ne mora upisivati vrijednost.
Aplikacija također prepoznaje ako je stupac NOT NULL i stupac je obojan crveno. Korisnik mora upisat vrijednost.

2) Pri dnu imamo SQL querry gdje možemo putem tekstualnog oblika ubacit vrijednosti.

![](https://i.imgur.com/3svdqvT.png)

Nakon što smo stisnuli "Insert" gumb, unešeni podatci se ubacuju u tablicu.

Drugi način za uređivanje podataka je putem tekstualnog prozora na donjem dijelu aplikacije.

![](https://i.imgur.com/sEc2Wuu.png)

***

[NEDOVRŠENO, ne radi kako spada]

Ukoliko korisnik klikne na gumb "Edit table" dok se nalazi u table view prozoru, korisnik može jednostavno mijenjati vrijednosti u bilo kojem stupcu ili retku, te spremiti tablicu

![](https://i.imgur.com/2WFIkN0.png)



