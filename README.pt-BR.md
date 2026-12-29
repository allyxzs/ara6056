# Planejador de Árvores e Verde Urbano · ARA 6056

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6056/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6056/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Árvores e Verde Urbano logo">

**Mapa de árvores da rua e da praça.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Mapa de árvores da rua e da praça. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ande um quarteirão por vez e anote espécie, sombra e estado da calçada: o mapa cresce rua a rua, não de uma vez.
- Árvore mapeada é árvore que o bairro defende: marque também as covas vazias, são os pontos de plantio de amanhã.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo. Para decisões de saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60560> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Árvores a mapear** = `120.0`
- **Já mapeadas** = `30.0`
- **Mapeadas por semana** = `6.0`
- **Semanas de mapeamento** = `10.0`

Saídas:

- **Árvores que faltam mapear**: `90.0`
- **Necessário por semana**: `9.0`
- **Projeção de mapeadas**: `90.0`
- **Progresso do mapeamento (%)**: `25.0`

```console
$ ./bin/ara6056 demo
Urban Trees & Green Planner
{"agent": "ara6056", "name": "Urban Trees & Green Planner", "inputs": [120.0, 30.0, 6.0, 10.0], "result": [90.0, 9.0, 90.0, 25.0]}
$ ./bin/ara6056 calculate 120.0 30.0 6.0 10.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Rota | Descrição |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6056","port":60560}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Dias de coleta, ecopontos e manejo de árvores seguem os serviços da sua cidade: confira os horários oficiais antes de agir. Ande um quarteirão por vez e anote espécie, sombra e estado da calçada: o mapa cresce rua a rua, não de uma vez.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, exportar/importar local, página trilíngue, exemplo de acessibilidade - link de pulo, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## License

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
