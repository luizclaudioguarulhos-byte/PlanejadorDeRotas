# Planejador de Rotas (Android)

App Android do **Planejador de Rotas** — planejador de rotas com várias paradas,
no estilo do Spoke (ex-Circuit). O app abre uma página local (WebView) que funciona
sem servidor: os mapas e a busca de endereços usam serviços públicos gratuitos
(OpenStreetMap / Nominatim / OSRM) e as rotas ficam salvas só no celular.

## O que o app faz

- Criar rotas com nome e salvar/carregar/excluir rotas no aparelho.
- Definir o ponto de partida por endereço digitado ou pela localização atual (GPS).
- Adicionar paradas digitando o endereço, com sugestões automáticas.
- Botão **Otimizar rota**: reordena as paradas pelo menor caminho (OSRM) e mostra
  a distância, o tempo estimado e quantos km foram economizados.
- Mapa interativo com pinos numerados e a linha da rota.
- Lista de paradas: reordenar (para cima/para baixo), marcar como feita, remover.
- Botões de navegação por parada e para a rota toda: abrem o **Google Maps** ou o
  **Waze** (no app externo, não dentro do Planejador).

Sem login, sem Firebase, sem backend. É preciso estar com a internet ligada para
carregar o mapa, buscar endereços e calcular a rota.

## Como gerar o APK (GitHub Actions)

1. No GitHub, crie um repositório novo chamado **PlanejadorDeRotas**
   (conta: `luizclaudioguarulhos-byte`).
2. Envie **todos os arquivos deste projeto** para o repositório (pela página do
   GitHub: *Add file → Upload files*), mantendo as pastas como estão.
   Importante: não esquecer a pasta `.github/workflows/` nem a pasta `gradle/`.
3. Abra a aba **Actions** do repositório. O workflow **Build APK** roda
   automaticamente após o envio (ou toque em *Run workflow*).
4. Quando terminar (sinal verde), abra a execução, baixe o artefato
   **planejador-de-rotas-debug** e extraia o `app-debug.apk`.
5. Envie o APK para o celular e instale. Na primeira instalação o Android pode
   pedir para permitir a instalação a partir do navegador/gerenciador de arquivos.

## Detalhes técnicos

- Pacote: `com.luiz.planejadorrotas`
- Nome do app: Planejador de Rotas
- Linguagem: Kotlin, app de tela única (WebView) carregando `assets/index.html`
- minSdk 24 (Android 7.0) · targetSdk 34 · Java 17
- Permissões: INTERNET, ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION
- Build: Gradle 8.5 + Android Gradle Plugin 8.2.2 (wrapper incluído)
- O workflow usa o Android SDK **pré-instalado no runner** do GitHub Actions;
  não usa `android-actions/setup-android` com o pacote `tools` (obsoleto).
