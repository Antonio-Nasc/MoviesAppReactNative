# Movies App

Aplicativo mobile em React Native (CLI) que lista filmes usando a API do [The Movie Database (TMDB)](https://www.themoviedb.org/), organizado em camadas para separar regras de negócio, acesso a dados e interface.

## Funcionalidades

- Filmes em cartaz, populares, mais bem avaliados e próximos lançamentos
- Carregamento de mais páginas na lista de populares
- Tela de detalhes com informações do filme e elenco

## Tecnologias

React Native 0.80, TypeScript, React Navigation, Axios e react-native-dotenv.

## Estrutura

```text
src/
├── config/          # adapters HTTP e helpers
├── core/            # entidades e casos de uso
├── infrastructure/  # interfaces da API e mappers
└── presentation/    # telas, componentes, hooks e navegação
```

## Como executar

Pré-requisitos: Node.js 18+, o [ambiente do React Native](https://reactnative.dev/docs/set-up-your-environment) configurado e uma chave da API do TMDB.

```bash
git clone https://github.com/Antonio-Nasc/MoviesAppReactNative.git
cd MoviesAppReactNative
npm install
cp .env.template .env
```

Preencha `THE_MOVIE_DB_KEY` no `.env` e execute:

```bash
npm start
npm run android
```

No iOS, rode `bundle install` e `bundle exec pod install` (dentro de `ios/`) antes de `npm run ios`.

> Este produto usa a API do TMDB, mas não é endossado nem certificado pelo TMDB.
