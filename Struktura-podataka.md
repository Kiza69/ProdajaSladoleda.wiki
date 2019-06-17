Termini u zagradama (sa prethodne strane) su uzeti za entitete za bazu podataka **ProdajaSladoleda**.

Na osnovu ER modela kreirana je istoimena baza podataka sa tabelama za odgovarajuće entitete i relacijama izmedju njih.

Baza je kreirana migracijom iz projekta:

* **ProdajaSladoleda.DataAccess** metodom „code first“ iz Microsoft-ovog **EntityFrameworkCore**-a 

* sa konfiguracijama datim u folderu **ProdajaSladoleda.DataAccess/Cofigurations**,

* DbContext-om (folder **ProdajaSladoleda.DataAccess/EFDataAcces**), 

* dok su u projektu **ProdajaSladoleda.Domain** kreirane odgovarajuce klase za entitete i relacije.

**Dijagram baze:**
![ProdajaSladoledaERModel](https://user-images.githubusercontent.com/51711988/59629352-eb1e2080-9142-11e9-99f8-521f2f7f1686.jpg)