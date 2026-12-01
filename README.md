# Dynamic Island (Android)

App Android que simula a "Dynamic Island" do iPhone: uma pílula flutuante no topo da tela
que mostra o ícone, título e texto das suas notificações, com animação de expandir/retrair.

## Como funciona

- `IslandNotificationListenerService` — um `NotificationListenerService` que recebe todas
  as notificações do sistema (precisa de permissão especial, concedida manualmente pelo usuário).
- `IslandOverlayService` — um serviço em primeiro plano que desenha uma janela flutuante
  (`TYPE_APPLICATION_OVERLAY`) por cima de qualquer app, anima a expansão da ilha e enfileira
  até 5 notificações recentes.
- `MainActivity` — tela simples com dois botões (conceder as duas permissões) e um switch
  para ligar/desligar a ilha.

## Permissões necessárias

1. **Acesso às notificações** (`Settings.ACTION_NOTIFICATION_LISTENER_SETTINGS`) — permite
   ler o conteúdo das notificações.
2. **Sobrepor outros apps** (`Settings.ACTION_MANAGE_OVERLAY_PERMISSION`) — permite desenhar
   a ilha por cima de qualquer tela.

Ambas são concedidas manualmente pelo usuário dentro do próprio app (os botões já abrem a
tela certa do sistema).

## Como abrir e rodar

1. Abra a pasta `DynamicIsland` no **Android Studio** (Hedgehog ou mais recente).
2. Deixe o Android Studio sincronizar o Gradle (ele gera o `gradlew`/wrapper automaticamente
   se ainda não existir, usando a versão definida em `gradle/wrapper/gradle-wrapper.properties`).
3. Conecte o celular (ou use um emulador com Android 8.0+/API 26, que é o `minSdk`) e rode o
   app com o botão ▶.
4. No app: toque nos dois botões para conceder as permissões, depois ative o switch "Ativar a Ilha".
5. Mande uma notificação de teste (WhatsApp, e-mail etc.) e observe a ilha expandir no topo.

## Como subir isso para o GitHub

No terminal, dentro da pasta `DynamicIsland`:

```bash
git init
git add .
git commit -m "Primeiro commit: Dynamic Island para Android"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/dynamic-island-android.git
git push -u origin main
```

Troque `SEU_USUARIO` pelo seu usuário do GitHub e crie antes o repositório vazio em
github.com/new (sem README, para não dar conflito).

## Personalizações fáceis

- Cores da ilha: `app/src/main/res/values/colors.xml`.
- Tempo até a ilha recolher sozinha: constante `AUTO_COLLAPSE_MS` em `IslandOverlayService.kt`.
- Tamanho da pílula (fechada/aberta): constantes `COLLAPSED_WIDTH_DP`, `COLLAPSED_HEIGHT_DP`,
  `EXPANDED_HEIGHT_DP` em `IslandOverlayService.kt`.
- Quantidade de notificações guardadas na fila: `if (queue.size > 5)` em `IslandOverlayService.kt`.

## Limitações conhecidas

- Em alguns fabricantes (Xiaomi, Samsung, e também Motorola em certos casos) é preciso liberar
  manualmente "Executar em segundo plano" / desativar a otimização de bateria para o serviço
  não ser encerrado pelo sistema.
- O ícone mostrado é o `smallIcon` que cada app define na notificação; alguns apps enviam um
  ícone monocromático simples (isso é do próprio Android, não do nosso app).
- Não há swipe-to-dismiss nem gestos avançados ainda — toque na ilha expande/recolhe.
