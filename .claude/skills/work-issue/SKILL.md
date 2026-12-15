---
name: work-issue
description: Werkt één GitHub-issue uit, inclusief testen en commit. Wordt opgeroepen door /work-issues voor elk issue, of als de gebruiker /work-issue met een issuenummer uitvoert.
---

# Eén issue uitwerken

Elke wijziging hoort bij een issue. Het issue zegt wat er moet gebeuren en wanneer het klaar is.

De gebruiker heeft geen programmeerervaring. Praat in de taal van de gebruiker en leg dingen uit zonder jargon.

Volg `.claude/rules/commandos.md`: één eenvoudig commando per keer.

## Drie manieren waarop je wordt opgeroepen

- **Door `/work-issues`, op de gezamenlijke branch:** je werkt in de gewone projectmap, er staat al een branch klaar en er werkt geen andere agent. Er is niemand om vragen aan te stellen. Volg stap 1, 3, 4 en 5, en eindig met het verslag uit stap 7. Maak geen branch of pull request. Is iets onduidelijk of onmogelijk, gok dan niet: geef `status: blocked` terug.
- **Door `/work-issues`, in een eigen werkmap:** je werkt in een aparte kopie van de projectmap, terwijl andere agents tegelijk in hun eigen kopie werken. Volg eerst "Je eigen werkmap" hieronder, en daarna hetzelfde als op de gezamenlijke branch.
- **Door de gebruiker:** volg alle stappen. Vragen stellen mag als het issue echt onduidelijk is.

### Je eigen werkmap

1. Controleer met `git rev-parse --show-toplevel` dat je in je eigen werkmap staat, en niet in de gewone projectmap die de opdracht noemt. Sta je toch in de gewone projectmap, stop dan meteen met `status: blocked` en de notitie `verkeerde map`. In die map werk je aan het werk van iemand anders.
2. Maak je branch met het commando uit de opdracht, bijvoorbeeld `git switch -c wi/issue-<N> <start>`. Werk van eerdere issues in dezelfde baan zit daar al in: bouw erop verder.
3. Voer de voorbereiding uit de opdracht uit, één commando per keer, bijvoorbeeld `npm ci`. Je werkmap is nieuw: zonder voorbereiding ontbreken bestanden die niet in git staan.
4. Gebruik de leestools en schrijftools altijd met paden in je eigen werkmap.
5. Controleer voor je commit met `git branch --show-current` dat je op je eigen branch staat.

## Stap 1: het issue lezen

```
gh issue view <N> --json number,title,state,body,labels,comments
```

Lees ook `PROJECT_OVERVIEW.md` en `CLAUDE.md` als die bestaan, en de issues waarnaar verwezen wordt. Gebruik voor de vormgeving `design-system/README.md`, tenzij het project ondertussen iets anders gebruikt.

## Stap 2: een branch maken

