**Tato aplikace umožňuje uživateli interaktivně přidávat ozdoby na vánoční stromek a přetahovat je na libovolné místo. Uživatel má na výběr 3 různé ozdoby, které lze přidávat kliknutím na příslušná tlačítka.**

# Postup implementace

## Layout obrazovky

Layout využívá ConstraintLayout pro přesné umístění všech prvků. V layoutu aplikace je ve středu obrazovky umístěn obrázek vánočního stromku, který slouží jako hlavní prvek aplikace. Ve spodní části obrazovky se nacházejí tři tlačítka, každé s jiným typem ozdoby. První tlačítko vytvoří na obrazovce vánoční kuličku, druhé tlačítko sněhovou vločku a třetí hvězdu. Tlačítka jsou vložená do lineárního layoutu uvnitř ContaintLayout horizontálně a každé tlačítko má svoje příslušné ID.

## Hlavní aktivita (MainActivity)

Hlavní aktivita obsahuje logiku pro přidávání a manipulaci s ozdobami. Když uživatel klikne na tlačítko, vytvoří se nový obrázek ozdoby, který se náhodně umístí na stromek. Každé tlačítko má svůj posluchač událostí (setOnClickListener), který zajišťuje vytvoření odpovídající ozdoby a předá obrázek. Tlačítka jsou nastavená pomocí listeneru addOnGlobalLayoutListener, který po vykreslení layoutu zjistí jeho velikost a aktivuje funkci setupButtons(), která nastaví tlačítka a volá jejich příslušné listenery. Jednotlivé listenery pro tlačítko volají funkci addOzdoba, která nastaví velikost přidané ozdoby na 150x150 pixelů, umístí obrázek náhodně do layoutu a přidá k němu posluchač dotyků (OnTouchListener), aby se dal přetahovat. Přidané ozdoby jsou interaktivní – lze je dotykem uchopit a přesouvat na libovolné místo na obrazovce. Tato funkcionalita je implementována pomocí posluchače dotykových událostí (OnTouchListener), který sleduje pohyb prstu po obrazovce (ACTION_DOWN) a aktualizuje polohu ozdoby v reálném čase (ACTION_MOVE).