# Přehled prostoru

**Procesy v tomto prostoru** vypisuje dokumenty jednoho prostoru a kde jsou jejich procesy. Otevřete ho z postranního panelu prostoru: *Space apps* → LINA.

![Přehled procesů v prostoru](../assets/screens/space-overview.png)

## Pohledy

| Pohled | Ukazuje |
|---|---|
| **Běžící** | každý běžící proces |
| **Brzy termín** | běžící procesy s termínem v příštích 14 dnech, nejbližší první |
| **Po termínu** | procesy, jejichž aktuální figura je po termínu |
| **Bez termínu** | běžící procesy, jejichž aktuální figura termín nemá |
| **Uvízlé** | procesy, které nemohou samy pokračovat — stavu dokumentu neodpovídá žádná čára |
| **Dokončené** | procesy, které došly do Endu. Proces, který někdo předčasně ukončil nebo který skončil smazáním stránky, tu není — najdete ho v [historii](work-on-a-page.md#historie) stránky a **Dokumenty podle stavu:** dokument dál najdou podle jeho stavu |

V části **Dokumenty podle stavu:** vypíšete dokumenty skupiny **Rozpracované**, **Platné** nebo **Neplatné** — i ty, jejichž proces už skončil.

## Sloupce

- **Dokument** — odkaz na stránku.
- **Proces · figura** — název šablony a kde běh je.
- **Od** — kdy tam dorazil.
- **Termín** — termín aktuální figury; ty po termínu jsou označené.
- **Otevřené tickety** — tickety běhu, povinné i nepovinné, například *1 z 2 otevřeno*, s odkazy a stavem v Jiře; *Všech 2 hotovo*; nebo poznámka, když Jiru nešlo přečíst nebo se ticket nezaložil.
- **Poslední změna**

Seznam ukazuje 25 řádků; **Načíst další** ukáže další. S filtrem (například *Uvízlé*) nemusí část mít co ukázat — seznam to pak řekne a nabídne **Načíst další**, místo aby tvrdil, že není nic.

## Proč dokument čeká

1. Najděte dokument v **Běžící** nebo **Po termínu**.
2. **Otevřené tickety** řeknou, které tickety běhu jsou ještě otevřené; odkaz vás zavede do Jiry, kde uvidíte, komu jsou přiřazené. Ne každý otevřený ticket dokument drží: nepovinný ne a aktuální figura může čekat na něco jiného (termín, člověka).
3. Otevřete dokument a klikněte na jeho odznak: panel řekne, na co aktuální figura čeká — které povinné tickety, jaký termín — a ukáže [historii](work-on-a-page.md#historie).

## Co nevidíte

Dokumenty, které nesmíte otevřít, se nevypíšou. Přehled řekne kolik: *Běhy na stránkách, které nevidíte: 2.*

## Prázdný prostor

Když v prostoru zatím žádný proces neběží, admini prostoru tu uvidí nabídku vyzkoušet LINA na ukázkovém dokumentu — viz [Začínáme](getting-started.md#vyzkoušejte-to-na-ukázkovém-dokumentu).
