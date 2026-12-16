# Revize projektu — prosinec 2026

## Stručně

Revize našla dvě vady, které viditelně kazily veřejný web. Zbytek byly chyby v nástrojích a nesoulad v dokumentaci.

- **LLM koeficient na webu je zkreslený dolů.** Limit `max_tokens: 300` zahrnuje i „přemýšlení" reasoning modelů. Gemini 3.1 Pro proto mělo useknutých 195 z 199 odpovědí, ze 108 zmizel řádek s národností. GPT‑5.5 a DeepSeek vrátily 19× prázdnou odpověď, kterou nástroj počítal jako „nezná". Zasaženo je 114 z 200 lidí. Kód je opravený a data jsou 16. 12. 2026 přepočítaná (viz bod 1).
- **František Straka byl v žebříčku dvakrát.** Má na Wikidatech dvě data narození. Druhá kopie neměla profesi, všechny modely dostaly 0 a Straka vedl kartu „Zná Wikipedie, ne AI". V `data.json` je odstraněný, generátor už duplicity nepustí.

Zbytek oprav je v sekci „Opraveno". Rozhodnutí, která jsou na tobě, jsou seřazená podle dopadu v sekci „K rozhodnutí".

---

## Co se dá o známých lidech vytěžit z wiki dat

Projekt používá tři signály ze zhruba deseti dostupných. Je to rozumný výběr, protože každý měří něco jiného.

| Signál | Zdroj | Co měří | V projektu |
|---|---|---|---|
| Sitelinky | Wikidata `wikibase:sitelinks` | dosah napříč jazyky | ano, globální osa |
| Jen jazykové verze Wikipedie | SPARQL `schema:isPartOf/wikibase:wikiGroup "wikipedia"` | čistší dosah (bez Wikicitátů, Commons…) | ne |
| Externí identifikátory | `wikibase:identifiers` | institucionální stopa: knihovny, VIAF, ale i IMDb, Spotify, sociální sítě | ano, trvalá osa |
| Počet tvrzení | `wikibase:statements` | jak podrobně je člověk popsaný | ano, doplněk trvalé osy |
| Ocenění, díla, funkce, týmy | P166, P800, P39, P54 | konkrétní doložená prestiž | ne |
| Kolik položek na člověka odkazuje | SPARQL zpětné odkazy | vliv a propojenost (autor, režisér, manžel…) | ne, nad celou populací drahé |
| Odznaky „nejlepší/dobrý článek" | badges u sitelinků | kvalita a péče o článek | ne |
| Čtenost | Wikimedia REST, měsíčně od 7/2015, dělené na lidi/boty | pozornost | ano: cs (žebříček), cs+en (wikifight) |
| Čtenost napříč všemi jazyky | 1 dotaz na jazyk | globální pozornost | ne |
| Délka článku, editace, editoři, odkazy uvnitř Wikipedie | MediaWiki API | „encyklopedická váha" | ne |

**Jak to srovnávat.** Dosah, trvalost a pozornost jsou tři různé věci a projekt je správně drží odděleně. Logaritmus je nutný, protože sláva má mocninné rozdělení: Trump má 484 identifikátorů, prezident Petr Pavel 41. Pro inspiraci se hodí Pantheon z MIT. Jeho index kombinuje počet jazykových verzí, čtenost mimo angličtinu, stabilitu čtenosti v čase a to, jak dlouho je člověk známý. Kolísání čtenosti tedy bere jako signál, nejen jako šum k tlumení.

Známá zkreslení dat: sportovci mají díky mezinárodní kariéře hodně cizojazyčných pahýlů (proto má globální osa jen 20 %). Na Wikipedii je méně žen. Lidé známí hlavně online články často nemají. A čtenost jen z cs.wiki znevýhodňuje Čechy známější v cizině.

---

## Opraveno

