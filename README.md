# Cotizador 3D — 3D Printing Quote Calculator

A free, installable web app to price 3D prints using **real costs**, not just filament. Built for small 3D printing businesses and makers.

**Use it here:** https://diegomgg22-dot.github.io/cotizador-3d/

> 🇲🇽 Calculadora gratuita para cotizar impresiones 3D con todos los costos reales. Se puede instalar en el celular y funciona sin internet.

## Features

- **Multi-part orders**: each part has its own material, grams, print hours and quantity.
- **Real costs**: filament (with purge/waste), electricity, printer wear, maintenance, labor (prep, post-processing, customer service), packaging, extras and failure risk.
- **Fees and taxes**: the suggested price covers marketplace commissions and taxes, so they don't eat your profit.
- **Market check**: enter the lowest and highest competitor prices to see where your price lands.
- **Custom final price**: set your own price (e.g., for personalized gifts) and see your real net profit.
- **Order history**: save quotes with client, date, status (quoted → delivered) and delivery date.
- **Copy quote**: one tap to copy a ready-to-send quote for WhatsApp or Instagram.
- **Installable (PWA)**: add it to your phone's home screen; it works offline.
- Light and dark mode. Your data stays in your browser — nothing is sent anywhere.

## Install on your phone

1. Open the link above in **Chrome** (Android) or **Safari** (iPhone).
2. Android: menu ⋮ → **Add to Home screen / Install app**. iPhone: Share → **Add to Home Screen**.
3. Open it from the icon like any other app.

## How the price is calculated

```
material   = grams × qty × (1 + waste%) × price_per_kg / 1000
power      = hours × watts / 1000 × kWh_rate
wear       = hours × printer_price / lifetime_hours
labor      = (prep + post-processing + customer service) × hourly_rate
risk       = (material + power + wear + maintenance) × failure%
cost       = material + power + wear + maintenance + labor + packaging + extras + risk
price      = cost × (1 + margin%) / (1 − commission% − tax%)   → rounded up
```

Default values (printer power, electricity rate, printer price, lifetime) are examples — adjust them once to your setup and they are remembered.

## Tech

Plain HTML, CSS and JavaScript in a single file — no frameworks, no build step. A service worker and web manifest make it an offline-capable PWA, hosted on GitHub Pages.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server
```

## License

MIT — free to use, modify and share.
