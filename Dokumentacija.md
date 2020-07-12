## Domen sajta


Projekat “Movie Plus” predstavlja online sajt za rezervisanje karata u bioskopu. Korisnici mogu da rezervisu ili odjave karte I da vide sve te podatke u okviru svog profila. Admin preko admin panela ima punu kontrolu nad userima, filmovima, rezervacijama i logovima svih korisnika. Za autorizacuje sam koristio JWT token koji se generise prilikom logovanje korisnika. Autorizacija izvrsavanje odredjenih komandi je regulisana preko Use Case. Pored Web API napravljen je front end sajta sa samo par tabelama kao sto su Movie, ScreeningTime, Users, Logs (screenshot stranica je prikazan u nastavku dokumentacije). FrontEnd se nalazi unutar folder MoviePlus Front. 



## Funkcionalnosti sajta

* •	Registrovanje korisnika
* •	Logovanje korisnika
* •	Filtriranje filmova po datumu, vremenu i broju prikaza po stranici
* •	Pretraga filmova
* •	Paginacija 
* •	Brisanje korisnika
* •	Brisanje, dodavanje I izmena filmova
* •	Brisanje, dodavanje I izmena rezervacija
* •	Filtriranje logova po nazivu korisnika, use case I datumu od do
* •	Slanje emaila
* •	Swagger


## Dizajn baze podataka sajta

![](https://www.linkpicture.com/q/diagram.png)

# Napomene po stranicama:

## Dashboard.html

Polje Admin panel se pojavljuje samo kada je admin ulogovan     
Programirano je tako da se za isto vreme I salu pusta samo jedan film, ne moze vise. Tako da ce maksimalan broj pretraga za selektovani datum I vreme biti 4 filma, po jedan za svaku salu( Auditorium 1, 2, 3, 4)     
Klikom na Buy Ticket korisniku se salje email da je uspesno rezervisao kartu. Rezervisana karta mu se prikazuje na profilu    

![](https://www.linkpicture.com/q/dash.png)


## Profile.html

Prikaz podataka o trenutno ulogovanom korisniku kao I njegovih rezervisanih karata koje moze da odjavi 


![](https://www.linkpicture.com/q/profile.png)


## Admin.html


### Users

Prikaz korisnika uz paginaciju( 10 prikaza po stranici ) I ukupnim broj korisnika. Brisanje korisnika kao I unos novih

![](https://www.linkpicture.com/q/users.png)

### Movies

Prikaz filmova uz paginaciju( 10 prikaza po stranici ) I ukupnim broj filmova.
Brisanje( soft delete ) , unos I izmena filma 
Pretraga filmova po naslovu

![](https://www.linkpicture.com/q/movie.png)

### Logs

Pretraga logova po korisniku, use case, datumu od do
Paginacija (10 prikaza po stranici) I ukupan broj logova iz baze    
Brisanjem korisnika brisu se i svi logovi vezani za njega

![](https://www.linkpicture.com/q/logs.png)

### Screening

Screening tabela Predstavlja prikazivanje filma i po vremenu i u kojoj sali  
Update (in progress)   

![](https://www.linkpicture.com/q/Screenshot_1_50.png)