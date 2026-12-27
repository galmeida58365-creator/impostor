# Impostor

Jogo do impostor pra jogar com a galera, passando um celular só ou online (cada um no seu).

- Configure jogadores, número de impostores, tipos de palavra, dica pro impostor e tempo de discussão
- Cada um arrasta a carta pra cima pra ver a palavra (ou descobrir que é o impostor)
- Modo online: sala com código de 4 letras, chat, votação em cada celular e tempo extra se o impostor não for pego

## Baixar o APK
Vá em **Releases** (lado direito da página do repositório) e baixe o `Impostor.apk` mais recente.

O APK é gerado automaticamente pelo GitHub Actions a cada mudança na branch `main`.

## Mudar o jogo
O jogo todo está em `app/src/main/assets/index.html`. Edite, faça commit, e um APK novo sai sozinho. Aumente o `versionCode` em `app/build.gradle` a cada versão.

## Modo online
Usa o Firebase Realtime Database. As regras do banco estão em `firebase-regras.json`.
