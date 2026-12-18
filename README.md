# ARA 1679 · Carbon Footprint Lab

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Estimates a household carbon footprint from electricity, driving and flights, with an honest low–high range instead of false precision.

## What it does

Factors: 0.42 kg/kWh, 0.19 kg/km, 250 kg/flight; range is ±30%.

- Electricity use (kWh/month): `300`
- Car distance (km/month): `800`
- Flights per year (flights): `2`

Demo inputs `[300, 800, 2]` → **Estimated footprint = 3836 kg CO2e/year**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Run it

```sh
make serve   # http://127.0.0.1:16790
./bin/ara1679 demo
./bin/ara1679 calc exemplo/entrada.json
./bin/ara1679 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1679","porta":16790}` · `GET /api/demo` · `POST /api/calc` with `{"x":…,"y":…,"z":…}`.

## Tests

```sh
make check   # tests + demo + grafico diff + example
```
Tests cover the core formula, the trilingual page (EN/PT/ES dictionaries with identical keys, selector, saved preference) and the three READMEs.

## Privacy

Local-first and private: binds only to `127.0.0.1:16790`, standard library only, zero dependencies, no CDN, no telemetry, no account. The demo is deterministic and offline (fixed reference date 2026-12-18, fictional inputs).

## Honest limits

Educational estimate only — it does not replace official inventories or professional advice. Simplified educational model — inputs are not validated against real instruments and results carry the uncertainty of the stated factors.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
