---
name: work-issues
description: Werkt een reeks GitHub-issues af, van nieuwe branch tot samenvoegen in de app. Per issue werkt een aparte agent, met een inspanning die per issue gekozen wordt. Issues die los van elkaar staan, lopen tegelijk in aparte werkmappen als het project dat toelaat. Gebruik dit als de gebruiker $work-issues uitvoert, met issuenummers of een algemene opdracht zoals "kies 10 issues waar je nu mee verder kan".
---

# Een reeks issues afwerken

De gebruiker kijkt hier niet actief naar: de bedoeling is dat dit zonder tussenkomst loopt tot het klaar is, of tot er iets is dat de gebruiker moet beslissen. Praat in de taal van de gebruiker, kort en zonder jargon.

Opdracht: gebruik de tekst en eventuele issuenummers uit het bericht waarmee de gebruiker deze skill oproept. Er is geen speciale argumentvariabele.

**Volg strikt `.agents/commandos.md`: één eenvoudig commando per keer.** Eenvoudige commando's maken de beoordeling van toestemmingen voorspelbaarder. Extra rechten blijven afhankelijk van de actieve Codex-instellingen.

## Waarom een agent per issue

Elke subagent heeft een eigen context. Zo blijven codeonderzoek en testuitvoer buiten het gesprek van de coördinator; alleen een compact resultaat gaat terug. Dat beperkt de groei van de hoofdcontext tijdens lange reeksen. Daarom:

- Jij houdt alleen de lijst met issues bij, het plan, en één regel resultaat per issue.
- Je leest zelf geen code of testuitvoer van de issues. Dat doen de agents.
- Elk issue gaat naar een nieuwe agent, met de inspanning die jij voor dat issue kiest.

## Na elkaar of tegelijk

Standaard werken de agents **na elkaar**, in de gewone projectmap en op dezelfde branch.

Tegelijk werken mag alleen als `AGENTS.md` op de hoofdbranch een sectie `## Parallel werken` heeft met `Maximaal tegelijk:` groter dan 1 (vorm: zie onderaan). Waarom die drempel: agents die tegelijk werken, krijgen elk een eigen kopie van de projectmap, een **werkmap**. Toch kunnen ze elkaar nog storen, bijvoorbeeld als de tests van allebei dezelfde poort willen gebruiken. In die sectie staat dat het project daarvoor gezorgd heeft. Zegt de gebruiker "na elkaar" of "niet tegelijk", werk dan na elkaar.

Bij tegelijk werken verdeel je de issues over **banen**. Een baan is een groep issues die na elkaar gebeuren. De banen lopen tegelijk.

- Issues die van elkaar afhangen, of over hetzelfde deel van de app gaan, horen in dezelfde baan, in de juiste volgorde.
- Issues die duidelijk over iets anders gaan, mogen in een andere baan.
- **Twijfel je, zet ze dan in dezelfde baan.** Een verkeerde gok "los van elkaar" kost een conflict en dubbel werk. Een verkeerde gok "samen" kost alleen wat tijd.
- Nooit meer banen dan `Maximaal tegelijk`, en nooit meer dan 3.
- Verdeel moeilijke issues (`high`, `xhigh`) over de banen als dat kan, zodat niet één baan veel langer duurt. Samenhang gaat altijd voor: splits nooit issues die bij elkaar horen.

## Inspanning per issue

Kies de inspanning **per issue**, op basis van titel, labels en tekst van het issue. Lees er geen code voor. De vraag is: **hoeveel nadenken is nodig om de juiste wijziging te vinden?** Niet: hoeveel moet er getypt worden.

| Inspanning | Wanneer |
|---|---|
| `low` | Alles staat in het issue, zonder keuzes en zonder zoekwerk: een tekst, een instelling, een plek die het issue precies noemt. |
| `medium` | **Normaal voor een goed geschreven issue**: het zegt wat er moet veranderen en waar, of geeft een duidelijke beschrijving van de fout, en heeft duidelijke voorwaarden om klaar te zijn. Bijvoorbeeld een fout in één onderdeel, of een functie die een bestaand voorbeeld volgt. |
| `high` | **Het issue is onduidelijk**, of je twijfelt: geen oorzaak of plek, vage voorwaarden, open ontwerpkeuzes. Ook een duidelijk issue dat aan opgeslagen gegevens raakt, aan dingen die op elkaar wachten, of aan meerdere delen van de app. |
| `xhigh` | Moeilijk zoekwerk of grote gevolgen: timing, tests die soms falen, snelheid, de opbouw van de hele app. Ook elke tweede poging na een mislukte eerste. |

