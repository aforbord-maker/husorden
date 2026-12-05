# Overlevering til Geir: publisering og pålogging

**Mål:** Husorden skal ut av Claude-artefakten og publiseres på en egen adresse, slik at hele familien kan logge inn på egne telefoner, se og krysse av i den samme lista, og legge appen på hjemskjermen.

Designet og funksjonene er ferdige. Jobben er infrastruktur: hosting, innlogging, felles database og overføring av dataene. Endre utseende og oppførsel minst mulig – spesifikasjonene i `docs/` gjelder fortsatt.

## Slik er appen bygd i dag
- **Én fil:** `husorden.html` – HTML, CSS og vanilla JS, ingen byggesteg og ingen avhengigheter. Fila mangler `<html>/<head>/<body>` fordi Claude-artefakten legger dem på; det må legges til ved publisering. `forhandsvis.html` viser den lokalt.
- **Bilder:** `assets/illustrasjoner/*.png` og `assets/nav/*.png`, lastet med relative stier.
- **Data:** appen bruker `window.claude.use('db')` når den kjører som artefakt. Det er et Firestore-lignende API (`db.collection(navn).doc(id).set(...) / .delete()`, `onSnapshot`). Uten det faller den tilbake til `localStorage` – da deles ingenting mellom telefoner.
- **Samlinger:** `members` (navn, `child`, `starGoal`, `reward`), `tasks`, `done` (avkrysninger per dato), `claims` («Ta den»), `sjekk` (VaskMedMeg-sjekklister per rom og måned) og `planvalg`. Malene for sjekklistene og ukeplanen er bygd inn fra `data/sjekklister/`.
- **Lokalt per enhet:** `husorden-view` (hvilket barn som ser barnevisningen) og hvilken fane som er åpen (`#idag`, `#uka` …).
- Søk etter `makeDb`, `makeLocal` og `window.claude` i `husorden.html` for å se lagringslaget.

## Det som må lages
1. **Hosting.** Statisk hosting holder (f.eks. Netlify, Vercel eller Firebase Hosting). Legg på `<!doctype html><html lang="nb"><head>…</head><body>` rundt `husorden.html` (eller gjør den til `index.html`). Eget domene er valgfritt.
2. **Database for hele familien.** Fordi lagringslaget allerede ligner Firestore, er **Firebase (Auth + Firestore)** trolig minst arbeid: skriv en `makeFirebaseDb()` med samme grensesnitt som `makeDb()` og velg den ved oppstart. Supabase eller egen backend går også – Geir velger.
3. **Pålogging.**
   - Én **husstand** per familie; alle data ligger under husstanden (f.eks. `households/{id}/tasks/...`).
   - **Voksne** logger inn med Google/Apple eller e-postlenke, og kan **invitere** resten av familien med en lenke.
   - **Barn** (9 og 14 år) trenger noe enkelt: egen innlogging, eller valg av profil + PIN på en innlogget enhet. Koble innloggingen til riktig medlem i `members` (med `child: true`), så barnevisningen åpnes automatisk.
4. **Tilgangsregler.** Bare medlemmer av husstanden kan lese og skrive. Barn kan krysse av, ta oppgaver og se egne stjerner, men ikke slette eller endre oppgaver, medlemmer, stjernemål eller belønninger.
5. **Overføring av dagens data.** Dataene ligger nå i Claude-artefaktens lager. Lag en eksport (JSON) som kan kjøres i artefakten, og en engangsimport til den nye databasen.
6. **Installerbar app (PWA).** `manifest.json`, appikon (Alexandra lager det – se under), `theme-color` `#1FC1B8`, og en enkel service worker så appen åpner uten nett. Test «Legg til på Hjem-skjerm» på iPhone.
7. **Personvern.** Appen inneholder barnas navn og vaner. Ikke legg API-nøkler eller hemmeligheter i repoet (Firebase-config i klienten er greit når reglene er strenge). Repoet er i dag **offentlig** – gjør det privat før ekte familiedata eller innlogging legges inn.

## Mangler fra designsiden
- **Appikon** (1024 px + små størrelser til nettleserfane og iPhone) – lages i samme stil som illustrasjonene.
- **`bag.png` er ødelagt** og bruker midlertidig skolesekken (commit 73225ad). Nytt bilde kommer.

## Avklares med Alexandra
- Domene/adresse.
- Hvordan barna skal logge inn (egen konto eller PIN på familiens enheter).
- Om Claude-artefakten skal leve videre etter flyttingen, eller slås av når alt er overført.

## Ferdig når
- Appen ligger på egen adresse, alle i familien kan logge inn, og det de gjør vises hos de andre i løpet av sekunder.
- Barn kommer rett til sin barnevisning og kan ikke endre oppgaver.
- Dagens oppgaver, avkrysninger, stjerner og sjekklister er overført.
- Appen kan legges på hjemskjermen på iPhone og åpner uten nett.
- `README.md` forklarer hvordan appen publiseres og hvordan nye familiemedlemmer inviteres.
