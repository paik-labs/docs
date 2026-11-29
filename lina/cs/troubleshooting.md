# Řešení potíží

Hlášky, které blokují publikaci šablony, jsou vypsané v [Kontrolách při publikaci](reference/publish-checks.md).

## Na stránce

### Šablona, kterou chci, v seznamu není.
*Na tuto stránku se nevztahuje žádná šablona, kterou smíte spustit.* Zkontrolujte v návrháři: šablona je publikovaná; její **Rozsah** zahrnuje tento prostor; **Kdo smí tento proces spustit a ukončit** zahrnuje vás; a pokud startuje **Při události stránky**, je zaškrtnuté **Dovolit i ruční spuštění**.

### Dokument se neposune, i když je ticket hotový.
Klikněte na **Zkontrolovat znovu**. O zavřeném ticketu se LINA dozví od Jiry a Jira jí dává vědět, jen dokud LINA projekt ticketu vidí: pokud LINA při zavření ticketu přístup neměla, nic k ní nedorazilo — vraťte přístup a klikněte na **Zkontrolovat znovu**. Pokud je ticket ve stavu, který Jira řadí do kategorie *In Progress* (například „In review“), za hotový se nepočítá — požádejte admina prostoru, ať [tu kategorii zaškrtne](space-settings.md#kdy-je-ticket-hotový), nebo ticket přesuňte do stavu kategorie *Done*.

### V Jiře nenalezen, nebo ho LINA nesmí vidět.
Ticket byl smazán, nebo se změnila oprávnění projektu. (Ticket přesunutý do jiného projektu se najde pod novým klíčem.) Dokument čeká. Když LINA zkusila přečíst povinný ticket a nešlo to, denní kontrola se týden dívá znovu — vrátí-li se během toho týdne přístup a ticket je hotový, dokument se posune, aniž by kdo stránku otevřel. Po tom týdnu, nebo když stránku během výpadku přístupu nikdo neotevřel, otevřete po návratu přístupu panel nebo klikněte na **Zkontrolovat znovu**. Vraťte ticketu přístup, [vyřaďte ho z brány](work-on-a-page.md#vyřazení-ticketu-z-brány), nebo [přesto pokračujte](work-on-a-page.md#přesto-pokračovat).

### Nepodařilo se ho přečíst z Jiry
Jira odpověděla, ale tento ticket tentokrát vrátit nedokázala — nebo neodpověděla vůbec. Ticket, který není povinný, dokument nikdy nedrží. U povinného dokument čeká a LINA se týden při denní kontrole dívá znovu: půjde-li během toho týdne ticket přečíst a bude hotový, dokument se posune, aniž by kdo stránku otevřel; potom klikněte na **Zkontrolovat znovu**. Pokud hláška zůstává několik dní, zkontrolujte oprávnění LINA v projektu.

### Jira tento ticket nezaložila
Krok proběhl, ale ticket nevznikl — hláška řekne proč (obvykle oprávnění nebo povinné pole). Brána zůstane kvůli chybějícímu povinnému ticketu zavřená. Odstraňte příčinu (nebo opravte šablonu) a klikněte na [Založit znovu](work-on-a-page.md#opětovné-založení-ticketu), nebo [vyřaďte ticket z brány](work-on-a-page.md#vyřazení-ticketu-z-brány) nebo [přesto pokračujte](work-on-a-page.md#přesto-pokračovat), nebo proces ukončete a spusťte znovu.

### Jira byla přetížená nebo neodpověděla, takže tento ticket nevznikl
Jira byla v tu chvíli přetížená nebo nedostupná; se šablonou je všechno v pořádku. LINA to sama znovu nezkouší. Klikněte na [Založit znovu](work-on-a-page.md#opětovné-založení-ticketu) — LINA nejdřív ověří, jestli ticket Jira přece jen nezaložila — nebo [chybějící vyřaďte z brány](work-on-a-page.md#vyřazení-ticketu-z-brány), nebo proces ukončete a spusťte znovu.

### LINA tento ticket v Jiře ještě zakládá.
Krok proběhl a LINA právě zakládá povinný ticket. Brána na něj čeká, takže se dokument neposune dřív, než ticket existuje. Za chvíli klikněte na **Zkontrolovat znovu**. Když hláška zůstane, zakládání se přerušilo (třeba proto, že Jira odpovídala velmi pomalu): po čtvrthodině klikněte na [Založit znovu](work-on-a-page.md#opětovné-založení-ticketu) — LINA ticket najde, pokud ho Jira založila, a jinak ho založí — nebo [ho vyřaďte z brány](work-on-a-page.md#vyřazení-ticketu-z-brány), nebo proces ukončete a spusťte znovu.

### Uložená data procesu této stránky už nejde přečíst
Uložila je starší verze LINA ve tvaru, který současná nepřečte. Proces nemůže pokračovat. Kdo smí v prostoru [přesto pokračovat](work-on-a-page.md#přesto-pokračovat), ho může s důvodem ukončit; pak jde spustit nový proces. Historie stránky zůstane.

### Confluence je teď přetížená, takže LINA nemohla ověřit vaše oprávnění.
Confluence odpověděla „příliš mnoho požadavků“, nebo neodpověděla. Nic se nestalo; zkuste to za minutu znovu.

### LINA na tomto siteu nemá platnou licenci, takže teď nic nedělá.
Předplatné skončilo nebo nebylo obnoveno. Procesy se neposouvají a nic nového nezačne, dokud admin siteu LINA neobnoví ve *Správě aplikací*. Bez licence nejde otevřít ani historie procesů; dokud je LINA nainstalovaná, nic se nemaže.

Odinstalace LINA smaže její data: nová instalace začíná prázdná (procesy i jejich historie jsou pryč; původní data umí Atlassian navázat zpět jen přes svou podporu, do 21 dní). Odznaky, které na stránkách zůstaly, zmizí, jakmile je někdo poprvé otevře.

### Mezitím proces posunul někdo jiný.
Někdo jiný klikl ve stejnou chvíli. Panel se obnovil; podívejte se a zkuste to znovu.

### LINA teď krok nemohla uložit, takže se nic nezměnilo.
Úložiště Forge zápis v tu chvíli nepřijalo. Nic se nestalo — žádný ticket, žádný e-mail, žádný nový stav. Zkuste to za minutu znovu; prošlý termín převezme znovu příští denní kontrola.

### Proces uvízl: nehodí se žádná čára.
Automatické rozcestí nemá čáru pro aktuální stav. Požádejte vlastníka šablony, ať ji doplní, nebo přidá *Větev „jinak“*.

### Dřív, než tohle platí, pokračovat nesmíte.
Nepatříte mezi lidi, kterým [nastavení prostoru](space-settings.md#kdo-smí-přesto-pokračovat) dovoluje přesto pokračovat.

### Odznak na stránce s omezením ukazuje jen „LINA“.
LINA stránky s omezením nevidí. Viz [Oprávnění](permissions.md#stránky-s-omezením).

## V návrháři

### Mezitím šablonu uložil někdo jiný.
Před uložením šablonu znovu načtěte, jinak byste jeho změny přepsali.

### Servisní účet smí nastavit nebo změnit jen administrátor Confluence.
Požádejte admina Confluence, ať ho nastaví, nebo nechte **Servisní účet** prázdný — tickety pak zakládá LINA.

### Tento podproces nejde smazat, dokud ho používá jiná šablona.
Nejdřív ho odeberte ze šablon, které ho používají. Návrhář je vyjmenuje.

### Neznámý uživatel
Confluence pro člověka vybraného v šabloně nevrátil jméno — obvykle jde o smazaný nebo deaktivovaný účet. Člověka odeberte (×) a vyberte někoho jiného. Po najetí myší na jméno uvidíte ID účtu.

### Formulář ticketu ukazuje málo projektů nebo polí.
Formulář čte Jiru s právy servisního účtu šablony (po **Uložit**), nebo s právy LINA, když šablona žádný nemá. Projekty, kde účet nesmí zakládat issues, se nenabízejí.

## Nastavení prostoru

### LINA nemohla načíst nastavení tohoto prostoru.
Nastavení prostoru se otevře jen adminům toho prostoru.

### Osobní prostory nemají nastavení LINA.
Platí tam výchozí hodnoty: tickety se počítají jako hotové v kategorii *Done*, přesto pokračovat smí admini prostoru.

## Začínáme

### V tomto projektu Jiry sami nemůžete zakládat tickety
Ukázka zakládá ticket jen v projektu, kde smíte zakládat issues. Vyberte jiný projekt, nebo zaškrtněte **Bez Jiry — ukázka bez ticketu**.
