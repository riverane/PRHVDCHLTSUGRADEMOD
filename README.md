# Clean Sheet: Converting Half of Selected 230 kV Towers to DC

This is the static HTML version of the study deck (24 slides). It has no build step: open `index.html` in a browser, or publish it with GitHub Pages.

The study looks at four existing 230 kV corridors in Puerto Rico. On each one, one circuit is turned into a DC link and the other stays AC with new HTLS wire. The aim is that the north-east stays lit when the island splits, can be restarted from the south, and the south has room for new generation. The deck covers the case that scored 85:

- Aguirre–Aguas Buenas
- AES–Sabana Llana
- Costa Sur–Manatí
- Costa Sur–Aguirre

That case costs about $2.24 billion including the grid-strength premise. Financed with a GRIP grant and a DOE Energy Dominance Financing loan, it pays back in about 10 years.

**This is a study model, not for performance.** © Options PSC Consultants.

## Publish on GitHub Pages

1. Create a repository (for example `pr-clean-sheet-dc-deck`) and upload every file in this folder. Keep the `assets` folder and the hidden `.nojekyll` file.
2. In the repository, open **Settings → Pages**. Set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, and save.
3. After a minute the deck is live at `https://<your-user>.github.io/<repository>/`.

## Presenting

- **Next slide:** Right arrow, Space or Enter.
- **Previous slide:** Left arrow or Backspace.
- **First or last slide:** Home or End.
- **Full screen:** press `f`.
- **Phone or tablet:** swipe left or right.
- **Open a given slide:** each slide has its own address. Add `#5` to the URL to open slide 5.
- **Make a PDF:** print from Chrome with **Background graphics** on. Each slide prints as one page.

The deck's speaker notes are kept in each slide's `<aside>` element. They are hidden on screen and in print.

## Contents

| Pages | Section |
| --- | --- |
| 1–5 | Cover, key terms, executive summary, proven technology (precedents), the plan on one page |
| 6–16 | Why it is needed, the four corridors on a map, conversions, HTLS, equipment, grid strength (condensers), roadmap Stage 0–3, stage gates, how the plan was tested, why half-tower, why not full DC |
| 17–22 | Savings, payback with federal financing, cost allocation and benefit spread, ratepayer impact in ¢/kWh over 35 years with SAIDI/SAIFI/CAIFI, contracting and financing, economic gains |
| 23–24 | Next steps, seismic risk |

## Files

- `index.html`: all the slides, the layout code and the navigation.
- `deck.css`: the deck's styles.
- `assets/logo-black.png` and `assets/logo-white.png`: the logo for light and dark slides.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

The fonts are Rubik and Public Sans, loaded from Google Fonts. Without a connection the browser uses Arial.

## Basis and caveats

- **Model:** a steady-state AC load flow with every single outage, a one-area island-split frequency model (58.5 Hz limit) and a short-circuit screen. Dynamic (EMT) studies are still needed.
- **Prices:** Puerto Rico prices, taken as the mainland basis × 1.3. Converters are priced at $300/kW per station. Condenser prices come from Terna's 2025 order, plus an allowance for the vacuum flywheels.
- **Financing:**
  - A GRIP (SPARK) grant covers half of the HTLS work.
  - A DOE loan covers 80% of the rest at Treasury + 0.375%, and equity covers 20%. The blended cost of capital is about 7.2%.
  - Both the grant and the loan are assumed, not awarded.
- **Benefits:** expected values that assume one island-wide event every two years. They are not guarantees.
