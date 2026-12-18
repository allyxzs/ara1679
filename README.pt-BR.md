# ARA 1679 · Laboratório de Pegada de Carbono

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="150" alt="logo">

> Estima a pegada de carbono doméstica a partir de eletricidade, carro e voos, com faixa honesta mínimo–máximo em vez de falsa precisão.

## O que faz

Fatores: 0,42 kg/kWh, 0,19 kg/km, 250 kg/voo; faixa de ±30%.

- Consumo de eletricidade (kWh/month): `300`
- Distância de carro (km/month): `800`
- Voos por ano (flights): `2`

Entradas da demo `[300, 800, 2]` → **Pegada estimada = 3836 kg CO2e/year**.

![print](assets/print.png)

![grafico](assets/grafico.svg)

## Como rodar

```sh
make serve   # http://127.0.0.1:16790
./bin/ara1679 demo
./bin/ara1679 calc exemplo/entrada.json
./bin/ara1679 grafico assets/grafico.svg
```

## API

`GET /api/health` → `{"ok":true,"agente":"ara1679","porta":16790}` · `GET /api/demo` · `POST /api/calc` com `{"x":…,"y":…,"z":…}`.

## Testes

```sh
make check   # testes + demo + diff do grafico + exemplo
```
Os testes cobrem a fórmula central, a página trilíngue (dicionários EN/PT/ES com chaves idênticas, seletor, preferência salva) e os três READMEs.

## Privacidade

Local e privado: escuta só em `127.0.0.1:16790`, só biblioteca padrão, zero dependências, sem CDN, sem telemetria, sem conta. A demo é determinística e offline (data de referência fixa 2026-12-18, entradas fictícias).

## Limites honestos

Estimativa educacional — não substitui inventários oficiais nem orientação profissional. Modelo educacional simplificado — as entradas não são validadas contra instrumentos reais e os resultados carregam a incerteza dos fatores declarados.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
