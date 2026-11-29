# Domácí úloha — týden Mini 2 / blok 3 — generování příkazů do C++

Tato samostatná domácí úloha navazuje na blok nad kapitolami 7–9.
V hodině se probírá teorie; celou metodu implementujete doma ve vlastní
kopii nového `block03-start`. Termín a způsob odevzdání určí vyučující.
`block03-solution` je reference k porovnání po vlastní práci.
Píšete **C++ implementaci překladače Mini**. Vstupní programy `.mini` už umí výrazy, větvení,
smyčky a funkce; vaším cílem je zachovat jejich význam při generování C++.

Předpokládá se orientace v C++17: reference, `std::variant` a
`std::get_if`, rekurzivní průchod AST a sestavování textu z řetězců.
Rozlišujte dvě úrovně: C++ překladače nyní vytváří text, zatímco hodnoty
`mini::Value` vznikají až při běhu vygenerovaného programu. Řetězec
vrácený `emitExpression` je jméno dočasné proměnné v tomto textu,
nikoli aktuální hodnota výrazu Mini.

## Jedna celá metoda

V [`src/codegen.cpp`](src/codegen.cpp)
nahraďte zástupné tělo této metody třídy `FunctionEmitter`:

```cpp
void emitStatement(const Statement &statement,
                   const std::size_t indentation = 2);
```

Referenční metoda má **73 neprázdných / 82 fyzických řádků včetně
prázdných řádků**. Počet řádků není podmínkou hodnocení. Cílem je jeden
úplný převod příkazu, který rekurzivně zpracuje i jeho vnořené příkazy.
Upravujte pouze tuto metodu a zachovejte její rozhraní.

## Dodaná infrastruktura a vstupní předpoklady

- Lexer, parser, resolver, runtime, CMake i celý převod `for` na core AST
  jsou již hotové. Vstup do generátoru prošel loweringem a kontrolou jmen.
- `emitExpression(expression, indentation)` emituje výpočet výrazu a vrací
  jméno jeho dočasné hodnoty. Vyhodnocování operandů a argumentů v pořadí
  zleva doprava i zkrácené `and`/`or` řeší tento dodaný pomocník.
- `writeLine(indentation, text)` zapíše odsazený řádek generovaného C++.
- `emitBlockContents(statement, indentation)` projde příkazy uvnitř
  očekávaného `BlockStatement`; vnější složené závorky sám negeneruje.
- `generatedVariableName(id)` převede vyřešený `SymbolId` na jméno C++
  proměnné. Nepoužívejte přímo původní Mini jméno: zastíněné deklarace
  musí zůstat rozlišené.
- Runtime poskytuje `mini::Value`, `mini::printValue` a `mini::requireBool`.
  `CompileError` s `Phase::Codegen` je připravený pro chybu generátoru.

Žádný nový parser ani runtime nepřidávejte. Nevyhodnocujte program Mini
uvnitř generátoru: generátor vytváří C++ text, jehož výpočty nastanou později.

## Kontrakt jednotlivých uzlů

| Uzel | Požadovaný účinek generovaného programu |
|---|---|
| `ReturnStatement` | Vyhodnotit výraz právě jednou a ihned ukončit aktuální funkci s jeho hodnotou. |
| `PrintStatement` | Vyhodnotit výraz a jednou zavolat `mini::printValue`. |
| `VarStatement` | Vyhodnotit inicializátor a vytvořit odpovídající lokální `mini::Value`; povolit také nevyužitou proměnnou. |
| `AssignmentStatement` | Vyhodnotit pravou stranu a změnit existující proměnnou podle jejího `resolved_id`. |
| `ExpressionStatement` | Provést výpočet včetně jeho účinků a zahodit výslednou hodnotu. |
| `IfStatement` | Zkontrolovat podmínku pomocí `requireBool` s kontextem `if condition`; vykonat právě vybranou větev. `else` může chybět. |
| `WhileStatement` | Před každou iterací znovu vyhodnotit podmínku a zkontrolovat ji s kontextem `for condition`; při nepravdě skončit. |
| `BlockStatement` | Vytvořit C++ blok a projít vnořené příkazy ve zdrojovém pořadí. |
| `ForStatement` | Odmítnout jako interní chybu fáze: `for statement reached code generation before lowering`. |

Neznámý druh příkazu odmítněte jako `unsupported statement node`.
Obě poslední diagnostiky jsou `CompileError(Phase::Codegen, ...)`.

Podmínka smyčky může číst hodnoty měněné tělem nebo volat funkci. Nestačí
ji vygenerovat před smyčku a poté opakovaně číst stejnou dočasnou hodnotu.
Dodané rozhraní proto umožňuje vytvořit C++ `while (true)`, vyhodnocení
podmínky vložit dovnitř a při nepravdě použít `break`.

Lowering již připravil pořadí inicializace → test → tělo → aktualizace
a správné vnoření bloků. Zachovejte je. Zejména návrat z funkce uvnitř
těla smyčky musí přeskočit její aktualizaci i další příkazy funkce.
Interní `WhileStatement` není nová zdrojová konstrukce jazyka Mini.

## Sestavení a porovnání fází

