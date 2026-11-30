# Payflow

See where every dollar of an Australian pay goes. Enter your salary, print a 1980s payslip, then follow the money.

Everything is calculated in your browser. Nothing you enter is saved or sent anywhere: there is no backend, no database and no cookies. The only outside request is Vercel Web Analytics, which counts page visits and never sees what you type.

## Run it locally

It's one HTML file. Open `index.html` in a browser, or serve the folder:

    npx serve .

## Deploy

    npx vercel --prod

Then turn on Web Analytics in the Vercel project settings.

## Notes

- Tax rules: 2026–27 Australian resident rates, Medicare levy and surcharge, HECS/HELP, 12% super guarantee, novated lease (statutory FBT formula). Estimates only, not financial advice.
- Income comparison: indicative 2026–27 projection from ATO Taxation statistics (table 16, 2015–16 to 2023–24).
- Code: MIT licence. Fonts: Doto, IBM Plex Mono and Libre Caslon Condensed, self-hosted under the SIL Open Font License (see `fonts/`).
