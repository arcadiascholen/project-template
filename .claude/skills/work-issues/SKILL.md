---
name: work-issues
description: Werkt een reeks GitHub-issues af, van nieuwe branch tot samenvoegen in de app. Per issue werkt een aparte agent, met een inspanning die per issue gekozen wordt. Issues die los van elkaar staan, lopen tegelijk in aparte werkmappen als het project dat toelaat. Gebruik dit als de gebruiker /work-issues uitvoert, met issuenummers of een algemene opdracht zoals "kies 10 issues waar je nu mee verder kan".
argument-hint: "[issuenummers of een opdracht]"
disable-model-invocation: true
---

# Een reeks issues afwerken

De gebruiker kijkt hier niet actief naar: de bedoeling is dat dit zonder tussenkomst loopt tot het klaar is, of tot er iets is dat de gebruiker moet beslissen. Praat in de taal van de gebruiker, kort en zonder jargon.

Opdracht van de gebruiker: $ARGUMENTS

**Volg strikt `.claude/rules/commandos.md`: één eenvoudig commando per keer.** Elk langer commando legt de hele reeks stil tot de gebruiker toestemming geeft, en die kijkt hier niet naar.

## Waarom een agent per issue

Zonder uitbesteding wordt alles één lang gesprek, en dan zit de gebruiker snel aan de limiet van het abonnement. Daarom:

- Jij houdt alleen de lijst met issues bij, het plan, en één regel resultaat per issue.
- Je leest zelf geen code of testuitvoer van de issues. Dat doen de agents.
- Elk issue gaat naar een nieuwe agent, met de inspanning die jij voor dat issue kiest.

## Na elkaar of tegelijk

Standaard werken de agents **na elkaar**, in de gewone projectmap en op dezelfde branch.

Tegelijk werken mag alleen als `CLAUDE.md` op de hoofdbranch een sectie `## Parallel werken` heeft met `Maximaal tegelijk:` groter dan 1 (vorm: zie onderaan). Waarom die drempel: agents die tegelijk werken, krijgen elk een eigen kopie van de projectmap, een **werkmap**. Toch kunnen ze elkaar nog storen, bijvoorbeeld als de tests van allebei dezelfde poort willen gebruiken. In die sectie staat dat het project daarvoor gezorgd heeft. Zegt de gebruiker "na elkaar" of "niet tegelijk", werk dan na elkaar.

Bij tegelijk werken verdeel je de issues over **banen**. Een baan is een groep issues die na elkaar gebeuren. De banen lopen tegelijk.

- Issues die van elkaar afhangen, of over hetzelfde deel van de app gaan, horen in dezelfde baan, in de juiste volgorde.
- Issues die duidelijk over iets anders gaan, mogen in een andere baan.
- **Twijfel je, zet ze dan in dezelfde baan.** Een verkeerde gok "los van elkaar" kost een conflict en dubbel werk. Een verkeerde gok "samen" kost alleen wat tijd.
- Nooit meer banen dan `Maximaal tegelijk`, en nooit meer dan 3.
- Verdeel moeilijke issues (`high`, `xhigh`) over de banen als dat kan, zodat niet één baan veel langer duurt. Samenhang gaat altijd voor: splits nooit issues die bij elkaar horen.

## Inspanning per issue

Geef elke agent de parameter `effort` van de Agent-tool mee. Deze skill is de uitdrukkelijke opdracht om dat te doen: laat het nooit weg.

Kies de inspanning **per issue**, op basis van titel, labels en tekst van het issue. Lees er geen code voor. De vraag is: **hoeveel nadenken is nodig om de juiste wijziging te vinden?** Niet: hoeveel moet er getypt worden.

| Inspanning | Wanneer |
|---|---|
| `low` | Alles staat in het issue, zonder keuzes en zonder zoekwerk: een tekst, een instelling, een plek die het issue precies noemt. |
| `medium` | **Normaal voor een goed geschreven issue**: het zegt wat er moet veranderen en waar, of geeft een duidelijke beschrijving van de fout, en heeft duidelijke voorwaarden om klaar te zijn. Bijvoorbeeld een fout in één onderdeel, of een functie die een bestaand voorbeeld volgt. |
| `high` | **Het issue is onduidelijk**, of je twijfelt: geen oorzaak of plek, vage voorwaarden, open ontwerpkeuzes. Ook een duidelijk issue dat aan opgeslagen gegevens raakt, aan dingen die op elkaar wachten, of aan meerdere delen van de app. |
| `xhigh` | Moeilijk zoekwerk of grote gevolgen: timing, tests die soms falen, snelheid, de opbouw van de hele app. Ook elke tweede poging na een mislukte eerste. |

