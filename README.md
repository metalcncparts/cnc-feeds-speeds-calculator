# CNC Feeds & Speeds + Tolerance Calculator

A free, single-file CNC machining calculator: spindle speed, feed rate and chip load for 9 common materials, an ISO 2768 general-tolerance helper, a shaft/hole fit checker, and a material weight estimator. Works fully offline — no dependencies, no sign-up.

Built by [Gazfull — precision CNC machining](https://www.metalcncparts.com/). Choosing a material? See the [CNC materials guide](https://www.metalcncparts.com/materials/).

## Suggested repository settings

- **Repository name:** `cnc-feeds-speeds-calculator`
- **Description:** Free CNC feeds & speeds calculator (RPM, feed rate, chip load) with ISO 2768 tolerance helper, shaft/hole fit checker and material weight estimator. Single HTML file, works offline.
- **Topics:** `cnc`, `machining`, `feeds-and-speeds`, `calculator`, `iso-2768`, `manufacturing`, `cnc-machining`
- **Homepage:** the GitHub Pages URL (below), or https://www.metalcncparts.com/

## Features

- **Feeds & speeds calculator** — 9 materials (6061 & 7075 aluminum, 304 & 316L stainless, C360 brass, C110 copper, Grade 5 titanium, PEEK, mild steel), tool diameter, flute count, roughing/finishing. Outputs spindle RPM, feed rate, chip load per tooth and the surface speed used, with the formulas shown.
- **Metric/imperial toggle** — mm ↔ inch tool diameter, mm/min ↔ IPM feed, m/min ↔ SFM surface speed.
- **Typical cutting-speed table** — published starting ranges per material (carbide end mills), shown in the UI.
- **ISO 2768 tolerance helper** — nominal dimension + class (f/m/c/v) → allowable deviation and acceptable size range.
- **Shaft/hole fit checker** — hole and shaft size ranges → clearance / transition / interference result with the clearance range.
- **Material weight estimator** — volume (cm³) × density → mass in g, kg and lb.
- **Fully offline** — one self-contained `index.html`; no external CSS, JS, fonts or CDNs. Responsive layout for phone and desktop.

## Deploy with GitHub Pages (5 steps)

1. Create a new public GitHub repository (e.g. `cnc-feeds-speeds-calculator`) and upload `index.html` and this `README.md` to the repository root.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to "Deploy from a branch".
4. Choose branch **main** and folder **/ (root)**, then click **Save**.
5. Wait ~1 minute, then open `https://<your-username>.github.io/cnc-feeds-speeds-calculator/` — the calculator is live. (Optional: add this URL as the repository's Website in the About section.)

## Sample calculations (validated)

The calculator's core JavaScript was executed in Node.js and checked against independent hand calculations — all matched exactly.

| Case | Inputs | Surface speed | RPM | Chip load | Feed rate |
|---|---|---|---|---|---|
| 1 | 6061 aluminum, Ø6 mm, 2 flutes, roughing | 250 m/min (820 SFM) | 13,263 | 0.072 mm/tooth | 1,910 mm/min (75.19 IPM) |
| 2 | 304 stainless, Ø10 mm, 4 flutes, finishing | 160 m/min (525 SFM) | 5,093 | 0.035 mm/tooth | 713 mm/min (28.07 IPM) |
| 3 | Grade 5 titanium, Ø3 mm, 4 flutes, roughing | 60 m/min (197 SFM) | 6,366 | 0.012 mm/tooth | 306 mm/min (12.03 IPM) |

Formulas: `RPM = (Vc × 1000) / (π × D)` · `Feed = RPM × flutes × chip load` · `SFM = Vc × 3.281` · `IPM = mm/min ÷ 25.4`

Tolerance / fit / weight checks:

- ISO 2768: 25 mm, class m → ±0.2 mm (24.8–25.2 mm); 100 mm, class f → ±0.15 mm (99.85–100.15 mm).
- Fit checker: hole 10.000–10.020 with shaft 9.980–9.990 → clearance fit (0.010–0.040 clearance); hole 10.000–10.010 with shaft 10.015–10.030 → interference fit (−0.030 to −0.005).
- Weight: 10 cm³ of 6061-T6 (2.70 g/cm³) → 27.0 g; 10 cm³ of Grade 5 titanium (4.43 g/cm³) → 44.3 g.

## Disclaimer

All cutting speeds, chip loads and densities are typical published **starting points** for carbide tooling and must be verified against your tool manufacturer's recommendations, machine capability, workholding and material condition before production use. Reduce surface speed by 30–50% for HSS tools, long tool overhang or unstable setups. This tool is provided as-is, without warranty; Gazfull accepts no liability for results obtained from these starting values.

## License

Free to use and share. If you fork it, a link back to [metalcncparts.com](https://www.metalcncparts.com/) is appreciated.
