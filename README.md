# Sol e Natal

Jogo 3D em blocos (voxel) criado para a minha filha e desenvolvido com apoio de IA, permitindo explorar uma piscina ensolarada de verão e uma praça iluminada de Natal, coletar 12 presentes e alternar trilhas instrumentais com *fade* suave.

## Demo
- **Jogar online:** https://effortless-moxie-623bfa.netlify.app/

## Funcionalidades
- Alternância rápida entre os modos **Sol** (Verão & Piscina) e **Natal** (Noite de Natal).
- Objetivo de coletar **12 presentes** com tela final comemorativa.
- Controles para **celular** (joystick, arrastar câmera, pular/subir/descer) e **computador** (`WASD`/setas, `Espaço`, `Shift`, `C`, `M` e mouse).
- Player de áudio com controle de volume, Play/Pause e *fade* na troca de faixa.
- Upload local de músicas (`.mp3` / `.wav`) separados para **Sol** e **Natal**, com *fallback* automático via Web Audio API (*Verão Instrumental*).
- Versão web *standalone* (HTML/CSS/JS com WebGL e Web Audio API), sem depender de Android Studio ou Gradle.

## Como executar
1. Acesse o link da **Demo** acima ou baixe/clone o repositório.
2. Abra `index.html` (ou `web/index.html`, conforme a estrutura da pasta) em um navegador moderno.
3. Clique em **Jogar** / **Play** (navegadores bloqueiam *autoplay* de áudio antes da interação do usuário).

## Arquitetura e Lições Aprendidas
- **Origem híbrida (Android -> Web):** o projeto nasceu como um aplicativo nativo Android (Kotlin / Gradle), o que exigia Android Studio e restringia o fluxo inicial de publicação ao ecossistema do Google Play Console.
- **Adaptação para Web standalone:** para facilitar o acesso no navegador sem instalar ferramentas pesadas, foi mantida uma versão *standalone* com WebGL e Web Audio API.
- **Áudio no navegador:** como navegadores bloqueiam *autoplay* e não carregam faixas comerciais automaticamente pelo nome, o player aceita arquivos locais (`.mp3` / `.wav`) com *fallback* via Web Audio API.
- **Publicação e visibilidade:** o fluxo de *preview* local (`file://`) não serve para compartilhar; a publicação exige hospedagem estática com acesso público (como o Netlify), cuidando para não expor segredos no código.

## Observações
- **Direitos autorais de áudio:** este repositório não distribui faixas comerciais protegidas; o carregamento de músicas fica a cargo do usuário via arquivo local.
- **Segurança:** não há chaves de API ou segredos *hardcoded* no código do cliente.
