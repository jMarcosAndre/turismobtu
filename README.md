# Turismo Botucatu

Aplicativo Android para turistas e moradores conhecerem os pontos turísticos de Botucatu/SP, com mapa, categorias, favoritos e promoções de estabelecimentos locais.

## Funcionalidades

- Tela inicial com categorias de locais e ofertas promocionais
- Lista de pontos turísticos por categoria, com filtros
- Detalhe do local com descrição e imagens
- Mapa turístico com os pontos marcados (Google Maps)
- Favoritos salvos por usuário
- Conta de usuário com login (Firebase Authentication)
- Dados carregados do Firebase Realtime Database

## Tecnologias

Java, Android SDK, Material Design, Google Maps SDK, Firebase (Auth e Realtime Database), Glide

## Estrutura

O projeto Android está na pasta `turismobtu/`. As classes principais ficam em `app/src/main/java/com/curso/turismobtu/`, por exemplo `MainActivity`, `MapaTuristicoFragment`, `DetalheLocalActivity` e `FirebaseDataManager`.

## Como executar

Abrir a pasta `turismobtu/` no Android Studio, sincronizar o Gradle e rodar em um emulador ou dispositivo. É necessário um `google-services.json` válido do Firebase e uma chave da API do Google Maps.
