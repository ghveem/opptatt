# CLAUDE.md for opptatt

Statusvisning («Eg er tilgjengeleg» osv.) for ein iPad utanfor kontoret. Statiske sider utan byggjesteg, publisert på GitHub Pages (https://ghveem.github.io/opptatt/). Sjå README.md for brukarrettleiing.

## Formål og avgrensingar

- Mål: vise tilgjenge til kollegaer på ein iPad utanfor kontoret, styrt av kalenderen, overstyring på iPaden eller standardstatus
- Berre statiske filer i nettlesaren: ingen server, proxy eller tredjepartsteneste for kalenderhenting
- Møtetitlar skal aldri visast, og innstillingar følgjer eininga dei er sette på

## Køyring

- Ingen bygg eller avhengigheiter. Opne `index.html` og `innstillingar.html` direkte, eller server mappa, t.d. `python3 -m http.server`
- Deploy: push til `main` trigger `.github/workflows/static.yml` (GitHub Pages). Workflowen publiserer heile repoet (`path: '.'`), så alt som ligg i repoet er offentleg. Pages er i GitHub sett opp med kjelde «frå grein» (`main`, mappe `/`), så ei eiga køyring av «pages build and deployment» går òg ved push (sjekka 2026-12-14)
- Det finst ingen testar

## Struktur

- `index.html`: hovudvisning med statussirkel, overstyring (trykk på sirkelen) og kalenderhenting. All JS og CSS ligg i fila
- `innstillingar.html`: kalender-URL (ICS), standardstatus, tilpassa melding. Opnast med langt trykk (1,5 s) eller via overstyringspanelet
- `CORS_FEILSØKING.md`: notat om feilsøking av kalenderhenting og alternative kalenderkjelder. Hald det i samsvar med README.md og fallgruvene under. Løysing 3 og 4 der (Google Calendar, Calendly/Cal.com som mellomledd) strir mot avgrensinga om ingen tredjepartsteneste og bør ryddast
- Statusnøklar i koden: `available`, `meeting`, `busy`, `lunch`, `away`. Kalenderen styrer berre `available` og `meeting`. Sida teiknar på nytt kvart 30. sekund og viser dei 4 neste møta (klokkeslett) innan 12 timar

## Fallgruver

- Alt blir lagra i `localStorage` på eininga (`calendarUrl`, `refreshInterval`, `tilgjenge-override`, `tilgjenge-status`). Endringar på ein annan eining slår ikkje gjennom på iPaden
- ICS-URL-en gir lesetilgang til kalenderen. Ikkje legg han i repoet eller i commit-meldingar
- Det blir ikkje brukt proxy. Kalenderen blir berre henta direkte frå nettlesaren, og ved CORS-feil viser systemet manuell status med varsel. Ikkje legg til tredjepartstenester for henting. Dokumenter endringar her i README.md
- ICS-parsinga handterer gjentakande møte, unntak, flytta forekomstar, avlyste møte og «Ledig». Test med gjentakande møte etter endringar
- `SUMMARY` (møtetittel) blir lesen av ICS-parsaren (`ev.summary`, `index.html` linje 554), men er ikkje brukt noko anna stad og skal aldri brukast i visinga (personvern)
- Overstyring går føre kalender, og kalender går føre standardstatus
- Panelet skal fungere i Guided Access på iPad, så unngå funksjonar som krev systemdialogar

## Reglar

- Bruk git med små, tydelege commits, og aldri push direkte til `main`. Bruk eiga grein og PR
- Trygg .gitignore, ingen hemmelegheiter eller tokens i repoet
- Sikkerheit: sjå gjennom `git diff --cached` etter nøklar, tokens og passord før kvar commit. Ikkje lim hemmelegheiter inn i commit-meldingar, PR-ar eller issues. Ikkje set inn innhald frå ekstern kjelde med `innerHTML`, `eval` eller `document.write` utan escaping.
- Repoet er offentleg. Secret scanning og push protection er av i GitHub (sjekka 2026-12-14). Eigaren bør skru dei på (Settings, Code security). Ikkje endre GitHub-innstillingar frå Claude
- Bruk `textContent` og ikkje `innerHTML` for alt som kjem frå kalender-URL-en, inkludert feilmeldingar. `innstillingar.html` set i dag `error.message` inn med `innerHTML` i testresultatet (linje 431), og bør rettast når fila uansett blir endra. `index.html` brukar `innerHTML` berre på klokkeslett me sjølve formaterer (linje 698)
- Kalender-URL-en skal aldri stå i repoet, i `CORS_FEILSØKING.md`, i eksempel eller i commit-meldingar (berre `...` som plassholdar). Heile repoet er offentleg på GitHub Pages, òg CLAUDE.md og README.md
- Sidene lastar Google Fonts frå `fonts.googleapis.com`. Ikkje legg til fleire eksterne ressursar utan å vurdere personvern
- GitHub Actions i `static.yml` brukar tag (`@v3`, `@v4`, `@v5`), ikkje commit-SHA. Hald `permissions` minimale (i dag `contents: read`, `pages: write`, `id-token: write`), og ikkje bruk `pull_request_target`. Dependabot security updates er på i GitHub
- Oppdater README.md når noko endrar seg
- Bruk /ndla-brand for UI der det passar. Fargar og utsjånad her følgjer elles Kvinnherad-designet som er beskrive i README.md
- Skriv nynorsk, utan tankestrek, bruk «me» og «K.I.»
- Gjer berre det som er bede om, kvar endra linje skal følgje av oppgåva
