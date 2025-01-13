Aplikace umožňuje uživatelům vytvářet otázky s možností výběru jedné správné odpovědi ze čtyř možností. Po vytvoření otázkového seznamu lze spustit kvíz, kde se otázky zobrazují v náhodném pořadí. Po zodpovězení všech otázek se uživateli zobrazí skóre vyjadřující počet správných odpovědí.

# MainActivity

Aplikace se spouští v hlavní obrazovce (MainActivity), která obsahuje jednoduché menu se třemi tlačítky rozvrženými pomocí LinearLayout.
* První tlačítko slouží ke spuštění kvízu a otevírá pohled SpustitKvizActivity.
* Druhé tlačítko slouží k přidání otázky a otevírá pohled PridatOtazkuActivity.
* Třetí tlačítko slouží pro mazání otázek a otevírá pohled OdebratPohledAactivity.

# SpustitKvizActivity

Tato aktivita zajišťuje spuštění kvízu, zobrazování otázek v náhodném pořadí a vyhodnocení odpovědí uživatele. Po dokončení kvízu se zobrazí skóre a je přesměrován do hlavního menu.

Layout je definován pomocí LinearLayout. Obsahuje hlavní textové pole TextView pro zobrazení aktuální otázky s centrálním umístěním, modrým pozadím a bílým textem. Dále se na layoutu nachází čtyři tlačítka (Button) pro každou odpověď. Každé tlačítko má zelené pozadí a černý text. Tlačítka se zarovnávají pod sebou vertikálně.

V SpustitKvizActivity se nachází

* Nejdřív se inicializuje lokální databáze. Dále jsou otázky z databáze načteny prostřednictvím Room frameworku a data jsou získána pomocí metody collect a náhodně promíchána pomocí shuffled. Dále dojde k zobrazení první otázky na layoutu pomocí metody displayQuestion a tím kvíz započne.
* Dále jsou nastavena akce pro jednotlivá tlačítka odpovědí, která volají metodu checkAnswer().
* Metoda displayQuestion slouží k zobrazení nové otázky. Přiřazuje k textům na layoutu novou otázku a čtyři odpovědi.
* Metoda checkAnswer kontroluje, zda je odpověď správná a pokud ano, tak zobrazí toast a zvýší skóre uživatele. Pokud nesprávném zodpovězení zobrazí pouze toast. Dále kontroluje, zda se vyčerpaly všechny otázky a pokud se nevyčerpaly, tak volá metodu displayQuestion pro zobrazení nové otázky.
* Metoda EndQuiz zobrazí ukončovací text a konečné skóre uživatele a po krátkém časovém úseku přesune uživatele zpátky na hlavní menu.

# PridatOtazkuActivity

Tato aktivita umožňuje uživateli přidávat nové otázky do kvízu zadáním textu otázky, čtyř možných odpovědí a čísla správné odpovědi. Data jsou následně uložena do databáze.

Layout je definován vertikálně pomocí LinearLayout a obsahuje pět vstupních polí (EditText) pro zadání otázky, odpovědí a čísla správné odpovědí a dvě tlačítka pro odeslání otázky do databáze a druhé pro návrat do hlavního menu.

* Nejdřív se inicializuje databáze pomocí Room a přiřadí se prvky z layoutu k proměnným.
* Po stisknutí tlačítka odeslání jsou data z jednotlivých polí jsou načtena. Pokud jsou některá pole prázdná nebo hodnota správné odpovědi není mezi 1–4, zobrazí se uživateli chybová zpráva Toast. Pokud je validace úspěšná, nová otázka je uložena do databáze prostřednictvím DAO. Po úspěšném uložení se zobrazí potvrzovací zpráva Toast a aktivita se ukončí.
* Dále se zde nachází setOnClickListener pro tlačítko zpět, které uživatele vrátí na hlavní menu.

# OdebratOtazkuActivity

Tato aktivita umožňuje uživateli odstranit konkrétní otázku z databáze podle jejího ID. Kromě mazání umožňuje také resetování všech ID a zobrazení seznamu aktuálních otázek.

Layout je tvořen vertikálně pomocí LinearLayout a uvnitř se nachází nadpis TextView, pole EditText pro zadání ID otázky, dvě tlačítko pro odstranění otázky a resetování ID (aby ID otázek začínalo znovu od 0), tlačítko zpět pro návrat do menu a RecyclerView pro zobrazení seznam otázek. K layoutu se pojí activity_list.xml, který slouží jako hlavní layout pro RecyclerView a item_question.xml, který slouží jako šablona pro jednotlivé prvky RecyclerView. Layouty spojuje soubor ListActivity.kt.

Dále má RecyclerView adaptér QuestionAdapter.kt, kde je kód pro zobrazení seznamu dat. Nachází se tam metody onCreateViewHolder, která vytvoří instanci viewHolder a vrátí ji. Také využívá layoutový soubor item_question.xml. Metoda onBindViewHolder je volána pro každý prvek, který bude zobrazen v seznamu. Tato metoda naplní obsah daty z questions seznamu. Metoda getItemCount vrací počet položek v seznamu, tedy počet otázek v seznamu questions. Tato metoda informuje RecyclerView, jak mnoho položek má zobrazit. Dále se zde nachází vnitřní třída QuestionViewHolder, která dědí z RecyclerView.ViewHolder a představuje jeden prvek seznamu.

* Nejdřív se inicializuje databáze pomocí Room a přiřadí prvky z layoutu k proměnným.
* Dále se inicializuje RecyclerView a načtou se v něm otázky z databáze pomocí metody collect.
* Tlačítko pro mazání otázky má nastavený setOnClickListener, který pomocí metody deleteById() odstraní otázku z databáze a znovu načte recyclerView. Zároveň se tady kontroluje zda před stisknutím tlačítka uživatel zadal do pole ID otázky, kterou chce smazat.
* Tlačítko pro resetování ID má nastavený setOnClickListener, který pomocí DAO zalová metody clearAllOtazky(), která smaže všechny otázky a resetOtazkaID(), která resetuje ID aby začínalo zase od 0.
* Dále se zde nachází setOnClickListener pro tlačítko zpět, které uživatele vrátí na hlavní menu.

# Databáze

## AppDatabase.kt

AppDatabase.kt definuje databázovou třídu pomocí knihovny Room. Dědí z RoomDatabase. Definuje entity které budou v databázi uloženy a verzi databáze. Tady je konkrétně entita Otazka. Třída má metodu otazkaDao(), která vrací instanci DAO pro manipulaci s daty.

## Otazka.kt

Otazka.kt reprezentuje řádek v tabulce v databázi. Tabulka (entita) je pojmenovaná "otazky". Je zde deklarováno, jaké má tabulka sloupce. Tabulka má sloupce: id, textOtazky, odpoved1 až odpoved4 a spravnaOdpoved. Anotace PrimaryKey je použiva pro primární klíč pro atribut id, který je generován automaticky.

## OtazkaDao.kt

OtazkaDao.kt definuje DAO (Data Access Object) pro přístup k datům. Zde se nachází různé metody pro manipulaci s tabulkou otazky. Nachází se zde 5 metod:
* Insert pro vložený nové otázky.
* GetAllOtazky pro získání všech otázek.
* DeleteById pro smazání konkrétní otázky.
* ClearAllOtazky pro smazání všech otázek.
* ResetOtazkaId pro resetování ID.

 

