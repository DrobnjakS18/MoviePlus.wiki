Domen sajta


Projekat “Movie Plus” predstavlja online sajt za rezervisanje karata u bioskopu. Korisnici mogu da rezervisu ili odjave karte I da vide sve te podatke u okviru svog profila. Admin preko admin panela ima punu kontrolu nad userima, filmovima, rezervacijama i logovima svih korisnika. Za autorizacuje sam koristio JWT token koji se generise prilikom logovanje korisnika. Autorizacija izvrsavanje odredjenih komandi je regulisana preko Use Case.



Funkcionalnosti sajta

* •	Registrovanje korisnika
* •	Logovanje korisnika
* •	Filtriranje filmova po datumu, vremenu i broju prikaza po stranici
* •	Pretraga filmova
* •	Paginacija 
* •	Brisanje korisnika
* •	Brisanje, dodavanje I izmena filmova
* •	Brisanje, dodavanje I izmena rezervacija ( in progress )
* •	Filtriranje logova po nazivu korisnika, use case I datumu od do
* •	Slanje emaila
* •	Swagger


Dizajn baze podataka sajta

![](https://www.linkpicture.com/q/diagram.png)

Stranice:

Dashboard.html

polje Admin panel se pojavljuje samo kada je admin ulogovan
Programirano je tako da se za isto vreme I salu pusta samo jedan film, ne moze vise. Tako da ce maksimalan broj pretraga za selektovani datum I vreme biti 2 filma, po jedan za svaku salu( Auditorium 1 I Auditorium 2)

![](https://www.linkpicture.com/q/dash.png)


Profile.html

Prikaz podataka o trenutno ulogovanom korisniku kao I njegovih rezervisanih karata koje moze da odjavi 
![](https://www.linkpicture.com/q/profile.png)