- `max` kies je nooit zelf, alleen als de gebruiker erom vraagt.
- Twijfel je tussen `medium` en `high`, kies dan `high`. Niemand leest de wijzigingen na voor ze samengevoegd worden. Een oppervlakkige oplossing die toevallig de tests haalt, valt niemand op.
- Issues van `/create-issues` zijn meestal goed geschreven, dus de meeste agents werken op `medium`. Komen bijna alle issues op `high` uit, zeg dan in je verslag dat de issues te vaag zijn.
- Vraagt de gebruiker één inspanning voor alles ("alles op high"), gebruik die dan, en geef ze nog steeds mee. Staat in `CLAUDE.md` een `Minimale inspanning:`, ga daar nooit onder.
- Hulpagents die alleen controles uitvoeren en geen code schrijven, werken op `medium`.

**Hoger zetten.** Een agent houdt de inspanning waarmee hij gestart is. Meer inspanning betekent een nieuwe agent.

- Geeft een agent `status: blocked` met `te klein ingeschat` in de notities, start dan één keer een nieuwe agent op `xhigh`, met de notities van de eerste erbij. Was de eerste al `xhigh`, dan blijft het issue blocked. Andere redenen voor blocked (onduidelijke opdracht, wacht op iets anders) hebben niets met inspanning te maken: probeer het dan niet opnieuw.
- Noem elke verhoging in je verslag, bijvoorbeeld `#12 low → xhigh (te klein ingeschat)`.

## Stap 1: controleren

1. `gh auth status` slaagt en `git remote -v` toont GitHub. Zo niet: help dit eerst oplossen.
2. Bepaal de hoofdbranch: `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.
3. Bekijk `git status --porcelain`:
   - **Alles is opgeslagen:** ga verder.
   - **Alleen `CLAUDE.md` en/of `PROJECT_OVERVIEW.md` zijn nieuw of gewijzigd:** dat is normaal na `/setup` en het bijwerken van `CLAUDE.md`. Sta je op de hoofdbranch, voer dan na elkaar `git add` met die bestanden, `git commit -m "Projectdocumenten bijwerken"` en `git push` uit.
   - **Er staat iets anders open:** stop. Toon de bestanden en vraag wat er moet gebeuren.
4. Kijk in `CLAUDE.md` of er een sectie `## Parallel werken` is, en onthoud wat erin staat. Ontbreekt ze, dan werk je na elkaar.

## Stap 2: bepalen welke issues, en het plan

- **Nummers gekregen:** gebruik die, in die volgorde. Bekijk ze één voor één met `gh issue view <N> --json number,title,state,labels,body`.
- **Algemene opdracht:** bekijk `gh issue list --state open --json number,title,labels,body`. Kies wat je nu kan doen, rekening houdend met de opdracht en met wat de issues zeggen over afhankelijkheden. Neem er nooit meer dan 10 in één keer.
- **Geen issues gevonden:** stop en stel `/create-issues` voor.

Controleer dat elk issue open is. Kies dan per issue de inspanning, en bij tegelijk werken de banen. Zeg in één regel wat je gaat doen, bijvoorbeeld:

- na elkaar: `Ik werk na elkaar aan #1 (medium), #2 (low) en #3 (high), en voeg ze daarna samen in één pull request.`
- tegelijk: `Baan a: #1 medium, #2 low (inlogscherm) | baan b: #3 high (export). Daarna voeg ik alles samen in één pull request.`

## Stap 3: een branch maken

```
git checkout <hoofdbranch>
```
```
git pull --ff-only
```
```
git rev-parse HEAD
```

Onthoud deze code: dat is het **startpunt**.

```
git checkout -b issues-<eerste>-<laatste>
```

Is er maar één issue: `issue-<N>`.

## Stap 4a: na elkaar

Start per issue een nieuwe agent van het type `general-purpose`, met `effort` op de gekozen inspanning, en deze opdracht. Wacht op het resultaat voor je de volgende start.

> Werk GitHub-issue #N uit met de skill /work-issue. Volg strikt `.claude/rules/commandos.md`: één eenvoudig commando per keer. Je wordt opgeroepen door /work-issues, **op de gezamenlijke branch**: de branch `<branch>` staat al klaar in de projectmap, bevat eventueel werk van vorige issues en daar bouw je op verder. Controleer met `git branch --show-current` dat je erop staat voor je commit. Maak geen nieuwe branch, push niet en maak geen pull request. Eindig met het RESULTAAT-blok uit de skill.
> Eerder in deze reeks: <één regel per vorig issue, als dat voor dit issue nuttig is>

