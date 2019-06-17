Ceo projekat se sastoji od vise podprojekata (slojeva). To su:

![](https://user-images.githubusercontent.com/51711988/59632027-84503580-9149-11e9-8f90-bccb4f3a3444.jpg)

-	**ProdajaSladoleda.DataAccess**, klasna biblioteka za pristup i konfigurisanje podataka;
-	**ProdajaSladoleda.Domain**, klasna biblioteka za definisanje tabela i relacija između njih;
-	**ProdajaSladoleda.Application**, klasna biblioteka u kojoj se definišu potrebe poslovne politike, interfejsi za komande(**Commands**), klase za prenos podataka(**DataTransfer**), klase za filtraciju podataka(**Searches**) i klase za izuzetke (**Exceptions**);
-	**ProdajaSladoleda.EFCommands**, klasna biblioteka za implementaciju definisane poslovne politike kroz Microsoft-ov EntityFrameworkCore.

Zatim slede slojevi koji su u dodiru sa korisnicima aplikacije. To su
**API** i **WEB** koji se nalaze u folderu **Applications** u rutu glavnog projekta.

![](https://user-images.githubusercontent.com/51711988/59632664-fd9c5800-914a-11e9-9433-88954bd5c253.jpg)

U **API** projektu su kontroleri za sve entitete, sa opisom akcija koje rade, u okviru **summary**-a, a u **WEB**-u su samo dva ključna: **products** i **categories**. Za **API** je instaliran i Swagger.

![](https://user-images.githubusercontent.com/51711988/59632872-8c10d980-914b-11e9-9653-f354220ee07f.jpg)

Odnosi između slojeva su sledeći:

-	**API** i **WEB** se referenciraju na **ProdajaSladoleda.Application**, **ProdajaSladoleda.DataAccess** i **ProdajaSladoleda.EFCommands**;

-	**ProdajaSladoleda.Application** se referencira na **ProdajaSladoleda.DataAccess**;

-	**ProdajaSladoleda.EFCommands** se referencira na **ProdajaSladoleda.Application** i **ProdajaSladoleda.DataAccess**;

-	**ProdajaSladoleda.DataAccess** se referencira na **ProdajaSladoleda.Domain**;

-	**ProdajaSladoleda.Domain** nema referenci ni prema kome.


Na žalost, nisam stigao da uradim autorizaciju i upload slike.
Pozdrav ...
