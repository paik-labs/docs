<img src="../assets/lina.svg" alt="LINA" width="64" height="64">

# LINA — procesy v Confluence, které předávají práci do Jiry

V LINĚ jednou nakreslíte procesní šablonu — kroky, kdo rozhoduje, které tickety v Jiře cestou vzniknou a na co každý krok čeká — a spustíte ji na libovolné stránce v Confluence.

Příklad — specifikace. Schvalovatel v Confluence specifikaci schválí. LINA založí v Jiře implementační ticket s odkazem na stránku. Stránka ukazuje, že na ten ticket čeká. Když ho řešitel uzavře, stránka se posune do *Delivered*, jakmile se to LINA od Jiry dozví.

<picture><source media="(max-width: 600px)" srcset="../assets/handoff-narrow-cs.svg"><img src="../assets/handoff-cs.svg" alt="Confluence: Draft, Approve?, Implementation, Delivered. Schválení založí implementační ticket v Jiře; když je hotový, stránka se posune do Delivered." width="100%" style="width:100%;height:auto"></picture>

| V šabloně nastavíte | Při běhu uvidíte |
|---|---|
| *Approve* → založit implementační ticket v projektu Jiry | ticket v Jiře s odkazem zpět na specifikaci |
| počkat, až bude povinný ticket hotový | na stránce: který ticket drží krok *Implementation* |
| pak přejít do *Delivered* | řešitel dokončí práci v Jiře; stránka se posune |

[Ukázka se specifikací](examples.md#specification-to-jira-work) · [První běh za deset minut](getting-started.md) · [Navrhnout vlastní šablonu](design-a-template.md)

Šablony umějí i čekat na rozhodnutí člověka, větvit se a čekat na termíny — směrnice třeba rok po schválení dostane revizní ticket. Šablony bez Jiry běží jen v Confluence.

Tohle je česká verze dokumentace. Snímky obrazovky jsou z anglické verze aplikace; LINA mluví jazykem, který má každý uživatel nastavený v profilu Atlassianu (kromě textů, které píše sama — viz níž).

## Co hledáte

| Chci… | Čtěte |
|---|---|
| za deset minut vidět, co LINA umí, bez nastavování | [Začínáme](getting-started.md) |
| rozumět pojmům: šablona, běh, Podmínka, rozcestí, brána, stav | [Jak LINA funguje](concepts.md) |
| nakreslit vlastní proces | [Návrh šablony procesu](design-a-template.md) |
| aby nové stránky dostávaly proces samy | [Automatické spuštění procesu](start-automatically.md) |
| spustit proces na stránce, vidět, na co čeká, posunout ho | [Práce s procesem na stránce](work-on-a-page.md) |
| nechat dokument čekat na datum, po roce propadnout, připomínat lidem | [Termíny a připomínky](due-dates.md) |
| dát dokumentům stavy jako *Koncept*, *Schváleno*, *Vyřazeno* | [Stavy dokumentu](document-states.md) |
| vidět, které dokumenty v prostoru jsou po termínu, uvízlé nebo čekají | [Přehled prostoru](space-overview.md) |
| posunout dokument, i když jeho ticket není hotový | [Přesto pokračovat](work-on-a-page.md#přesto-pokračovat) |
| rozhodnout, kdy je ticket v Jiře hotový a kdo smí přesto pokračovat | [Nastavení prostoru](space-settings.md) |
| z ticketu v Jiře poznat, ke kterému dokumentu patří | [LINA v Jiře](jira.md) |
| dát na stránku historii procesu nebo seznam dokumentů se stavem | [Makra](macros.md) |
| najít všechny schválené nebo už neplatné dokumenty | [Hledání dokumentů podle stavu](find-documents-by-state.md) |
| číst stav stránky ze skriptu nebo reportu | [Čtení stavu stránky (API)](read-api.md) |
| nastavit servisní účty, šablony v prostorech, uchovávání dat | [Konfigurace aplikace](app-configuration.md) |
| vědět, jak se LINA licencuje a kdo smí co | [Licence a oprávnění](permissions.md) |
| vědět, co se stane při kopii, přesunu nebo smazání stránky | [Kopírování, přesun a mazání stránek](pages-copy-move-delete.md) |
| začít od hotového procesu (schvalování, korektura, specifikace → Jira, záznam rozhodnutí) | [Ukázkové šablony](examples.md#hotové-ukázkové-šablony) |
| postavit běžný proces krok za krokem | [Příklady](examples.md#nakreslete-si-to-sami) |
| rozumět hlášce, kterou LINA ukáže | [Řešení potíží](troubleshooting.md) a [Kontroly při publikaci](reference/publish-checks.md) |

## Kde se LINA objevuje

| Kde | Co tam děláte | Kdo |
|---|---|---|
| Odznak **LINA** vedle názvu stránky | spustit proces, vidět, na co čeká, posunout ho, historie | každý, kdo stránku vidí |
| Postranní panel prostoru → *Space apps* → LINA | [přehled](space-overview.md) procesů v prostoru | každý v prostoru |
| *Space settings* → *Integrations* → LINA | [nastavení prostoru](space-settings.md) a šablony prostoru | admini prostoru |
| *Confluence administration* → *Apps* → LINA | [šablony](design-a-template.md), [konfigurace](app-configuration.md), [Začínáme](getting-started.md) | admini Confluence |
| Panel *Source document* na ticketu v Jiře | [ke kterému dokumentu ticket patří](jira.md) | každý, kdo ticket vidí |

LINA umí anglicky a česky — podle jazyka v profilu Atlassianu každého uživatele; s jiným jazykem je anglicky. Co LINA píše sama, zůstává anglicky: její komentáře na stránkách a ticketech a hlášky o selhaných akcích v panelu a v historii. Texty ticketů a e-mailů jsou takové, jak je napsal autor šablony.