Ga daarna naar stap 5.

## Stap 4b: tegelijk

Elke agent krijgt een eigen werkmap: start hem met de Agent-tool, type `general-purpose`, `effort` op de gekozen inspanning, en `isolation: "worktree"`. Elk issue krijgt een eigen branch `wi/issue-<N>`. Die start op:

- het **startpunt** uit stap 3, voor het eerste issue van een baan;
- de branch van het vorige gelukte issue in dezelfde baan, voor de volgende issues.

Opdracht voor de agent:

> Werk GitHub-issue #N uit met de skill /work-issue. Volg strikt `.claude/rules/commandos.md`: één eenvoudig commando per keer. Je wordt opgeroepen door /work-issues, **in een eigen werkmap**, terwijl andere agents tegelijk in andere werkmappen werken. De gewone projectmap is `<absoluut pad van de projectmap>`: werk daar nooit. Maak eerst je branch met `git switch -c wi/issue-<N> <startcode of branch>`. Voorbereiding van je werkmap: <de stappen uit `## Parallel werken`, of "geen">. Push niet en maak geen pull request. Eindig met het RESULTAAT-blok uit de skill.
> Eerder in deze reeks: <één regel per issue dat dit issue moet kennen, als dat nuttig is>

Start van elke baan het eerste issue tegelijk: meerdere Agent-oproepen in één bericht. Is een agent klaar, start dan meteen het volgende issue van die baan. Wacht daarvoor niet op de andere banen.

Bij `status: blocked` start het volgende issue van die baan op de branch van het laatste gelukte issue, of op het startpunt. Hangt het volgende issue af van het geblokkeerde, dan wordt dat ook `blocked`.

Zijn alle banen klaar, kijk dan of `git status --porcelain` in de gewone projectmap nog leeg is. Is dat niet zo, dan heeft een agent buiten zijn werkmap gewerkt. Zoek uit welke, en vertrouw het resultaat van dat issue niet: stop en leg het uit.

### Samenvoegen

Je staat in de gewone projectmap op de branch uit stap 3. Neem de commits van elke baan over, één commit per keer, in de volgorde van de baan. Toon eerst de commits van een baan:

```
git log --reverse --oneline <startpunt>..wi/issue-<laatste gelukte issue van de baan>
```

Neem daarna elke commit apart over:

```
git cherry-pick <commitcode>
```

**Conflict?** Breek die ene overname af met `git cherry-pick --abort`, en neem de rest van die baan niet meer over. De inschatting "los van elkaar" klopte niet. Werk die issues daarna opnieuw uit, na elkaar, op de gezamenlijke branch, zoals in stap 4a. Zeg erbij dat de vorige poging botste met #M. Los een conflict nooit zelf op.

Verwijder daarna de werkmappen, zodat de tests in de projectmap ze niet meenemen. Bekijk ze met `git worktree list`, en verwijder elke werkmap onder `.claude/worktrees/` apart. De branches `wi/issue-<N>` blijven nog bestaan:

```
git worktree remove <pad>
```

Weigert git dat, stop dan en meld welke werkmap nog open werk bevat.

### Alles samen testen

Elk issue is getest op het startpunt, maar nog niet samen met de andere banen. Start daarom een hulpagent (`general-purpose`, `effort` op `medium`, zonder eigen werkmap) met deze opdracht:

> Volg strikt `.claude/rules/commandos.md`. Je staat in de projectmap op de branch `<branch>`. Schrijf niets en commit niets. Voer alle controles uit zoals beschreven in stap 4 van `.claude/skills/work-issue/SKILL.md`: opmaak, linter, alle tests voor de werking, de tests met de echte app, en de build. Geef per controle één regel terug: geslaagd of mislukt, met aantallen. Mislukt er iets, zoek dan uit welke commit het veroorzaakte.

Mislukt er iets, los het dan op zoals in stap 7, vóór je pusht. Daarna ga je naar stap 5.

## Stap 5: pull request

Controleer met `git log <hoofdbranch>..HEAD --oneline` dat er commits zijn.

Zijn er geen: verwijder de branch, ga terug naar de hoofdbranch en spring naar stap 9.

