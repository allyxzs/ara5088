# Guia de Aquarela Ilustrada · ARA 5088

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5088/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5088/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Aquarela Ilustrada logo">

**Guia interativo de aquarela ilustrada com orientações educativas, mitos e verdades e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de aquarela ilustrada com orientações educativas, mitos e verdades e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ensine o primeiro passo desenhável, não o filme inteiro: quem chega aprende terminando um quadro bem feito, com o guia aberto ao lado da mesa.
- Aquarela planeja de trás para frente: preserve os brancos primeiro, vele do claro ao escuro e pare uma camada antes de achar que precisa.
- Progresso é informação, não pressão: uma semana de desenho mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre suas páginas, cenas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:50880> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas a aprender (ilustrações em aquarela)** = `26.0`
- **Temas já cobertos** = `6.5`
- **Temas por semana** = `1.0`
- **Semanas de estudo** = `8.0`

Saídas:

- **Temas restantes**: `19.5`
- **Necessário por semana**: `2.44`
- **Projeção de cobertos**: `14.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5088 demo
Illustrated Watercolour Guide
{"agent": "ara5088", "name": "Illustrated Watercolour Guide", "inputs": [26.0, 6.5, 1.0, 8.0], "result": [19.5, 2.44, 14.5, 25.0]}
$ ./bin/ara5088 calculate 26.0 6.5 1.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5088","port":50880}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e obras protegidas só em trechos curtos com crédito, sem redistribuir. Respeite direitos autorais: obras protegidas só em trechos curtos com crédito, sem redistribuir; desenhe e publique obra sua ou licenciada para você. Aquarela planeja de trás para frente: preserve os brancos primeiro, vele do claro ao escuro e pare uma camada antes de achar que precisa.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (50xx · Animação, Quadrinhos & Ilustração).
