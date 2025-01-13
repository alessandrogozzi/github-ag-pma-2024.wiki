**Tato aplikace umožňuje uživateli interaktivně přidávat ozdoby na vánoční stromek a přetahovat je na libovolné místo. Uživatel má na výběr 3 různé ozdoby, které lze přidávat kliknutím na příslušná tlačítka.**

# Postup implementace

## Layout obrazovky

Layout využívá ConstraintLayout pro přesné umístění všech prvků. V layoutu aplikace je ve středu obrazovky umístěn obrázek vánočního stromku, který slouží jako hlavní prvek aplikace. Ve spodní části obrazovky se nacházejí tři tlačítka, každé s jiným typem ozdoby. První tlačítko vytvoří na obrazovce vánoční kuličku, druhé tlačítko sněhovou vločku a třetí hvězdu. Tlačítka jsou vložená do lineárního layoutu uvnitř ContaintLayout horizontálně a každé tlačítko má svoje příslušné ID.

## Hlavní aktivita (MainActivity)

Hlavní aktivita obsahuje logiku pro přidávání a manipulaci s ozdobami. Když uživatel klikne na tlačítko, vytvoří se nový obrázek ozdoby, který se náhodně umístí na stromek. 

* Před spuštěním hlavní funkce aplikace je zajištěno, že layout byl již vykreslen, aby bylo možné správně určit jeho rozměry. Tato kontrola je prováděna pomocí addOnGlobalLayoutListener.
* addOnGlobalLAyoutListener aktivuje funkci setupButtons(), která nastaví tlačítka a volá jejich příslušné setOnClickListenery. Ke každému tlačítku je přiřazen obrázek pomocí funkce addOzdobra().
* Funkce addOzdoba() vykreslí příslušné ozdoby, nastaví jim velikost 150x150 pixelů, umístí je na náhodnou pozici v layoutu a přidá posluchač OnTouchListener, který umožňujě přetahování.
* setOntouchListener volá DragTouchListener(), která sleduje dotykové události uživatele. Při uchopení ozdoby (ACTION_DOWN) se zaznamená počáteční pozice, a při pohybu prstu po obrazovce (ACTION_MOVE) se aktualizuje pozice ozdoby v reálném čase.