Anders: push met `git push -u origin <branch>`, schrijf de beschrijving naar `.tmp/pr.md` met de schrijftool, en maak één pull request:

```
gh pr create --base <hoofdbranch> --title "<korte titel>" --body-file .tmp/pr.md
```

De beschrijving bevat per issue een regel over wat er veranderd is, de echte testresultaten (ook die van het samen testen), wat er niet gelukt is en waarom, en een regel `Closes #N` voor elk issue met `status: committed` dat in de branch zit. Pull requests vormen de geschiedenis van de beslissingen: later kan een AI hier terugvinden waarom iets zo gemaakt is.

## Stap 6: de controles opvolgen

Wacht tot de automatische controles (CI) klaar zijn. Geef dit commando een timeout van 10 minuten:

```
gh pr checks <pr> --watch --interval 30
```

- **Alle controles geslaagd:** ga naar stap 8.
- **Geen controles gemeld:** wacht een minuut en kijk nog eens. Heeft de repo geen `.github/workflows/`, dan zijn er geen controles. Ga dan naar stap 8, en zeg in je verslag dat alleen de lokale tests gelden.
- **Na 10 minuten geen vooruitgang:** kijk één keer na of er iets vastzit met `gh pr view <pr> --json mergeable,mergeStateStatus,statusCheckRollup`. Is er nog altijd geen uitsluitsel, stop dan. Zeg wat je ziet en vraag de gebruiker om over een paar minuten te zeggen dat je de pull request opnieuw moet nakijken. Merge niet.
- **Een controle faalt:** ga naar stap 7.

## Stap 7: als een controle faalt

1. Bekijk kort wat er misging: `gh pr checks <pr>` en `gh run view <run-id> --log-failed`. Hou de uitvoer beperkt.
2. Start een nieuwe agent (zonder eigen werkmap) om het op deze branch op te lossen, te committen en te pushen. Geef mee welke controle faalde, het relevante stuk van de foutmelding, en welk issue het waarschijnlijk veroorzaakte. Inspanning: die van dat issue, minstens `medium`. Bij de tweede poging altijd `xhigh`.
3. Ga terug naar stap 6. Dit mag maximaal twee keer.

Lukt het dan nog niet, stop dan. **Merge nooit een pull request met falende controles**, en voer geen ingewikkelde git-ingrepen uit om het probleem weg te werken. Leg in gewone taal uit wat er niet lukt en wat de gebruiker kan vragen.

## Stap 8: samenvoegen en opruimen

```
gh pr merge <pr> --merge
```

Verwijder de branch hier niet: dat doet de skill die nu volgt.

Gebruik daarna de skill `/cleanup` met deze branch. Je staat nu terug op de hoofdbranch, met de branch verwijderd en de issues gesloten.

Lukt de merge niet, omdat GitHub bijvoorbeeld een conflict of een goedkeuring meldt, stop dan en leg uit wat er aan de hand is.

**Na tegelijk werken** verwijder je ook elke branch `wi/issue-<N>` apart met `git branch -D wi/issue-<N>`. Dat mag hier met `-D`: de commits zitten nu in de hoofdbranch, alleen onder een andere code. Ruim niets op als je in een eerdere stap gestopt bent: dan kan het werk nog nodig zijn.

## Stap 9: verslag

Vertel kort in gewone taal:

- welke issues af zijn, en wat de gebruiker nu kan zien of doen
- wat er getest is, en wat de automatische controles zeiden
- welke issues niet gelukt zijn en waarom
- welke nieuwe issues er zijn aangemaakt
- de inspanning per issue, en elke verhoging
- bij tegelijk werken: welke banen er waren, en of er conflicten waren
- wat een goede volgende stap is, bijvoorbeeld het resultaat bekijken of de volgende issues aanpakken

Doe het resultaat nooit mooier voor dan het is.

## De sectie in CLAUDE.md

Deze sectie zet tegelijk werken aan. Alles behalve `Maximaal tegelijk` is optioneel. Voorbeeld:

```markdown
## Parallel werken

- Maximaal tegelijk: 2
- Voorbereiding per werkmap: `npm ci`; kopieer `.env.example` naar `.env`
- Tests storen elkaar niet: `playwright.config.ts` kiest per werkmap een vrije poort
- Minimale inspanning: medium
```

Zet `Maximaal tegelijk` alleen hoger dan 1 als de tests van twee werkmappen tegelijk kunnen lopen zonder elkaar te storen, bijvoorbeeld zonder een vaste poort.