| Kde | Co bylo špatně | Oprava |
|---|---|---|
| wikifight | „Messi" ani „Havel" nenašly správného člověka: prefixové hledání je utopilo mezi hvězdokupami, městy a stránkami o příjmení | sloučeno s fulltextem omezeným na lidi (`haswbstatement:P31=Q5`) |
| všechny | Lionel Messi a další se zobrazovali jako „Q615": label service bez jazyka `mul` | `"cs,mul,en"` |
| všechny | 25 měsíců čtenosti místo 24, z toho poslední neúplný (běžící měsíc, uměle nízký) | 24 celých měsíců, končí posledním dnem minulého (oprava konce na `…1130` 16. 12. 2026) |
| všechny | výpadek čtenosti (429, Wikimedia od 2025 přísně omezuje dotazy) se tiše započítal jako nula. Ve wikifightu se nula navíc uložila do cache | výpadek ≠ nula. Wikifight ho ukáže, generátor zkusí znovu a pak skončí chybou, místo aby zapsal nuly |
| wikifight | pruhy os se nikdy nevybarvily: výplň byla řádkový `<span>` se šířkou 0 px | `display:block` |
| wikifight | výchozí volba brala jen počet jazyků: „Gott" vybral Gottfrieda Leibnize | nejdřív shoda jména/příjmení, pak jazyky |
| wikifight | druhý klik na nenalezené jméno zůstal viset na „Hledám osobnosti…" | opraveno |
| wikifight | při rychlém přepínání rozbalovátka mohl starší výsledek přepsat novější | výsledky mají pořadové číslo |
| generátor, top500llm | duplicitní osoby (víc dat narození) | deduplikace podle QID, i při načtení staré cache |
| llmfight | stejná duplicita v kandidátech (`GROUP BY ?birth`) | `MIN(YEAR(?bd))` |
| generátor, top500llm, llmfight | `max_tokens: 300` usekával odpovědi, prázdná odpověď = „nezná" | `max_tokens: 2000`, prázdná/useknutá odpověď = model nedostupný, useknuté odpovědi v cache se přeměří |
| llmfight vs. ostatní | slovník oborů `FIELDS` se rozešel: llmfight neznal módu, náboženství a polovinu sportů | sjednoceno, komentář upozorňuje na tři kopie |
| top500llm | po první chybě (např. chybějící klíč) další pokus spadl na chybějícím prvku | progress se staví znovu |
| seed | chyběla pojistka proti jménu „Q…" | doplněna |
| web | na telefonu se ze tabulky ukázalo jen pořadí, jméno a skóre z dat. Sloupce „Z modelů" a „Rozdíl", tedy pointa celého webu, byly useknuté | na mobilu jen čísla, bez pruhů a koleček |
| web | lepkavá hlavička tabulky nefungovala (`overflow:hidden`) | `overflow:clip` |
| generátor, top500llm, llmfight | slovník oborů neznal kosmonauta, koulaře, mezzosopranistku ani preláta. Vladimír Remek (11. místo) dostal 6/10, přestože všech sedm odpovědí bylo správně. Fibingerová 4/10, Kožená 9/10, Graubner 6/10 | doplněno, nově obor `kosmonautika`. Přepočet z cache, bez nových dotazů: Remek 10, Fibingerová 8, Kožená 10, Graubner 8 |
| generátor | osobní e-mail v User-Agentu ve veřejném repu | URL repa, vlastní kontakt přes `UA_CONTACT` |
| dokumentace | `ve-vahach-seed.html` neexistuje (soubor je `wiki500seed.html`). „Počet jazyků Wikipedie" byl ve skutečnosti počet sitelinků. `max_tokens` a další | opraveno v CLAUDE.md, README a protokolu |

---

## K rozhodnutí

Seřazeno podle dopadu. U každé položky je doporučení.

### 1. Přepočítat data webu — hotovo 16. 12. 2026
Přepočteno s novým poolem a starou LLM cache (zkopírovanou z `~/ai/llmfight`). Modely dostaly 187 placených dotazů: 124 přeměřených vadných odpovědí a 63 pro 9 nováčků v top 200 (8 lidí vypadlo, mezi nimi Robert Lang). Čtenost u 72 lidí napoprvé selhala na limitu Wikimedie, druhý pomalejší pokus prošel u všech.
- Gemini dalo „poznal napůl" 1× místo 101×, GPT‑5.5 nulu 2× místo 10×, DeepSeek 3× místo 12×.
- Koeficient 10 má 143 lidí místo 132. Nikomu koeficient neklesl, 35 lidem stoupl (největší skok: Jiří Novotný 2 → 9).
- Rozsah skóre z dat v top 200 je 474–926.

### 2. Stropy wikifightu jsou nízko (vysoký dopad na zábavu)
`REF.ids = 60`, ale Gott má 142 identifikátorů, Čapek 233, Musk 297, Trump 484. Kdo má přes 60, má hlavní složku trvalé osy (37,5 % celého skóre) na maximu. U sitelinků (strop 250) a čtenosti (strop 300 000 zobrazení) se navíc stropu dotkne každá světová celebrita. Trump × Musk tak vyjde 1000 : 988 a rozhoduje skoro jen náhoda. **Návrh:** `sitelinks 350, ids 500, statements 1000, pv 3 000 000`. Čísla klesnou, zato se rozliší i vrchol.

### 3. Globální osa: sitelinky, nebo jen Wikipedie?
Sitelinky počítají i Wikicitáty, Wikizdroje a Commons. Čapek má 110 sitelinků, ale 83 Wikipedií, Havel 145 a 112. Nejvíc to nadhodnocuje spisovatele a historické postavy. **Návrh:** ve wikifightu počítat jen Wikipedie (dotaz na ≤25 lidí je levný). V žebříčku buď totéž (ověřit, jestli poolový dotaz nespadne na timeout), nebo nechat sitelinky a v textu webu psát přesně „jazykové verze Wikipedie a sesterských projektů".

