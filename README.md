# Nikos Panagiotopoulos — Portfolio

Site χτισμένο με [Astro](https://astro.build). Χρειάζεται Node.js 22.12 ή νεότερο.

## Τοπική εκτέλεση

```sh
npm install      # μόνο την πρώτη φορά
npm run dev      # ανοίξτε http://localhost:4321 στον browser
```

Το `npm run build` φτιάχνει το τελικό site στον φάκελο `dist/` και το `npm run preview` το σερβίρει τοπικά.

## Νέο editorial

1. Φτιάξτε φάκελο στο `src/editorials/`, π.χ. `src/editorials/summer-light/`.
   Το όνομα του φακέλου γίνεται το link (`#editorial-summer-light`).
2. Βάλτε μέσα τις φωτογραφίες (jpg, png, webp, avif). Εμφανίζονται με τη σειρά
   του ονόματος αρχείου, οπότε ονομάστε τες `01.jpg`, `02.jpg`, …
3. Προσθέστε ένα `editorial.json`:

   ```json
   {
     "title": "Summer Light",
     "description": "Fashion story",
     "order": 2,
     "category": "covers",
     "magazineOrder": 1
   }
   ```

   - `title` (υποχρεωτικό): ο τίτλος στην αρχική και στη γκαλερί.
   - `cover` (προαιρετικό): άλλη φωτογραφία για εξώφυλλο στην αρχική. Αν λείπει, εξώφυλλο είναι η πρώτη φωτογραφία του φακέλου (π.χ. `00.jpg` ή `01.jpg`). Κόβεται σε αναλογία 3:4.
   - `description` (προαιρετικό): εμφανίζεται κάτω από τον τίτλο στη γκαλερί και στη λίστα της σελίδας Magazines.
   - `magazine` (προαιρετικό): το περιοδικό, εμφανίζεται με bold κάτω από τον τίτλο της γκαλερί.
   - `models` (προαιρετικό): τα μοντέλα, πάνω από το κείμενο.
   - `note` (προαιρετικό): μια σύντομη πρόταση ή credits με μικρά bold γράμματα, κάτω από τα μοντέλα (`\n` για νέα γραμμή).
   - `text` (προαιρετικό): κείμενο πάνω από τις φωτογραφίες της γκαλερί. Το `\n` αλλάζει γραμμή και το `\n\n` ξεκινάει νέα παράγραφο.
   - `order` (προαιρετικό): σειρά στην αρχική (μικρότερο νούμερο = πιο πάνω).
   - `home` (προαιρετικό): βάλτε `false` για να μη φαίνεται στην αρχική (Work), μόνο στο Magazines.
   - `category` (προαιρετικό): σε ποια κατηγορία της σελίδας Magazines μπαίνει: `"covers"`, `"editorials"`, `"still-life"`, `"madwalk"`, `"spotify-cover"` ή `"e-shop"` (αν λείπει, `"editorials"`). Νέες κατηγορίες προστίθενται στο `categoryLabels` του `src/lib/editorials.ts`. Κατηγορία χωρίς δουλειές δεν εμφανίζεται.
   - `magazineOrder` (προαιρετικό): σειρά μέσα στην κατηγορία του Magazines, ανεξάρτητη από το `order`.

Οι φωτογραφίες εμφανίζονται όπως είναι τα αρχεία (έγχρωμες ή ασπρόμαυρες).

## Δομή

```
src/
  editorials/<slug>/      φωτογραφίες + editorial.json για κάθε editorial
  lib/editorials.ts       διαβάζει τους φακέλους των editorials
  layouts/Layout.astro    <head> και <body>
  pages/index.astro       η σελίδα (μενού, αρχική, Magazines, Contact, γκαλερί)
  styles/global.css       τα κοινά στυλ του site
public/                   favicon (εικονίδιο στο tab του browser) και apple-touch-icon
worker/index.js           σερβίρει το site στο Cloudflare και στέλνει τα email της φόρμας
```

## Φόρμα επικοινωνίας

Η φόρμα στέλνει τα μηνύματα στο `nickofow@gmail.com` μέσω του `worker/index.js`, που τρέχει
στο Cloudflare. Χρειάζεται το **Email Routing** ενεργό στο domain και το `nickofow@gmail.com`
επιβεβαιωμένο ως destination address.

Με το `npm run dev` η φόρμα δεν στέλνει (τρέχει μόνο το Astro). Για τοπική δοκιμή:
`npm run build` και μετά `npx wrangler dev` στο http://localhost:8787. Τα email
αποθηκεύονται τότε ως αρχεία στον φάκελο `.wrangler/` αντί να σταλούν.

