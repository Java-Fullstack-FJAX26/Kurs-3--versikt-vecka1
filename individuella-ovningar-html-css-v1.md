# Individuella Övningsuppgifter: HTML5 och CSS (Kurs 3 – Vecka 1)

Detta dokument innehåller två individuella tillämpningsövningar utformade att genomföras efter respektive workshop under vecka 1. Övningarna är konstruerade för att förstärka de teoretiska och praktiska moment som behandlats under undervisningspassen.

---

## Övning 1: Semantisk HTML5-sida (Efter Workshop 1)

### Syfte och Beskrivning
Syftet med denna övning är att självständigt bygga en välstrukturerad och semantiskt korrekt HTML5-webbsida från grunden. Du ska skapa en informationssida eller miniguide om ett valfritt ämne (till exempel en hobby, ett programmeringsspråk, ett recept eller en resmålsguide).

### Kravspecifikation för Övning 1
Sidan ska sparas i en fil med namnet `index.html` och uppfylla följande krav:

1. **Giltigt HTML5-skelett**:
   - Innehålla `<!DOCTYPE html>`, `<html lang="sv">`, `<head>` med teckenkodning (`UTF-8`) och en beskrivande `<title>`.
   - All synlig kod ska placeras i `<body>`.

2. **Semantisk Struktur**:
   - Skall använda semantiska HTML5-element i stället för generella strukturelement:
     - `<header>` för sidans huvud och titel.
     - `<nav>` för navigeringslänkar.
     - `<main>` för huvudinnehållet.
     - Minst två `<section>`-element för att dela upp innehållet i logiska avsnitt.
     - `<footer>` för sidfot med upphovsrätt och kontaktinformation.

3. **Text och Rubriker**:
   - Exakt en huvudrubrik (`<h1>`).
   - Korrekt rubrikhierarki med `<h2>` för sektionsrubriker.
   - Textstycken (`<p>`) med betonad text via `<strong>` eller `<em>` där det är lämpligt.

4. **Listor**:
   - Minst en onumrerad lista (`<ul>`) med punkter (`<li>`).
   - Minst en numrerad lista (`<ol>`) som visar en sekvens eller stegvis ordning (`<li>`).

5. **Media och Länkar**:
   - Minst en bild (`<img>`) med en relativ sökväg och ett beskrivande `alt`-attribut för tillgänglighet.
   - Minst en intern navigeringslänk och en extern länk (`<a href="..." target="_blank">`) till en relevant källsida.

### Steg-för-steg Instruktion
1. Skapa en ny projektmapp på din dator.
2. Skapa filen `index.html` och en undermapp `images/` där du sparar en bild.
3. Bygg upp HTML5-skelettet och lägg till sidhuvud (`<header>`) och navigeringsmeny (`<nav>`).
4. Bygg huvudinnehållet (`<main>`) med två sektioner (`<section>`), rubriker, text och listor.
5. Infoga bilden med korrekt `alt`-text och lägg till länkar.
6. Avsluta med sidfot (`<footer>`).
7. Öppna filen i din webbläsare och kontrollera att strukturen visas korrekt.

### Checklista för Egenkontroll (Övning 1)
- [ ] Filen heter `index.html` och öppnas utan fel i webbläsaren.
- [ ] Källkoden innehåller inga synliga felaktiga taggar eller saknade sluttaggar.
- [ ] Ingen `<div>`-tagg har använts där ett semantiskt element (`<section>`, `<main>`, `<header>`) är mer lämpligt.
- [ ] Bilden visas korrekt och har en fungerande `alt`-text om bilden inte skulle laddas.
- [ ] Den externa länken öppnas i en ny flik via `target="_blank"`.

---

## Övning 2: Stylat Formulär och Kortkomponent med CSS (Efter Workshop 2)

### Syfte och Beskrivning
Syftet med denna övning är att kombinera interaktiva HTML-formulär med extern CSS-styling. Du ska bygga en landningssida med en presentation samt ett kontakt- eller anmälningsformulär som stylas med färg, typografi, avstånd och kortlayout.

### Kravspecifikation för Övning 2
Projektet ska bestå av filerna `index.html` och `style.css` i samma mapp.

1. **HTML-Struktur och Formulär (`index.html`)**:
   - Innehålla en presentationsdel och ett `<form>`-element med `method="POST"`.
   - Alla inmatningsfält ska ha tillhörande `<label>`-element där `for`-attributet matchar fältets `id`.
   - Formuläret ska innehålla följande fälttyper:
     - Textfält (`<input type="text">`) för namn.
     - E-postfält (`<input type="email">`) med obligatoriskt krav (`required`).
     - Rullgardinsmeny (`<select>` och `<option>`) för val av ämne eller kategori.
     - Radioknappar (`<input type="radio">`) med gemensamt `name`-attribut för flervalsfråga.
     - Kryssruta (`<input type="checkbox">`) för godkännande av villkor.
     - Textområde (`<textarea>`) för meddelande.
     - Skicka-knapp (`<button type="submit">`).

2. **Extern CSS-Koppling (`style.css`)**:
   - Stilmallen ska kopplas i `<head>` via `<link rel="stylesheet" href="style.css">`.
   - Inga inline-styles (`style="..."`) får användas i HTML-koden.

3. **Styling och Layout**:
   - **Grundläggande stil**: Sätt bakgrundsfärg på `body` och ställ in ett stilrent, sans-serif typsnitt (t.ex. `Arial, sans-serif`).
   - **Kortkomponent (`.card` eller `.container`)**: Placera formuläret i en centrerad container med vit bakgrund, skugga eller ram (`border`), indrag (`padding`) och rundade hörn (`border-radius`).
   - **Formulärfält**: Ge alla `input`, `select` och `textarea` tydliga ramar, vaddering (`padding`) och marginaler nedåt så att de inte klibbar ihop.
   - **Knappstyling**: Styla skicka-knappen med en avvikande bakgrundsfärg, vit text, borttagen ram och `cursor: pointer`.

### Steg-för-steg Instruktion
1. Öppna ditt tidigare projekt eller skapa en ny mapp med `index.html` och `style.css`.
2. Bygg upp HTML-strukturen för formuläret i `index.html` och säkerställ att alla `<label>`-element har korrekta `for`-attribut.
3. Skapa `style.css` och länka den i HTML-filens `<head>`.
4. Styla `body` med typografi och bakgrundsfärg.
5. Skapa klassen `.card` i CSS och applicera den på en `<div>` eller `<section>` runt formuläret.
6. Styla fälten och knappen så att formuläret blir luftigt och enkelt att fylla i.
7. Testfyll formuläret i webbläsaren och validera att `required`-fältet fungerar.

### Checklista för Egenkontroll (Övning 2)
- [ ] Filerna `index.html` och `style.css` ligger i samma mapp och är korrekt länkade.
- [ ] Alla inmatningsfält har tillhörande `<label>` med matchande `for` och `id`.
- [ ] Formuläret innehåller alla efterfrågade fälttyper (text, e-post, select, radio, checkbox, textarea, button).
- [ ] Sidan har en ren och luftig layout utan inline-CSS.
- [ ] Skicka-knappen har en tydlig visuell styling och `cursor: pointer`.
