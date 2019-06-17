Projekat **ProdajaSladoleda** je zamišljen kao online prodavnica sladoleda. Izrađen je u okruženju Visual Studio 2019. 

**Poslovna politika je  u kratkim crtama sledeća:**

* Sladoledi (_**product**_) su podeljeni po kategorijama (_**category**_) i svakoj kategoriji je određena cena po kilogramu sladoleda.
* Postoji korisnik (_**user**_), koji može imati jednu od  uloga (_**role**_): 
kupac (_**customer**_), zaposleni (_**employee**_) i admin.
* Neregistrovani korisnik vidi aktivne proizvode, bez mogućnosti da ih poruči.
* Registrovani korisnik vidi aktivne proizvode, i može da ih poruči.
Kreira porudžbinu (_**order**_), sa njenim stavkama (_**orderdetail**_). Nakon kreiranja biva obavešten emailom da je porudžbina uspešno kreirana(samo u **API**-ju).
* Zaposleni i administrator imaju mogućnost **CRUD** operacija nad entitetima, npr. zaposleni doda novi proizvod u bazu, o čemu administrator biva odmah obavešten emailom(samo u **WEB**-u).

**Postoji nekoliko pravila vezano za entitete.**

* Korisnik je generalno ili kupac ili zaposleni, pa se prilikom kreiranja kupca ili zaposlenog, podrzumeva da postoji odgovarajući korisnik, odnosno kada se kreira korisnik automatski se kreira ili kupac ili zaposleni.
* Stavka porudžbine se ne može kreirati, ako već ne postoji porudžbina kojoj će biti pridružena.
* Proizvod se može dodati samo u aktivnu kategoriju.
