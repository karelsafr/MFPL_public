# Řešení týdne Mini 1: resolver lokálních jmen

Referenční řešení **domácí úlohy** k příslušnému bloku kurzu. Použijte je
k porovnání po vlastní implementaci. [ZADANI.md](ZADANI.md) je stejný
kontrakt jako ve studentském startu; popis nedoplněnosti v něm se vztahuje
k výchozí verzi.

Hotová implementace je třída `Resolver` v [src/resolver.cpp](src/resolver.cpp).
Její úlohou je propojit každé čtení a přiřazení s deklarací, ke které patří.
Neuchovává hodnoty proměnných a nespouští program Mini.

## Reprezentace a invarianty

`scopes_` je zásobník map. Poslední mapa patří právě zpracovávanému
nejvnitřnějšímu bloku. Každá položka obsahuje jméno a `Binding{id, defined}`.
`next_symbol_` se při otevření ani zavření bloku nenuluje: každá deklarace
dostane odlišné ID v celém průchodu. Odkazy na stejnou deklaraci naopak
dostanou totožné ID.

Resolver má odkazy na vstupní `SourceText` a měněný `Program`. `run`
otevře rozsah těla `main`, projde `main_body`, rozsah uzavře a vrátí
`Resolution{}`. V této etapě ještě není seznam obecných funkcí.

## Průchod příkazy a výrazy

Příkazy se procházejí ve zdrojovém pořadí. Výpis a výrazový příkaz předají
výraz ke kontrole. Přiřazení nejprve vyhledá cílovou vazbu, uloží její ID
do AST a zkontroluje pravou stranu. Blok otevře novou mapu, rekurzivně
zpracuje své příkazy a mapu odstraní. Neočekávaný uzel příkazu je interní
chyba `unsupported statement node`.

Ve výrazu se vyhledá jméno proměnné nebo rekurzivně projdou závorky.
Literály nemají jmennou vazbu a nevyžadují změnu. Binární operátory ani
volání v AST této etapy nejsou; nepřidávají se do řešení cvičení.

## Proč deklarace potřebuje dva stavy

Při deklaraci se do aktuální mapy nejprve vloží `Binding{id, false}`.
Pokus o druhé vložení téhož jména do stejné mapy je chyba. Nové ID se
zapíše k deklaraci v AST a čítač se posune.

Teprve potom se projde inicializátor a příznak `defined` se nastaví na
`true`. Vnitřní `var x = x;` tak nenajde vnější `x`: nejbližší vazba už
existuje, ale není definovaná. Výsledkem musí být chyba vlastního
inicializátoru. Přeskočení této vazby by změnilo pravidlo Mini.

## Vyhledávání a diagnostiky

Mapy se prohledávají od nejvnitřnější k nejvzdálenější. První nalezená
definovaná položka určuje výsledek. První nedefinovaná položka je chyba
vlastního inicializátoru, nikoli pokyn pokračovat ven. Nenalezené jméno
je chyba `unknown variable`. Diagnostika používá fázi `Resolve`, jméno
souboru a úsek původního jména.

V příkladu [01_shadowing.mini](priklady/01_shadowing.mini) může mít vnější
`x` ID 0 a vnitřní `x` ID 1. První vnitřní výpis patří k ID 1 a vypíše 20.
Po opuštění bloku už je viditelná jen ID 0; další přiřazení mění tuto
vnější vazbu a závěrečný výpis dává 30. Čísla ID jsou implementační volba,
rozhodující jsou jejich odlišnost a správné propojení.

## Ověření řešení

Z kořene tohoto balíčku:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug
./build/minic check priklady/01_shadowing.mini
./build/minic run priklady/01_shadowing.mini
./build/minic check priklady/05_self_initializer.mini
```

První `check` je tichý, `run` vypíše `20` a `30`. Poslední příkaz musí
skončit s návratovým kódem 1 a textem
`cannot read variable 'x' in its own initializer`. To je očekávaný záporný
test. Všechny příklady a jejich očekávání jsou v [ZADANI.md](ZADANI.md).

Kontrolujte také dvojici sousedních bloků, deklaraci po použití, přístup
ven z bloku a změnu vnější proměnné. Úspěch jediného výpisu neověří správné
chování zásobníku rozsahů.

## Přechod na další týden

Vyučující předá nový projekt s operátory, řízením toku a více funkcemi.
Jeho rozšířený resolver používá stejné principy, ale jinou strukturu
`Program`. Tento soubor se do něj celý nekopíruje. Student porovná
invarianty vazeb; další vlastní úlohou už bude generování příkazů.

## Souhrnná automatická kontrola

Pokud máte Python 3.10 nebo novější, po sestavení spusťte:

```sh
python3 overit.py --prekladac build/minic
```

Přepínač `--vychozi` sem nepatří: ověřuje očekávanou nedoplněnost
studentského základu, nikoli správnost hotového řešení. Úspěšný běh
přiložených příkladů doplňte vlastními případy a vysvětlením invariantu.