Start de subagent met de agentrol die bij de inspanning hoort: `issue-low`, `issue-medium`, `issue-high` of `issue-xhigh`. Die rollen staan in `.codex/agents/` en leggen de inspanning vast. Zet de inspanning ook in de opdracht (`Inspanning: medium`). Kent de subagenttool geen rollen, vraag de inspanning dan in de opdracht zelf, en vermeld in je verslag dat de inspanning niet vastgelegd kon worden.

- Een hogere inspanning dan `xhigh` kies je nooit zelf, alleen als de gebruiker erom vraagt.
- Twijfel je tussen `medium` en `high`, kies dan `high`. Niemand leest de wijzigingen na voor ze samengevoegd worden. Een oppervlakkige oplossing die toevallig de tests haalt, valt niemand op.
- Issues van `$create-issues` zijn meestal goed geschreven, dus de meeste agents werken op `medium`. Komen bijna alle issues op `high` uit, zeg dan in je verslag dat de issues te vaag zijn.
- Vraagt de gebruiker één inspanning voor alles ("alles op high"), gebruik die dan. Staat in `AGENTS.md` een `Minimale inspanning:`, ga daar nooit onder.
- Hulpagents die alleen controles uitvoeren en geen code schrijven, werken met `issue-medium`.

**Hoger zetten.** Een agent houdt de inspanning waarmee hij gestart is. Meer inspanning betekent een nieuwe agent.

- Geeft een agent `status: blocked` met `te klein ingeschat` in de notities, start dan één keer een nieuwe agent met `issue-xhigh`, met de notities van de eerste erbij. Was de eerste al `xhigh`, dan blijft het issue blocked. Andere redenen voor blocked (onduidelijke opdracht, wacht op iets anders) hebben niets met inspanning te maken: probeer het dan niet opnieuw.
- Noem elke verhoging in je verslag, bijvoorbeeld `#12 low → xhigh (te klein ingeschat)`.

## Stap 1: controleren

Controleer eerst of subagenttools beschikbaar zijn. Ontbreken die, stop dan en vraag om dit project in een Codex-client met subagents te openen. Lees bij toestemmingsproblemen `docs/CODEX.md`; verander nooit zelf de beveiligingsinstellingen om de reeks te laten doorgaan.

1. `gh auth status` slaagt en `git remote -v` toont GitHub. Zo niet: help dit eerst oplossen.
2. Bepaal de hoofdbranch: `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.
3. Bekijk `git status --porcelain`:
   - **Alles is opgeslagen:** ga verder.
   - **Alleen `AGENTS.md` en/of `PROJECT_OVERVIEW.md` zijn nieuw of gewijzigd:** dat is normaal na `$setup` en het bijwerken van `AGENTS.md`. Sta je op de hoofdbranch, voer dan na elkaar `git add` met die bestanden, `git commit -m "Projectdocumenten bijwerken"` en `git push` uit.
   - **Er staat iets anders open:** stop. Toon de bestanden en vraag wat er moet gebeuren.
4. Kijk in `AGENTS.md` of er een sectie `## Parallel werken` is, en onthoud wat erin staat. Ontbreekt ze, dan werk je na elkaar.

## Stap 2: bepalen welke issues, en het plan

- **Nummers gekregen:** gebruik die, in die volgorde.
- **Algemene opdracht:** bekijk `gh issue list --state open --json number,title,labels,body`. Kies wat je nu kan doen, rekening houdend met de opdracht en met wat de issues zeggen over afhankelijkheden. Neem standaard maximaal 10 issues. Vraagt de gebruiker uitdrukkelijk om een grotere reeks, zoals 15 issues, respecteer dat aantal.
- **Geen issues gevonden:** stop en stel `$create-issues` voor.

Lees ook bij expliciete nummers de bodies en afhankelijkheden met `gh issue view <N> --json number,title,state,body,labels,comments`. Controleer dat elk issue open is. Is een afhankelijk issue niet afgerond en staat het niet eerder in de reeks, markeer het afhankelijke issue dan als blocked; negeer die afhankelijkheid niet.

