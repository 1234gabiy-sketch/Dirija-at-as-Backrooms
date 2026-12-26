# GAIA: Génese

Simulador de evolução microscópica no planeta Terra, em português europeu.

## Jogar

Abre `index.html` num navegador moderno. O site é estático e não precisa de build step, servidor de aplicação ou chaves de API. O pacote comprimido é carregado pelo navegador usando a API nativa `DecompressionStream`.

## Sistemas

- Seis biomas terrestres: Amazónia, recife de coral, tundra ártica, Atacama, floresta temperada e fontes hidrotermais.
- Vista microscópica animada com organismos, nutrientes e predadores.
- Evolução por mutações, reprodução, especiação, predação, fusão simbiótica e extinção.
- Intervenções do jogador: mutação dirigida, pulso nutritivo, introdução de predador, fusão, proteção do habitat, stress ambiental e isolamento de subpopulação.
- GAIA, uma inteligência ecológica local baseada em regras, que analisa a simulação e recomenda ações. Não usa um modelo remoto nem sensores reais.
- Indicadores do ecossistema, árvore evolutiva, registo de eventos, seleção de espécies, pausa, velocidade e gravação local.
- Layout responsivo para desktop e telemóvel.

## Ficheiros

`index.html` é o carregador do jogo. Os ficheiros `payload-1.txt`, `payload-2.txt` e `payload-3.txt` contêm o pacote comprimido. A versão legível do código está incluída no ZIP do projeto.

## Publicar

Publicar a pasta `gaia-genese` como Static Site no Render, com build command vazio e publish path `.`.
