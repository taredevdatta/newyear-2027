# नववर्ष २०२७ शुभेच्छा — New Year 2027 Greeting Cards

Make a personalised New Year 2027 greeting card in your browser and download it as a JPG.

**Live site:** https://taredevdatta.github.io/newyear-2027/

## मराठीत थोडक्यात

1. वरील लिंक उघडा.
2. तुमचं **नाव** लिहा. पदनाम, विभाग आणि संस्था हे ऐच्छिक आहेत.
3. **डिझाईन** निवडा. विद्यापीठ कार्डसाठी रंगही निवडता येतो.
4. **आकार** निवडा.
5. **JPG डाउनलोड करा** हे बटण दाबा.

रिकामी ठेवलेली माहिती कार्डावर येत नाही आणि ओळींमधलं अंतर आपोआप जुळतं.

## Features

- Live preview that updates as you type
- Three designs, three sizes
- Optional fields leave no blank lines on the card
- Long lines wrap or shrink to fit
- Works on phones and computers
- No sign-up and no server: the card is made on your own device

## Designs

| Design | Description | Colour options |
|---|---|---|
| विद्यापीठ कार्ड (University card) | Gondwana University logo, building photo and gold border | Navy, Maroon, Green |
| फटाके (Fireworks) | Navy background with fireworks and gold ribbons | — |
| Bold 2027 | White card with large red and black numerals | — |

## Sizes

| Option | Pixels | Good for |
|---|---|---|
| Status 9:16 | 1080 × 1920 | WhatsApp status, stories |
| Post 1:1 | 1080 × 1080 | Social media posts |
| Wide 16:9 | 1920 × 1080 | Screens, presentations, email |

## Card text

> Happy New Year 2027
> Wishing you joy, good health and success!
> With best wishes,
> *your name and details*

The downloaded file is named `NewYear2027-<design>-<size>.jpg`, for example `NewYear2027-navy-9x16.jpg`.

## Privacy

The details you type stay in your browser. The site does not send or store them.
The page loads web fonts from Google Fonts, so your browser contacts Google to fetch them.

## Run it locally

Download `index.html` and open it in a browser. No build step or installation is needed.
The images are embedded in the file. Without an internet connection, some fonts fall back to the ones on your device.

## How it works

Everything is in one file, `index.html`:

- **HTML and CSS** for the responsive interface
- **Canvas 2D** to draw each card at full resolution
- **JavaScript** for text layout and JPG export, with no libraries

## Changing the card

| To change | Look for in `index.html` |
|---|---|
| Greeting line | `Wishing you joy` |
| Designer credit | `const CREDIT` |
| University card colours | the `<select id="col">` options |
| Card sizes | `const SIZES` |

## Publishing with GitHub Pages

**Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.**
After a minute or two the site appears at the link above.

## Credits

Designed by **Devdatta Tare**, Gondwana University, Gadchiroli.

- The university name, logo and building photograph belong to their respective owners. Please do not reuse them without permission.
- Fonts: DM Serif Display, Noto Serif, Noto Serif Devanagari and Archivo Black (SIL Open Font License).