Kies dan per issue de inspanning, en bij tegelijk werken de banen. Zeg in één regel wat je gaat doen, bijvoorbeeld:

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
git checkout -b codex/issues-<eerste>-<laatste>
```

Is er maar één issue: `codex/issue-<N>`.

## Stap 4a: na elkaar

Start per issue een nieuwe Codex-subagent via de beschikbare subagenttool, met de agentrol van de gekozen inspanning. Geef de conversatiegeschiedenis niet mee: gebruik bij `spawn_agent` met `fork_turns` de waarde `"none"`. Geef alleen onderstaande opdracht en de noodzakelijke resultaten van eerdere issues mee. Laat de agent de skill en projectinstructies zelf lezen. Wacht op het eindresultaat en sluit de agent af als de tool dat ondersteunt voordat je de volgende start.

Opdracht voor de subagent:

> Werk GitHub-issue #N uit met de skill $work-issue. Inspanning: <inspanning>. Lees eerst AGENTS.md, .agents/commandos.md en .agents/skills/work-issue/SKILL.md. Je werkmap is <absoluut pad naar deze checkout>. Volg strikt `.agents/commandos.md`: één eenvoudig commando per keer. Je wordt opgeroepen door $work-issues, **op de gezamenlijke branch**: de branch `<branch>` staat al klaar, bevat eventueel werk van vorige issues en daar bouw je op verder. Controleer met `git branch --show-current` dat je erop staat voor je commit. Maak geen nieuwe branch, push niet en maak geen pull request. Eindig met het RESULTAAT-blok uit de skill.
> Eerder in deze reeks: <één regel per vorig issue, als dat voor dit issue nuttig is>

Bewaar van elk resultaat de status, commit, tests en notities. Controleer na afloop kort `git status --porcelain`, de huidige branch en de laatste commit. Stop de reeks als een agent onvolledig werk achterlaat, de branch veranderde of de gerapporteerde commit niet klopt. Laat een volgende agent nooit daarop voortbouwen.

Ga daarna naar stap 5.

## Stap 4b: tegelijk

Elk issue krijgt een eigen werkmap in `.werkmappen/` en een eigen branch `wi/issue-<N>`. Die start op:

- het **startpunt** uit stap 3, voor het eerste issue van een baan;
- de branch van het vorige gelukte issue in dezelfde baan, voor de volgende issues.

Maak de werkmap zelf, vlak voor je de agent start:

```
git worktree add .werkmappen/issue-<N> -b wi/issue-<N> <startcode of branch>
```

Start dan de subagent zoals in stap 4a (agentrol, `fork_turns` op `"none"`), met deze opdracht:

> Werk GitHub-issue #N uit met de skill $work-issue. Inspanning: <inspanning>. Lees eerst AGENTS.md, .agents/commandos.md en .agents/skills/work-issue/SKILL.md. Volg strikt `.agents/commandos.md`: één eenvoudig commando per keer. Je wordt opgeroepen door $work-issues, **in een eigen werkmap**, terwijl andere agents tegelijk in andere werkmappen werken. Je werkmap is `<absoluut pad naar .werkmappen/issue-N>`, op de branch `wi/issue-<N>`. De gewone projectmap is `<absoluut pad naar deze checkout>`: werk daar nooit. Voorbereiding van je werkmap: <de stappen uit `## Parallel werken`, of "geen">. Maak geen nieuwe branch, push niet en maak geen pull request. Eindig met het RESULTAAT-blok uit de skill.
> Eerder in deze reeks: <één regel per issue dat dit issue moet kennen, als dat nuttig is>

Start van elke baan het eerste issue tegelijk. Is een agent klaar, sluit hem af, en start meteen het volgende issue van die baan. Wacht daarvoor niet op de andere banen.

Controleer na elk resultaat kort de werkmap van dat issue: `git -C <werkmap> status --porcelain` en `git -C <werkmap> log --oneline -1`. Laat de agent onvolledig werk achter, of klopt de gerapporteerde commit niet, start dan geen volgend issue op die branch.

Bij `status: blocked` start het volgende issue van die baan op de branch van het laatste gelukte issue, of op het startpunt. Hangt het volgende issue af van het geblokkeerde, dan wordt dat ook `blocked`.

Meldt een agent `geen werkmap` in de notities, dan kan deze Codex-client niet in een aparte werkmap werken. Werk de overige issues dan na elkaar af, zoals in stap 4a, nadat de banen die al liepen klaar zijn.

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

Verwijder daarna de werkmappen, elk apart, zodat de tests in de projectmap ze niet meenemen. De branches `wi/issue-<N>` blijven nog bestaan:

```
git worktree remove .werkmappen/issue-<N>
```

Weigert git dat, stop dan en meld welke werkmap nog open werk bevat.

### Alles samen testen

Elk issue is getest op het startpunt, maar nog niet samen met de andere banen. Start daarom een hulpagent met de rol `issue-medium`, `fork_turns` op `"none"`, en deze opdracht:

