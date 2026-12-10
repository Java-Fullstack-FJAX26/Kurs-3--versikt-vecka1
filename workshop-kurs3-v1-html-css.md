# Studentmanual: Workshop Vecka 1 – HTML & Introduktion till CSS

Detta dokument innehåller workshopövningarna för den första veckan i Kurs 3 (Grundkurs databaser, frontendramverk och säkerhet). Övningarna bygger på kursplanen, självstudierna samt guiden "HTML & CSS Is Hard".

Båda workshoparna följer strukturen med två praktiska övningspass.

---

## Workshop 1: HTML-grunder, Dokumentstruktur och Semantik

### Översikt och Syfte
Syftet med Workshop 1 är att ge dig en trygg grund i HTML som webbens strukturella byggstenar. Du kommer att skapa ett korrekt HTML5-skelett, använda text- och listelement, arbeta med länkning och bilder samt strukturera koden med semantiska HTML-element.

### Material och Förutsättningar
- Textredigerare (t.ex. VS Code)
- Valfri webbläsare (t.ex. Chrome, Firefox eller Edge)
- Källreferens: HTML & CSS Is Hard (Kapitel: Introduction, Basic Web Pages, Links and Images, Semantic HTML)

---

### Pass 1: HTML-skelettet, Textstrukturer och Listor

#### Övning 1: Bygg din personliga profilsida (30-40 min)
Arbetsform: Individuellt eller i par.

Start-skelett (Boilerplate):
```html
<!DOCTYPE html>
<html lang="sv">
<head>
    <meta charset="UTF-8">
    <title>Titel på din sida</title>
</head>
<body>
    <!-- Skriv din HTML-kod här -->
</body>
</html>
```

Uppgift:
1. Skapa en ny fil med namnet `index.html` utifrån start-skelettet ovan.
2. Skapa en profilsida eller ett kort CV för en fiktiv eller verklig person.
3. Sidan ska innehålla:
   - En huvudrubrik (`<h1>`) med personens namn.
   - Ett par paragrafer (`<p>`) som beskriver personen och dennes bakgrund (använd `<strong>` och `<em>` för betonad text).
   - En underrubrik (`<h2>`) "Mina färdigheter" med en onumrerad lista (`<ul>`).
   - En underrubrik (`<h2>`) "Karriärmål" med en numrerad lista (`<ol>`) som visar tre steg i ordningsföljd.

---

### Pass 2: Länkar, Bilder och Semantisk HTML5

#### Övning 2: Utöka profilsidan med navigering och semantik (30-40 min)
Arbetsform: Individuellt eller i par.

Uppgift:
1. Skapa en andra HTML-fil i samma mapp med namnet `projekt.html`.
2. Omstrukturera `index.html` så att hela koden använder semantiska HTML5-element:
   - Lägg personens namn och navigeringsmeny i en `<header>` och `<nav>`.
   - Placera huvudinnehållet i ett `<main>`-element uppdelat i `<section>`-sektioner.
   - Skapa en `<footer>` längst ner med upphovsrättsinformation.
3. Skapa en fungerande navigeringsmeny i `<nav>` som länkar mellan `index.html` och `projekt.html`.
4. Lägg till minst en bild på profilsidan (`<img>`) med ett korrekt och beskrivande `alt`-attribut.
5. Lägg till en extern länk (`<a>`) till GitHub eller valfri dokumentationssida som öppnas i en ny flik (`target="_blank"`).

---

## Workshop 2: HTML-formulär och Introduktion till CSS

### Översikt och Syfte
Syftet med Workshop 2 är att introducera interaktivitet genom HTML-formulär samt ta det första steget in i CSS ("Hello, CSS"). Du kommer att bygga formulär för användarindata och koppla en extern stilmall för att ge din webbsida färg, typografi och avstånd.

### Material och Förutsättningar
- Textredigerare och webbläsare
- Källreferens: HTML & CSS Is Hard (Kapitel: Forms, Hello CSS)

---

### Pass 1: HTML-formulär och Indatatyper

#### Övning 1: Skapa ett medlems- eller kontaktformulär (30-40 min)
Arbetsform: Individuellt eller i par.

Start-kropp för formulär (Boilerplate):
```html
<form action="#" method="POST">
    <!-- Bygg ut formulärets fält här -->
</form>
```

Uppgift:
1. Skapa en ny fil `kontakt.html` (eller utöka ditt tidigare projekt).
2. Bygg ett komplett kontakt- eller anmälningsformulär med ett `<form>`-element.
3. Formuläret ska innehålla följande fält, där alla inmatningsfält har kopplade `<label>`-etiketter med `for`-attribut (som matchar fältets `id`):
   - Textfält för förnamn och efternamn (`type="text"`).
   - E-postfält som kräver giltig e-postadress (`type="email"` med `required`).
   - Minst två radioknappar (`type="radio"`) för ett flervalsval (t.ex. "Önskat kontaktsätt: E-post / Telefon") med gemensamt `name`-attribut.
   - En kryssruta (`type="checkbox"`) för godkännande av villkor.
   - En rullgardinsmeny (`<select>` och `<option>`) för ärende/kategori.
   - Ett textområde (`<textarea>`) för fritextmeddelande.
   - En skicka-knapp (`<button type="submit">`).

---

### Pass 2: Introduktion till CSS – Koppling, Selektorer och Basic Styling

#### Övning 2: Styla profilsidan och formuläret med CSS (30-40 min)
Arbetsform: Individuellt eller i par.

Start-kod för CSS (Boilerplate i `style.css`):
```css
/* Grundläggande stilmall */
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f9;
    color: #333333;
    margin: 0;
    padding: 20px;
}
```

Uppgift:
1. Skapa en ny fil `style.css` i samma mapp som dina HTML-filer.
2. Koppla `style.css` till dina HTML-sidor (`index.html` och `kontakt.html`) med hjälp av `<link rel="stylesheet" href="style.css">` i `<head>`.
3. Tillämpa följande styling i `style.css`:
   - Styla din sidhuvudsektion (`<header>`) med bakgrundsfärg, centrerad text och vit textfärg.
   - Skapa en container-klass (`.container` eller `.card`) som ger innehållet en vit bakgrund, skugga eller ram (`border`), samt rundade hörn (`border-radius`).
   - Styla navigeringsmenyn så att länkar inte har understruken text (`text-decoration: none`) och har tydliga avstånd mellan sig.
   - Styla formuläret i `kontakt.html`: Ge inmatningsfälten (`input`, `textarea`, `select`) padding, ramar och marginaler så att de hamnar snyggt under sina etiketter.
   - Styla skicka-knappen med bakgrundsfärg, avstånd och ändrad pekare (`cursor: pointer`).

---

## Checklista för Båda Workshoparna

Använd denna checklista vid egenkontroll innan inlämning eller redovisning:
- HTML-filerna innehåller ett giltigt HTML5-skelett (`<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`).
- Indrag och källkodsstruktur är ren och lättläst.
- Alla bilder innehåller beskrivande `alt`-text.
- Länkar mellan lokala HTML-filer fungerar utan brutna sökvägar.
- Alla formulärfält har tillhörande `<label>`-element med `for`-attribut som matchar fältets `id`.
- CSS-koden ligger i en extern `.css`-fil och sammankopplas korrekt via `<link>`.
- Klass-selektorer används för återanvändbar styling.
- Koden är fri från inline-styling (`style="..."` i HTML-taggarna).
