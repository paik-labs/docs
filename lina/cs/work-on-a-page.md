# Práce s procesem na stránce

Všechno se děje v odznaku **LINA** vedle názvu stránky. Kliknutím na něj otevřete panel.

![Odznak LINA vedle názvu stránky](../assets/screens/page-badge.png)

Odznak ukazuje, kde dokument je:

| Odznak | Význam |
|---|---|
| *LINA* | na stránce neběží žádný proces |
| *LINA · Kontrola* | běží proces a je u figury *Kontrola* |
| *LINA · Schváleno* | žádný proces neběží; stav dokumentu je *Schváleno* |
| *LINA · V kontrole · Kontrola* | stav *V kontrole*, proces u *Kontroly* |

## Spuštění procesu

1. Klikněte na odznak.
2. V poli **Proces ke spuštění** vyberte šablonu. 🌐 označuje šablonu pro všechny prostory, 🗂️ šablonu tohoto prostoru. Váš prostor může mít jednu předvybranou.
3. Pokud proces potřebuje termíny už při spuštění, zadejte je.
4. Klikněte na **Spustit**.

Proces vstoupí do první figury; akce na první čáře proběhnou hned (například vznikne ticket).

Vidíte jen šablony, které na této stránce smíte spustit. Pokud je seznam prázdný: *Na tuto stránku se nevztahuje žádná šablona, kterou smíte spustit.* — šablony patří jiným prostorům, startují jen pravidlem, nebo je smí spustit jen někdo. Zeptejte se vlastníka šablony.

## Na co dokument čeká

![Stránka čeká na ticket ke kontrole](../assets/screens/page-waiting.png)

Když je proces u Podmínky nebo Konce, které čekají, panel ukazuje:

- každý ticket založený cestou, s jeho stavem v Jiře a odkazem; tickety, které nejsou povinné, jsou označené *(nepovinný)*;
- kolik povinných ticketů je ještě otevřených, například *Nejde pokračovat: 1 z 2 povinných ticketů není hotových.*;
- termín, pokud se na něj čeká;
- *LINA to ověří, když se ticket v Jiře změní, když někdo otevře tento panel, a po uplynutí termínu při denní kontrole. Ticket je hotový, a dokument přesto čeká? Klikněte na Zkontrolovat znovu.* — když není potřeba nic kliknout.

LINA proces posune, když jí Jira dá vědět o změně ticketu, nebo když někdo otevře tento panel. Když LINA zkusila přečíst povinný ticket a nešlo to, denní kontrola se týden dívá znovu. Dokud LINA projekt nevidí, Jira jí nedá vědět nic — ticket zavřený v té době LINA zachytí, až někdo otevře tento panel. Kliknutím na **Zkontrolovat znovu** se podíváte hned.

Pokud ticket nejde přečíst — *V Jiře nenalezen, nebo ho LINA nesmí vidět.* — dokument čeká. Stává se to, když byl ticket smazán nebo přesunut do projektu, kam LINA nemá přístup. Viz [Řešení potíží](troubleshooting.md).

## Pokračovat

Pokud figura čeká na **Člověk potvrdí (klikne Pokračovat)**, klikněte na **Pokračovat**, jakmile platí všechno ostatní. Pokud všechno neplatí, LINA seznam obnoví a řekne, co chybí.

## Výběr, jak pokračovat

![Ruční rozcestí: Schválit nebo Zamítnout](../assets/screens/page-fork.png)

U ručního rozcestí panel ukáže **Vyberte, jak pokračovat** s tlačítkem pro každou větev, například *Schválit* a *Zamítnout*. Některé větve vyžadují komentář: napište ho a potvrďte. Komentář jde do historie.

## Zadání nebo změna termínu

Pokud figura čeká na termín, který musí někdo zadat, panel napíše *Čeká, až někdo zadá termín.* Klikněte na **Zadat termín**, vyberte datum a **Uložit datum**. Později můžete **Změnit termín**. Tickety založené cestou, které termín přebírají, dostanou nové datum i v Jiře. Viz [Termíny a připomínky](due-dates.md).

## Přesto pokračovat

