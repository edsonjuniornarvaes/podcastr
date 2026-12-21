<h1 align="center">Podcastr</h1>

<p align="center">
  <img alt="Podcastr" src="public/logo.svg" width="220" />
</p>

<p align="center">
  <img alt="NLW 05" src="https://img.shields.io/static/v1?label=NLW&message=05&color=8257E5&labelColor=000000" />
  <img alt="Next.js 16" src="https://img.shields.io/static/v1?label=Next.js&message=16.5.3&color=000000&labelColor=8257E5" />
  <img alt="React 19" src="https://img.shields.io/static/v1?label=React&message=19.3.1&color=000000&labelColor=8257E5" />
</p>

Aplicação web para listar e reproduzir episódios de podcast, com player
persistente enquanto você navega entre a home e a página de cada episódio.

> **Status: projeto de estudo.** O Podcastr foi construído durante a
> **Next Level Week #05 (NLW 05), da Rocketseat**, em 2021. Não é um produto
> em produção: não há autenticação, banco de dados real nem backend próprio.
> Os episódios vêm de uma API fake local (`db.json`, servida pelo
> json-server) e os áudios e thumbnails são arquivos externos de exemplo
> hospedados no Google Cloud Storage. Em dezembro de 2026 as dependências
> foram atualizadas para as versões atuais compatíveis (ver
> [Tecnologias](#tecnologias)) e o build foi validado, sem mudar o visual nem
> o comportamento do projeto original.

## Funcionalidades

- **Home (`/`)** — busca até 12 episódios ordenados do mais recente para o
  mais antigo, mostra os 2 últimos em "Últimos lançamentos" e o restante em
  tabela ("Todos episódios"), com thumbnail, integrantes, data e duração.
  O `db.json` atual tem 10 episódios do Faladev.
- **Página do episódio (`/episodes/[slug]`)** — thumbnail, integrantes, data,
  duração, descrição e botão para tocar o episódio. Os 2 episódios mais
  recentes são pré-gerados no build; os demais são gerados sob demanda
  (`fallback: "blocking"`).
- **Player fixo** (presente em todas as páginas, via contexto React):
  - play/pause, episódio anterior e próximo;
  - modo aleatório (shuffle) e repetição (loop);
  - barra de progresso arrastável (rc-slider) para avançar/voltar no áudio;
  - ao terminar um episódio, toca o próximo da lista automaticamente; no fim
    da lista, limpa o player;
  - tocar a partir da home monta a playlist com todos os episódios listados,
    na posição clicada.
- **Geração estática com revalidação (SSG + ISR)** — home revalida a cada 8
  horas e a página do episódio a cada 24 horas.
- **Header** com a data atual formatada em português (date-fns, locale
  `pt-BR`) e fontes Inter/Lexend carregadas no `_document`.

O layout original pode ser visto no
[Figma do NLW 05](https://www.figma.com/file/UwFEntsHpHYJlHNQAQr4gA/Podcastr/duplicate)
(é necessário ter conta no Figma).

## Tecnologias

Versões declaradas no `package.json` após a atualização de dezembro de 2026:

| Pacote | Versão | Uso |
| --- | --- | --- |
| [Next.js](https://nextjs.org/) | `^16.5.3` | Framework (Pages Router, SSG/ISR, `next/image`, `next/link`) |
| [React](https://reactjs.org/) / React DOM | `^19.3.1` | Interface e estado do player (Context API) |
| [TypeScript](https://www.typescriptlang.org/) | `^7.1.2` | Tipagem (dev) |
| [axios](https://axios-http.com/) | `^1.22.0` | Cliente HTTP da API fake (`src/services/api.ts`) |
| [date-fns](https://date-fns.org/) | `^4.4.0` | Formatação de datas em `pt-BR` |
| [rc-slider](https://github.com/react-component/slider) | `^11.1.9` | Barra de progresso do player |
| [sass](https://sass-lang.com/) | `^1.109.0` | Estilos `.scss` e CSS Modules |
| [json-server](https://github.com/typicode/json-server) | `1.0.0-beta.15` (fixado) | API fake local a partir do `db.json` (dev) |
| `@types/node` / `@types/react` / `@types/react-dom` | `^24` / `^19.3.4` / `^19` | Tipos (dev) |

Observações da atualização:

- O **sass** ficou na linha 1.x porque o Next.js 16 declara
  `peerOptional sass@^1.3.0`; a 1.109.0 é a versão atual compatível.
- O **json-server** está fixado no beta atual (`1.0.0-beta.15`), usado só
  localmente em desenvolvimento. A query da API mudou em relação à v0:
  ordenação com `_sort=-published_at`, paginação com `_page`/`_per_page` e
  resposta paginada no formato `{ data: [...] }`. O servidor observa o
  `db.json` automaticamente (não existe mais a opção de delay `-d`).
- Ajustes mínimos de código para as APIs novas: `images.remotePatterns` no
  `next.config.js` (no lugar de `images.domains`), `next/link` sem `<a>`
  aninhado, `next/image` com `style={{ objectFit: "cover" }}`, imports
  nomeados do date-fns (`ptBR` de `date-fns/locale`), prop `styles` do
  rc-slider e `tsconfig.json` com `target: ES2022`,
  `moduleResolution: "bundler"` e `jsx: "react-jsx"`.

## Como rodar

### Pré-requisitos

- **Node.js >= 20.9** (exigência do Next.js 16; validado com Node 24)
- **npm** (os lockfiles `package-lock.json` e `yarn.lock` estão no repo)

### Passo a passo

A aplicação depende da API fake para gerar as páginas, então são **dois
processos**: primeiro o servidor de episódios, depois o app.

```bash
# 1. Clone e instale as dependências
git clone https://github.com/edsonjuniornarvaes/podcastr.git
cd podcastr
npm install

# 2. Terminal 1 — API fake (json-server) em http://localhost:3333
npm run server

# 3. Terminal 2 — app em modo desenvolvimento
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000). A API fake pode ser
conferida em [http://localhost:3333/episodes](http://localhost:3333/episodes).

> Se o `npm run server` não estiver rodando, o `npm run dev` e principalmente
> o `npm run build` falham, porque `getStaticProps`/`getStaticPaths` buscam
> os episódios na API durante a geração das páginas.

### Build de produção (local)

Com a API fake rodando no outro terminal:

```bash
npm run build   # gera as páginas estáticas (home + 2 episódios)
npm run start   # serve o build em http://localhost:3000
```

### Variável de ambiente

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `API_URL` | `http://localhost:3333/` | Base da API de episódios, lida em `src/services/api.ts`. É usada no servidor (geração estática), então defina-a antes do `build`/`dev` se a API estiver em outro endereço. |

Exemplo: `API_URL=https://minha-api.exemplo/ npm run build`

### Scripts

| Script | O que faz |
| --- | --- |
| `npm run dev` | Next.js em desenvolvimento (porta 3000) |
| `npm run build` | Build de produção (exige a API fake no ar) |
| `npm run start` | Serve o build de produção (porta 3000) |
| `npm run server` | json-server com o `db.json` na porta 3333, observando alterações |
| `npm run typecheck` | `tsc --noEmit` |

## API fake

O `db.json` tem uma única coleção, `episodes`, com 10 episódios. Cada item:

```json
{
  "id": "o-que-e-ui-ux",
  "title": "Faladev #25 | O que é UX/UI?",
  "members": "Dego Fernandes, Tiago Luchtenberg e ...",
  "published_at": "2020-12-04 13:00:00",
  "thumbnail": "https://storage.googleapis.com/.../design.jpg",
  "description": "<p>...</p>",
  "file": {
    "url": "https://storage.googleapis.com/.../design.m4a",
    "type": "audio/x-m4a",
    "duration": 3388
  }
}
```

Endpoints usados pelo app:

- `GET /episodes?_page=1&_per_page=12&_sort=-published_at` — lista paginada,
  mais recentes primeiro; o app lê o array em `data.data`.
- `GET /episodes/:id` — um episódio pelo `id` (slug).

Para adicionar um episódio de teste, basta incluir um item no `db.json` com
esse formato; o json-server recarrega sozinho e a home revalida no próximo
ciclo de ISR (ou reinicie o `dev`).

## Estrutura do projeto

```text
podcastr/
├── db.json                        # Episódios da API fake (json-server)
├── next.config.js                 # remotePatterns p/ thumbnails externas
├── package.json                   # Scripts e dependências
├── public/                        # Logo, favicon e ícones do player (SVG)
└── src/
    ├── components/
    │   ├── Header/                # Logo, slogan e data atual (pt-BR)
    │   └── Player/                # Player fixo: áudio, slider e controles
    ├── contexts/
    │   └── PlayerContext.tsx      # Estado global do player (playlist, shuffle, loop...)
    ├── pages/
    │   ├── _app.tsx               # Layout: Header + página + Player
    │   ├── _document.tsx          # Fontes (Inter/Lexend) e favicon
    │   ├── index.tsx              # Home (SSG/ISR, revalida em 8h)
    │   ├── home.module.scss
    │   └── episodes/
    │       ├── [slug].tsx         # Página do episódio (SSG/ISR, revalida em 24h)
    │       └── episode.module.scss
    ├── services/
    │   └── api.ts                 # Instância axios (API_URL ou localhost:3333)
    ├── styles/
    │   ├── app.module.scss        # Wrapper do layout
    │   └── global.scss            # Variáveis de cor, reset e responsivo
    └── utils/
        └── convertDurationToTimeString.tsx  # Segundos -> "hh:mm:ss"
```

### Fluxo de dados

1. No build (e nas revalidações), `getStaticProps` chama a API fake via
   axios, formata data/duração e entrega os episódios como props.
2. A home separa os 2 mais recentes dos demais; clicar em "play" chama
   `playList` do `PlayerContext` com a lista inteira e o índice clicado.
3. O `Player` lê o episódio atual do contexto, controla o elemento
   `<audio>` e sincroniza progresso, shuffle, loop e próximo/anterior.

## Limitações conhecidas

- Sem testes automatizados, autenticação ou backend real — é um projeto de
  estudo do NLW 05.
- A descrição do episódio é renderizada com `dangerouslySetInnerHTML` a
  partir do `db.json`; só é segura porque os dados são locais e conhecidos.
- Áudios e thumbnails dependem dos arquivos externos de exemplo; se saírem
  do ar, o player e as imagens param de carregar.
- O json-server v1 ainda é beta (versão fixada no `package.json`) e serve
  apenas para desenvolvimento local.

## Licença

Projeto de estudo desenvolvido durante a Next Level Week #05 da
[Rocketseat](https://rocketseat.com.br/). O README original citava licença
MIT, mas não há arquivo `LICENSE` neste repositório.