> Lees eerst AGENTS.md en .agents/commandos.md, en volg die strikt. Je werkmap is <absoluut pad naar deze checkout>, op de branch `<branch>`. Schrijf niets en commit niets. Voer alle controles uit zoals beschreven in stap 4 van `.agents/skills/work-issue/SKILL.md`: opmaak, linter, alle tests voor de werking, de tests met de echte app, en de build. Geef per controle één regel terug: geslaagd of mislukt, met aantallen. Mislukt er iets, zoek dan uit welke commit het veroorzaakte.

Mislukt er iets, los het dan op zoals in stap 7 (zonder push), vóór je zelf pusht. Daarna ga je naar stap 5.

## Stap 5: pull request

Controleer met `git log <hoofdbranch>..HEAD --oneline` dat er commits zijn.

Zijn er geen: ga terug naar de hoofdbranch, verwijder daarna alleen deze lege branch met `git branch -d <branch>` en spring naar stap 9.

Anders: push met `git push -u origin <branch>`, schrijf de beschrijving naar `.tmp/pr.md` met de schrijftool, en maak één pull request:

```
gh pr create --base <hoofdbranch> --title "<korte titel>" --body-file .tmp/pr.md
```

De beschrijving bevat per issue een regel over wat er veranderd is, de echte testresultaten (ook die van het samen testen), wat er niet gelukt is en waarom, en een regel `Closes #N` voor elk issue met `status: committed` dat in de branch zit. Pull requests vormen de geschiedenis van de beslissingen: later kan een AI hier terugvinden waarom iets zo gemaakt is.

## Stap 6: de controles opvolgen

Wacht tot de automatische controles (CI) klaar zijn. Volg maximaal 10 minuten. Start dit als een lopend proces en haal tussentijds de uitvoer op, zodat je beschikbaar blijft voor berichten van de gebruiker:

```
gh pr checks <pr> --watch --interval 30
```

- **Alle controles geslaagd:** ga naar stap 8.
- **Geen controles gemeld:** wacht een minuut en kijk nog eens. Heeft de repo geen `.github/workflows/`, dan zijn er geen controles. Ga dan naar stap 8, en zeg in je verslag dat alleen de lokale tests gelden.
- **Na 10 minuten geen vooruitgang:** kijk één keer na of er iets vastzit met `gh pr view <pr> --json mergeable,mergeStateStatus,statusCheckRollup`. Is er nog altijd geen uitsluitsel, stop dan. Zeg wat je ziet en vraag de gebruiker om over een paar minuten te zeggen dat je de pull request opnieuw moet nakijken. Merge niet.
- **Een controle faalt:** ga naar stap 7.

## Stap 7: als een controle faalt

1. Bekijk kort wat er misging: `gh pr checks <pr>` en `gh run view <run-id> --log-failed`. Hou de uitvoer beperkt.
2. Start een nieuwe subagent zonder conversatiegeschiedenis om het op deze branch op te lossen en te committen. Rol: die van het issue dat het waarschijnlijk veroorzaakte, minstens `issue-medium`; bij de tweede poging altijd `issue-xhigh`. Geef de werkmap, branch, AGENTS.md en .agents/commandos.md mee. De agent maakt geen branch of PR en pusht niet. Laat hem een compact resultaat teruggeven, controleer de branch en schone werkmap en push daarna zelf. Geef mee welke controle faalde en het relevante stuk van de foutmelding.
3. Ga terug naar stap 6. Dit mag maximaal twee keer.

Lukt het dan nog niet, stop dan. **Merge nooit een pull request met falende controles**, en voer geen ingewikkelde git-ingrepen uit om het probleem weg te werken. Leg in gewone taal uit wat er niet lukt en wat de gebruiker kan vragen.

## Stap 8: samenvoegen en opruimen

```
gh pr merge <pr> --merge
```

Verwijder de branch hier niet: dat doet de skill die nu volgt.

Gebruik daarna de skill `$cleanup` met deze branch. Je staat nu terug op de hoofdbranch, met de branch verwijderd en de issues gesloten.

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

## De sectie in AGENTS.md

Deze sectie zet tegelijk werken aan. Alles behalve `Maximaal tegelijk` is optioneel. Voorbeeld:

```markdown
## Parallel werken

- Maximaal tegelijk: 2
- Voorbereiding per werkmap: `npm ci`; kopieer `.env.example` naar `.env`
- Tests storen elkaar niet: `playwright.config.ts` kiest per werkmap een vrije poort
- Minimale inspanning: medium
```

Zet `Maximaal tegelijk` alleen hoger dan 1 als de tests van twee werkmappen tegelijk kunnen lopen zonder elkaar te storen, bijvoorbeeld zonder een vaste poort.
