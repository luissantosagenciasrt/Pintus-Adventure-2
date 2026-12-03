# Pintus's Adventure

Projeto preparado para repositório GitHub e publicação como PWA.

## Arquivos principais
- `index.html`: jogo.
- `assets/capa.png`: capa de abertura enviada pelo criador.
- `icons/`: ícones para instalação no celular.
- `manifest.webmanifest`: informações do aplicativo instalável.
- `sw.js`: cache básico para abrir recursos já visitados offline.
- `capacitor.config.json` e `package.json`: base para empacotar como aplicativo Android com Capacitor.

## Publicar gratuitamente no GitHub Pages
1. Crie um repositório no GitHub.
2. Envie todos os arquivos e pastas deste ZIP para a raiz do repositório (não envie apenas o ZIP).
3. Abra **Settings > Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione **main** e **/(root)** e salve.
6. Aguarde o link do GitHub Pages aparecer.

## Instalar como aplicativo (PWA)
Depois de publicar em HTTPS, abra o link no Chrome do Android e use **Instalar app** ou **Adicionar à tela inicial**. A instalação como PWA não gera um APK separado.

## Gerar APK Android com Capacitor
É necessário Node.js e Android Studio em um computador:
1. Na pasta do projeto, execute `npm install`.
2. Execute `npx cap add android`.
3. Execute `npx cap sync android`.
4. Execute `npx cap open android`.
5. No Android Studio, gere o APK pelo menu **Build**.

> O ZIP está preparado como projeto web e contém a configuração inicial do Capacitor. O APK ainda precisa ser compilado no Android Studio.