Příkazy spouštějte uvnitř svého rozbaleného balíčku, vedle `CMakeLists.txt`.
Potřebujete CMake alespoň 3.20 a překladač C++17. Níže je cesta binárky pro ověřované macOS prostředí;
vícekonfigurační generátor může použít například
`build/Debug/minic.exe`.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug
./build/minic ast priklady/03_nested_loops.mini
./build/minic lower priklady/03_nested_loops.mini
./build/minic check priklady/03_nested_loops.mini
./build/minic cpp priklady/03_nested_loops.mini
```

U tohoto platného programu jsou `tokens`, `ast`, `lower` a `check`
funkční už ve startu. Úspěšný `check` nic nevypisuje. `cpp` a `run`
narazí na záměrnou chybu ve fázi `codegen` s textem
`TODO BLOCK03: implement emitStatement`. To není runtime chyba Mini.

Po doplnění metody překladač znovu sestavte a porovnejte výsledek:

```sh
cmake --build build --config Debug
./build/minic cpp priklady/03_nested_loops.mini
./build/minic run priklady/03_nested_loops.mini
```

Očekávaný standardní výstup:

```text
0
1
10
11
```

Při ladění chybné smyčky běh přerušte, pokud se opakuje bez konce.
Zkontrolujte, kde v generovaném C++ leží výpočet podmínky a aktualizace.

## Příklady a očekávané výsledky

Soubory jsou ve složce [`priklady/`](priklady/).
Každý je samostatný program; spouštějte jej pomocí `run`.
Čárka v tabulce odděluje řádky výstupu, není znakem výstupu.

| Soubor | Očekávaný výsledek | Co odhaluje |
|---|---|---|
| `01_locals.mini` | `5`, `1` | Deklarace, přiřazení a zachování vnořeného scope. |
| `02_branches.mini` | `10`, `20` | Nevybraná větev se nesmí vykonat; obsahuje běhově chybný součet. |
| `03_nested_loops.mini` | `0`, `1`, `10`, `11` | Opakovaný test podmínky a rekurzivní generování smyček. |
| `04_zero_iterations.mini` | `100` | Inicializátor se provede jednou i při nulovém počtu iterací; tělo a update neběží. |
| `05_loop_shadowing.mini` | `99`, `99`, `7` | Lokální `i` v těle nesmí nahradit řídicí proměnnou při aktualizaci; vnější `i` zůstává. |
| `06_return_before_update.mini` | `42` | `return` uvnitř smyčky přeskočí update s výpisem `99`. |
| `07_discarded_result.mini` | `7`, `1` | Výrazový příkaz má účinky, ale jeho návratová hodnota `9` se nevypisuje. |
| `08_if_type_error.mini` | `runtime: if condition must be bool`, žádný stdout | Číslo se nesmí implicitně převést na bool. |
| `09_for_type_error.mini` | `runtime: for condition must be bool`, žádný stdout | Stejná kontrola platí pro každou testovanou podmínku smyčky. |

Poslední dva programy musí úspěšně projít `check`, ale při `run` skončit
nenulovým návratovým kódem. Jejich chyba vzniká až z druhů běhových hodnot.
To odlišuje chybu programu Mini od nedoplněné metody překladače.

## Dokončení a návaznost

Odevzdejte upravenou metodu v `src/codegen.cpp`, vlastní test zachování
významu a krátké vysvětlení nalezeného úseku vygenerovaného C++.
Vysvětlete, proč `06_return_before_update.mini` nevypíše `99` a proč se
podmínka `03_nested_loops.mini` nesmí vyhodnotit jen jednou před cyklem.

Tato etapa již podporuje funkce, parametry, volání, rekurzi, podmínky,
smyčky a operátory, **ale ještě nemá dělení ani spojování řetězců pomocí
`+`**. Řetězcové literály a jejich výpis fungují. Rozsah je výuková
podmnožina finálního Mini.

`block03-start` je nový připravený základ. Nepřepisujte jeho rozšířený
resolver svým souborem z bloku 2. Stejně tak do dalšího `block04-start`
automaticky nekopírujte celé starší soubory: vyučující dodá další
infrastrukturu a hotovou verzi dosavadních mechanismů. Vlastní řešení
uchovejte odděleně a porovnejte jeho chování s dodanou verzí.

## Kontrola před odevzdáním domácí úlohy

- Odevzdávaná změna je omezena na předepsanou třídu, metodu nebo funkci.
  Okolní připravená infrastruktura a `balicek.json` zůstávají zachované.
- Projekt jde sestavit a dodané příklady mají přesně uvedené výsledky,
  včetně očekávaných chyb. Výchozí TODO už při jejich spuštění nenastává.
- Přiložte vlastní příklad či příklady a vysvětlení požadované v oddílu
  o odevzdání. Zapište příkazy, očekávané i skutečné výsledky; samotný
  screenshot úspěšného sestavení neprokazuje správnost řešení.
- Odevzdávejte upravený zdrojový soubor, vlastní `.mini` příklady a stručný
  text výsledků. Build adresář ani spustitelné soubory nejsou potřeba.

## Jazyk dokumentace a technických výstupů

Zadání, vysvětlení a pokyny jsou česky. Názvy funkcí, druhů uzlů,
příkazy `minic` a klíčová slova Mini jsou součástí rozhraní a nepřekládají se.
Přesné původní diagnostiky jsou uvedené spolu s českým vysvětlením,
aby šlo očekávanou chybu porovnat se skutečným výstupem.

## Volitelná automatická kontrola

Přiložený český ověřovač vyžaduje Python 3.10 nebo novější. Pro sestavení
překladače ani ruční příkazy výše není Python potřebný. Před doplněním
studentské části lze ověřit, že výchozí projekt hlásí očekávané TODO:

```sh
python3 overit.py --prekladac build/minic --vychozi
```

Po doplnění a novém sestavení spusťte kontrolu řešení:

```sh
python3 overit.py --prekladac build/minic
```

Režim `--vychozi` je kontrola nedoplněné studentské verze; úspěch v tomto
režimu není úspěchem řešení. V balíčku s hotovým řešením jej nepoužívejte.
Kontrola řešení spouští příklady z `priklady/` a porovnává jejich výstupy
s `priklady/cases.json`. Záporný příklad uspěje právě tehdy, když program
skončí očekávanou chybou. Vlastní testy a vysvětlení nenahrazuje.
