# ESG Sales Report Generator

A web app for Exotic Snack Guys franchisees to generate Square-style monthly sales reports.

## Setup (one time)

1. Create a new GitHub repository (e.g. `esg-sales-report`)
2. Upload `index.html` to the repo
3. Go to **Settings → Pages → Source → main branch → / (root)**
4. Your app will be live at `https://YOUR_USERNAME.github.io/esg-sales-report`

## Usage

1. Share the GitHub Pages link with franchisees
2. Fill in location, period, gross sales, returns
3. Click **Look up** to auto-fill the tax rate
4. Click **Generate Report** → download PNG or PDF

## Adding new locations to the tax rate lookup

Edit `index.html` and find the `KNOWN_RATES` object. Add a new entry:

```js
'city name': { state: 6, stateLabel: 'Florida', county: 'County Name', countyRate: 1.0 },
```