Někdy práci nejde dokončit — odpovědný člověk odešel, ticket už není potřeba. Lidé povolení v [nastavení prostoru](space-settings.md#kdo-smí-přesto-pokračovat) (výchozí jsou admini prostoru) vidí **Přesto pokračovat…**:

1. Klikněte na **Přesto pokračovat…**.
2. Napište proč — je to povinné.
3. Klikněte na **Přesto pokračovat**.

Historie zaznamená vaše jméno a důvod. Otevřené tickety v Jiře zůstanou, jak jsou.

Když přesto pokračujete na Konci podprocesu, tickety, na které ještě čekal, už hlavní proces znovu nedrží.

Když nastavení prostoru povoluje *skupinu*, vidí **Přesto pokračovat…** každý — členství LINA ověří až po kliknutí a řekne, pokud nesmíte.

Pod zavřenou bránou panel řekne, kdo smí v tomto prostoru přesto pokračovat, například *Dřív, než tohle platí, smí pokračovat jen admini prostoru.*

### Vyřazení ticketu z brány

Povinný ticket, který Jira nezaložila, který LINA i po dlouhé době pořád zakládá, nebo který Jira už nenajde, by držel zavřené všechny další brány procesu. Stejní lidé u takového ticketu vidí **Vyřadit z brány…**:

1. Klikněte na **Vyřadit z brány…**.
2. Napište, proč má dokument na ticket přestat čekat — je to povinné.
3. Klikněte na **Vyřadit z brány**.

Dokument přestane čekat jen na tento ticket; ostatní tickety se počítají dál. Když už nic jiného nechybí, proces se posune sám. Historie zaznamená vaše jméno a důvod. Ticket přesunutý do jiného projektu mrtvý není: LINA ho najde pod novým klíčem.

### Opětovné založení ticketu

U povinného ticketu, který Jira nezaložila — nebo jehož zakládání se přerušilo před čtvrthodinou a víc — vidí lidé, kteří smějí proces ukončit, tlačítko **Založit znovu**.

LINA se nejdřív podívá do Jiry, jestli tam není ticket, který založila právě tato akce při této návštěvě figury (každý ticket od LINY takovou značku nese). Pokud ho Jira založila a ztratila se jen její odpověď, LINA ten ticket připojí a nic nezakládá. Teprve když žádný není, založí ticket ještě jednou, pod účtem procesu. Historie řekne, co z toho se stalo, i s vaším jménem.

- Pokud Jira první pokus odmítla (a řekla proč), LINA ticket založí hned. Pokud Jira jasně neodpověděla — byla přetížená, nedostupná, nebo se zakládání přerušilo — možná ticket přece jen založila: LINA ho pak hledá až 15 minut po pokusu a požádá vás, ať to zkusíte potom.
- Má-li Jira takových ticketů víc, LINA nepozná, který se počítá: vyřaďte záznam z brány, nebo přesto pokračujte.
- Tickety procesů spuštěných před touto funkcí značku nemají: ty jde jen vyřadit z brány.
- Ve výjimečném případě může přesto vzniknout druhý ticket: když ho Jira při prvním pokusu založila, ale ani po čtvrthodině ho hledání nevrací. Najdete-li dva, nadbytečný v Jiře uzavřete — nebo místo **Založit znovu** záznam vyřaďte z brány a ticket založte ručně.

## Předčasné ukončení procesu

1. Klikněte na **Ukončit proces…**.
2. Napište proč — je to povinné.
3. Pokud má šablona stavy dokumentu, vyberte **Stav dokumentu po ukončení**: nechat aktuální, nastavit jiný, nebo bez stavu.
4. Klikněte na **Ukončit proces**.

LINA ke každému otevřenému ticketu běhu přidá komentář, že proces skončil, a historie každý takový ticket jmenuje. Samotné tickety se nezavírají.

Kdo smí proces ukončit, určuje šablona. Pokud vy ne: *Šablona tohoto procesu dovoluje ukončit ho jen některým lidem.*

Chcete-li na stránce jiný proces, ukončete běžící a spusťte nový. Běžící proces vyměnit nejde.

## Historie

![Historie procesu na stránce](../assets/screens/page-history.png)

Klikněte na **Ukázat historii**. Nejnovější záznamy jsou nahoře; **Další** načte starší. Každý záznam říká, kdo co kdy udělal — například *spustil proces*, *založil ticket DOC-12 (jako aplikace)*, *přesto pokračoval z Kontroly: autor odešel z firmy*. Klíče ticketů vedou do Jiry, e-mailové záznamy na komentář na stránce.

Zaškrtněte **Ukázat každý krok (průchody čarami, dosažení konce)** a uvidíte každou čáru, kudy proces šel.

Historie zůstává i po skončení procesu a po přesunu stránky do koše.

## Průběh procesu

**Zobrazit průběh procesu** ukáže nákres šablony, podle které běh jde, se zvýrazněnou aktuální figurou (zelená, když normálně čeká, červená, když proces uvízl). Po skončení běhu ukáže **Zobrazit průběh posledního běhu**, kde skončil. Přibližujte a posouvejte, jak potřebujete; nic se tu změnit nedá.

## Když proces uvízne

*Proces uvízl: nehodí se žádná čára.* znamená, že automatické rozcestí nenašlo čáru pro aktuální stav dokumentu. Obraťte se na vlastníka šablony — šablona potřebuje čáru pro tento stav nebo čáru *jinak*. [Přehled prostoru](space-overview.md) vypisuje uvízlé dokumenty v **Uvízlé**.

## Po skončení procesu

Odznak si ponechá stav dokumentu, pokud nějaký je. Panel napíše *Poslední proces (…) je dokončený.* nebo *Poslední proces (…) byl ukončen: důvod* a nabídne spustit proces znovu.