Alleen als de gebruiker je rechtstreeks oproept. Bepaal de hoofdbranch met `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.

```
git checkout <hoofdbranch>
```
```
git pull --ff-only
```
```
git checkout -b issue-<N>-<korte-omschrijving>
```

## Stap 3: het werk doen

- **Blijf binnen het issue.** Zie je iets anders dat beter kan, los het dan niet hier op. Maak er een nieuw issue van met `gh issue create` en vermeld het in je verslag.
- **Gebruik de frameworks uit `PROJECT_OVERVIEW.md`.** Schrijf niet zelf iets dat een gekozen framework al kan.
- **Bewaar geen geheimen en geen echte leerlinggegevens in de repo.** Gebruik verzonnen voorbeeldgegevens.
- **Moeilijker dan gedacht?** Word je opgeroepen door `/work-issues`, dan is je inspanning gekozen op basis van alleen de tekst van het issue. Vind je de echte oorzaak niet, of is de juiste oplossing veel groter dan het issue doet vermoeden, maak dan geen snelle oplossing die alleen het zichtbare probleem verbergt. Stop en geef `status: blocked` terug, met als notitie `te klein ingeschat: <wat je vond, en waar je verder zou zoeken>`. Dan probeert een nieuwe agent het opnieuw, met meer inspanning en met jouw notities.

## Stap 4: testen

Testen horen bij het werk, net zoals de code zelf. Ze zorgen ervoor dat alles blijft werken zoals bedoeld, ook als er later iets verandert.

`PROJECT_OVERVIEW.md` is geen testplan, en bepaalt niet waar het testen stopt. Elke nieuwe of gewijzigde werking krijgt eigen tests, ook voor randgevallen, zoals een leeg veld of een heel groot getal, en voor foutsituaties. Schrijf liever kleine tests die elk één gedrag nakijken, dan één grote test die alles samen nakijkt. Staan er eisen in de sectie "Eisen" van het overview, zorg dan dat die altijd getest zijn.

Schrijf wat ontbreekt:

- **Tests voor de werking:** de logica en de afzonderlijke onderdelen. Bij een fout: een test die faalt zonder je oplossing en slaagt met je oplossing.
- **Een test met de echte app:** verandert er iets dat de gebruiker ziet of doet, voeg dan een test toe die de echte app start en die handeling uitvoert. Een test van een onderdeel apart volstaat niet: de fouten zitten vaak net in hoe de onderdelen samenwerken.

Sla de test met de echte app alleen over als de wijziging niet zichtbaar is voor de gebruiker, of als het echt niet kan. Vermeld dan de concrete reden in je verslag.

Zijn er nog geen testhulpmiddelen, kies dan wat bij het project past en voeg ze toe:

| Project | Werking | Echte app |
|---|---|---|
| Astro of andere website | Vitest | Playwright |
| Slidev | Vitest, als er logica is | `npm run build`, en Playwright als slides interactief zijn |
| Flutter | `flutter test` | `integration_test` |

Voer daarna alles uit, in deze volgorde, en ga pas verder als het slaagt:

1. Opmaak, als het project een formatter heeft.
2. Linter of statische controle, als het project die heeft.
3. Alle tests voor de werking.
4. De tests met de echte app.
5. De build, en eventueel andere controles uit `.github/workflows/`.

Faalt een test die je niet hebt aangeraakt, zeg dan niet dat die "al kapot was". Zoek uit welke wijziging het veroorzaakte, en los het op of maak er een issue van met die oorzaak erin.

Werk je in een eigen werkmap, voer zo'n test dan eerst één keer apart opnieuw uit. Andere agents gebruiken tegelijk dezelfde computer, en een test die op tijd rekent, kan dan falen. Slaagt hij apart wel, dan houdt dat je commit niet tegen. Maak er wel een issue van: de test rekent op een snelheid die de computer niet altijd haalt. Faalt hij apart ook, zoek dan de oorzaak zoals hierboven.

## Stap 5: committen

Commit met een korte boodschap die naar het issue verwijst, zonder `Closes`:

```
git add <de gewijzigde bestanden>
```
```
git commit -m "<wat er veranderd is> (#<N>)"
```

Controleer dat je geen bestanden meeneemt die er niet in horen, zoals `.env` of `node_modules`.

## Stap 6: pull request

Alleen als de gebruiker je rechtstreeks oproept. Push, open een pull request met `Closes #<N>` en de echte testresultaten, en volg daarna dezelfde stappen als `/work-issues` voor de controles, de merge en `/cleanup`.

## Stap 7: verslag

Word je opgeroepen door `/work-issues`, eindig dan met exact dit blok:

```
RESULTAAT
status: committed | blocked
issue: <N>
commit: <sha of ->
tests: <wat er echt is uitgevoerd, met aantallen en resultaat>
nieuwe issues: <nummers of ->
notities: <één regel: wat er veranderd is, of waarom het niet lukte>
```

Geef nooit een mooier resultaat dan er echt is.