### 4. Čtenost bez botů
Všechny nástroje berou `all-agents`, tedy i vyhledávací roboty a automaty. U Trumpa na en.wiki je to 2,08 mil. zobrazení měsíčně, z toho jen 1,64 mil. od lidí (boti tvoří 21 %). U Gotta na cs.wiki je to kolem 5 %. Boti navíc vyrábějí falešné špičky, které pak tlumí spike‑penalizace. **Návrh:** přejít na `user`. Jde o jednoslovnou změnu, ale mění čísla, takže to musí jít spolu s přepočtem.

### 5. „Rozdíl" na webu míchá dvě nesrovnatelné škály
`wikiNorm = composite/100` je percentil v poolu 500. Top 200 má proto skóre 484–942, kdežto LLM koeficient je ze 132 z 200 případů 10. Karta „Zná AI víc" tak ve skutečnosti ukazuje lidi z konce žebříčku, které modely znají. To není objev, ale artefakt škály. **Návrh:** rozdíl počítat z pořadí (percentil v rámci zveřejněných 200 pro obě metriky), nebo kartu „Zná AI víc" do přepočtu skrýt.

### 6. Blocklist jmen — rozhodnuto 16. 12. 2026: nepřidávat
Žebříček zůstává čistě datový, nikoho ručně nevyřazujeme. Na kartě „Zná Wikipedie, ne AI" jsou proto Nikita Denise (1.), Daniella Rush (3.) a Dolly Buster (4.).

### 7. Prázdná profese = 0
Když člověk nemá na Wikidatech profesi (P106), auto-verifikace nemá s čím porovnat a všechny modely dostanou 0. Teď se to v top 200 neděje, ale u nových lidí může. **Návrh:** takového člověka označit „neověřitelné" a nezapočítat.

### 8. Výběr poolu odporuje vahám
Pool je „top 500 podle sitelinků" (`ORDER BY DESC(?linkcount)`), tedy podle osy, která má záměrně jen 20 % váhy kvůli zkreslení ve prospěch sportovců. Domácí herec s pár jazykovými verzemi, ale velkou čteností a hodně autoritami se do poolu vůbec nedostane. **Návrh:** pool 1 500–2 000 podle sitelinků, nebo sjednocení „top podle sitelinků" a „top podle identifikátorů".

### 9. Remízy v percentilech
`pctRanks` dává stejným hodnotám různé percentily podle náhodného pořadí řazení. Lidi se stejným počtem sitelinků tak dělí až desítky bodů, aniž by se v čemkoli lišili. **Návrh:** průměrné pořadí pro shody. Mění to čísla, proto spolu s přepočtem.

### 10. Google Fonts na veřejném webu
Načítání fontů z Google posílá IP návštěvníků do USA. Soud v Mnichově kvůli tomu v roce 2022 přiznal návštěvníkovi odškodné. **Návrh:** fonty hostovat u sebe (dva soubory woff2), nebo použít systémové písmo jako `qrfight`.

### 11. Drobnosti
- Spike ve wikifightu porovnává maximum z cs/en se součtem mediánů. Přesnější je sečíst měsíční řady a z nich vzít medián i špičku.
- Seed tiše přeskočí obor, kterému vyprší dotaz. Uživatel to nepozná.
- `top500llm` nechá změřenou osobu v paměti i s nedostupnými modely a do obnovení stránky ji znovu nezměří.
- `llmfight` má pořád jen prefixové hledání. Fulltext jako ve wikifightu by potřeboval jména ze SPARQL (prompt nesmí dostat QID).
- `wikifight.html` teď existuje dvakrát: tady a v samostatném projektu `../wikifight`. Rozhodnout, která verze je kanonická.

### 12. Slovenská národnost — hotovo 16. 12. 2026
Po přepočtu vedou kartu „Zná Wikipedie, ne AI" Július Bielik (1.) a Jozef Chovanec (3.). Modely je znají jako fotbalisty, jen napíšou „Slovak": oba se narodili na Slovensku a mají české občanství. Auto-verifikace bere národnost jen jako `czech|česk|bohemia` (`Czechoslovak` projde), takže „Slovak" dá 1 místo 2. Karta pak ukazuje artefakt, ne mezeru ve znalosti. **Návrh:** uznat „Slovak", když má člověk na Wikidatech místo narození na Slovensku nebo občanství Československa (Q33946). Stačí přidat P19/P27 do dekoračního dotazu a přegenerovat z cache, bez nových dotazů na modely.

**Rozhodnutí:** „Slovak" se uznává vždy, bez podmínky na místo narození (jednodušší, do roku 1993 jeden stát). V `build-data` a `top500llm` je regex `czech|česk|bohemia|slovak|slovensk`, v `llmfight` se česká a slovenská národnost zastupují navzájem. Přegenerováno z cache, 0 nových dotazů. Koeficient stoupl 10 lidem: Chovanec 5 → 8, Bielik 3 → 5 (dva modely si ho pletou se střihačem a hercem, jeden ho nezná), Kováč 8 → 10, dalších 7 lidí o bod. Body navíc tak dostalo i 8 lidí, které jeden nebo dva modely označily za Slováky většinou zjevně omylem (Ujfaluši, Kováč, Gudas, Ajvaz, Vrba a další). To je cena za jednoduchost.
