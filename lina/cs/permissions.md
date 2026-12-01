# Licence a oprávnění

LINA se řídí oprávněními Confluence a Jiry. Nikdy neukáže stránku někomu, kdo by ji v Confluence nemohl otevřít.

## Licence

- *Jedna licence na celý site.* LINA se licencuje pro všechny uživatele vašeho siteu, jako ostatní aplikace z Marketplace — žádný zvláštní seznam uživatelů LINA se nevede. Cenu najdete v nabídce LINA na Atlassian Marketplace.
- *Platíte přes Atlassian*, se svým předplatným Atlassianu, stejně jako ostatní aplikace — měsíčně, nebo ročně, stejně jako Confluence.
- *Kdo pracuje jen v Jiře, od LINA nic nepotřebuje.* Na ticketech pracuje v Jiře; když dokončí povinný ticket, dokument se posune.
- *Licence nerozhoduje, kdo smí co.* Pokrytý je každý; co kdo v LINA smí, určují [role](#role) níž.
- *Bez platné licence* LINA nic nedělá a její obrazovky to řeknou: **LINA na tomto siteu nemá platnou licenci, takže teď nic nedělá. Požádejte admina siteu, ať ji obnoví ve Správě aplikací.**

## Role

Kde LINA chce vybrat lidi, můžete vybrat i skupiny — role tak může kopírovat skupinu Confluence, kterou už udržujete.

| Role | Kdo | Co v LINA dělá | Kde se nastavuje |
|---|---|---|---|
| Admin Confluence | admini Confluence | globální šablony, **Povolené servisní účty**, konfigurace aplikace | Confluence |
| Admin prostoru | admini prostoru | nastavení prostoru, šablony prostoru (pokud jsou dovolené), spustit a ukončit kterýkoli proces v prostoru, ve výchozím stavu i přesto pokračovat | Confluence |
| Spouští a ukončuje proces | lidé a skupiny, které jmenuje šablona, nebo každý, kdo stránku vidí či smí upravit | spustit proces na stránce, předčasně ho ukončit | šablona: **Kdo smí tento proces spustit a ukončit** |
| Přesto pokračuje | lidé a skupiny, které jmenuje prostor; ve výchozím stavu admini prostoru | posunout dokument, i když tickety nebo termín ještě nejsou splněné | nastavení prostoru: **Kdo smí přesto pokračovat** |
| Servisní účet | účet ze seznamu povolených | LINA pod ním zakládá tickety šablony | konfigurace aplikace: **Povolené servisní účty**, pak šablona |
| Kdokoli, kdo stránku vidí | čtenáři stránky | vidí stav, na co krok čeká, a historii; vybírá větev, potvrzuje krok, zadává termín | oprávnění stránky v Confluence |
| Řešitel ticketu | kdo na ticketu pracuje v Jiře | pracuje jen v Jiře; dokončením povinného ticketu posune dokument | Jira |

## Kdo smí co

| Akce | Kdo |
|---|---|
| Navrhovat globální šablony, seznam povolených servisních účtů, konfigurace aplikace | admini Confluence |
| Zvolit servisní účet šablony | globální šablony: admini Confluence; šablony prostoru: i admini prostoru — jen ze seznamu povolených |
| Navrhovat šablony pro prostor | admini prostoru, pokud to [konfigurace aplikace](app-configuration.md#šablony-v-prostorech) dovoluje |
| Nastavení prostoru | admini prostoru |
| Vyzkoušet ukázku | admini Confluence kdekoli; admini prostoru ve svém prostoru (ne v osobním prostoru — tam jen admin Confluence) |
| Spustit proces na stránce | podle šablony: kdokoli, kdo stránku vidí, kdokoli, kdo ji smí upravit, nebo jen vybraní lidé a skupiny. Admini prostoru vždy. |
| Předčasně ukončit proces | podle šablony (pravidlo platné ve chvíli, kdy běh začal). Admini prostoru vždy. |
| Vybrat větev, kliknout na **Pokračovat**, zadat termín | kdokoli, kdo stránku vidí |
| **Přesto pokračovat** | podle [nastavení prostoru](space-settings.md#kdo-smí-přesto-pokračovat); výchozí jsou admini prostoru |
| Vidět historii | kdokoli, kdo stránku vidí |
| Vidět přehled prostoru | každý v prostoru; stránky, které nemůže otevřít, se mu nevypíšou |
| Vidět panel v Jiře | kdokoli, kdo vidí ticket; stránka se jmenuje jen tomu, kdo ji smí otevřít |

## Tickety a přístup do Jiry

- Tickety se zakládají pod servisním účtem šablony, nebo pod LINA.
- Při publikaci šablony — i při změně jejího servisního účtu — LINA ověří, že účet, pod kterým se tickety zakládají — i vy jako autor — je smí ve zvoleném projektu zakládat, a jmenovitě vypíše, co chybí.
- Založení nestačí: LINA ke každému ticketu přidá odkaz na stránku (oprávnění Jiry *Link Issues*) a dá mu termín, když ho má jeho figura (*Schedule Issues*; termín, který někdo zadá až při příchodu, se doplní dodatečně, takže i *Edit Issues*). Publikace ověří i tato oprávnění, pro účet i pro vás, a jmenovitě vypíše, která v jakém projektu chybí.
- Za běhu chybějící přístup nikdy není potichu: povinný ticket, který nevznikl, krok podrží; nepovinný se ukáže v panelu a v historii a krok pokračuje.
- Pravidlo startu se ověří při publikaci: jeho prostor musí být v rozsahu šablony a LINA musí vidět prostor i nadřazenou stránku.
- Stav ticketů LINA čte pod servisním účtem (nebo pod LINA) — kdo vidí stránku, vidí u každého ticketu klíč a stav, i bez přístupu do toho projektu v Jiře. Text ticketu se ukazuje, jak ho nastavila šablona, nikdy to, co do ticketu později někdo napsal.

## Stránky s omezením

LINA pracuje jako uživatel s vlastním účtem. *Stránka s omezením zobrazení je pro LINA neviditelná*, dokud aplikaci někdo nedá přístup — stejně jako pro kteréhokoli jiného člověka. Na takové stránce LINA neukáže odznak, nespustí proces a nedostává události (takže pravidlo startu se nespustí). Start to řekne: *LINA tuto stránku nevidí — má omezení, ve kterých LINA chybí. Přidejte LINA (aplikaci) do omezení stránky a pak proces spusťte.*

Takhle Confluence chrání omezený obsah, není to chyba. Pokud LINA na stránkách s omezením potřebujete, přidejte aplikaci do omezení stránky.

Jakmile LINA stránku s omezením vidí, texty jejích akcí mohou nést název stránky: `{page}` v souhrnu nebo popisu ticketu se dostane do Jiry, kde ho přečte každý, kdo vidí ten projekt — i lidé, kteří stránku otevřít nesmějí. Odkaz na stránku název neukazuje. Jsou-li názvy stránek důvěrné, `{page}` do textů ticketů nedávejte, nebo tickety zakládejte v projektu, který vidí jen ti správní.
