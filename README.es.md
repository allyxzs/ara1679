# ARA 1679 · Laboratorio de Huella de Carbono

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Estima la huella de carbono del hogar desde electricidad, coche y vuelos, con un rango honesto mínimo–máximo en vez de falsa precisión.

## Qué hace

Factores: 0,42 kg/kWh, 0,19 kg/km, 250 kg/vuelo; rango de ±30%.

- Consumo de electricidad (kWh/month): `300`
- Distancia en coche (km/month): `800`
- Vuelos por año (flights): `2`

Entradas de la demo `[300, 800, 2]` → **Huella estimada = 3836 kg CO2e/year**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Cómo ejecutarlo

```sh
make serve   # http://127.0.0.1:16790
./bin/ara1679 demo
./bin/ara1679 calc exemplo/entrada.json
./bin/ara1679 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1679","porta":16790}` · `GET /api/demo` · `POST /api/calc` con `{"x":…,"y":…,"z":…}`.

## Pruebas

```sh
make check   # pruebas + demo + diff del gráfico + ejemplo
```
Las pruebas cubren la fórmula central, la página trilingüe (diccionarios EN/PT/ES con claves idénticas, selector, preferencia guardada) y los tres README.

## Privacidad

Local y privado: escucha solo en `127.0.0.1:16790`, solo biblioteca estándar, cero dependencias, sin CDN, sin telemetría, sin cuenta. La demo es determinista y offline (fecha de referencia fija 2026-12-18, entradas ficticias).

## Límites honestos

Estimación educativa — no sustituye inventarios oficiales ni asesoramiento profesional. Modelo educativo simplificado — las entradas no se validan contra instrumentos reales y los resultados llevan la incertidumbre de los factores declarados.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
