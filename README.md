# Dynamic Island para Android

Aplicativo Android que simula a Dynamic Island do iPhone: uma pílula flutuante no topo da tela que mostra o ícone, o título e o texto das notificações, com animação de expandir e recolher.

## Requisitos

- Android Studio Hedgehog ou mais recente para desenvolvimento local.
- JDK 17.
- Android SDK Platform 34.
- Android 8.0 (API 26) ou superior no celular.

## Como executar no Android Studio

1. Baixe ou clone este repositório.
2. Abra a pasta `DynamicIsland` no Android Studio.
3. Aguarde a sincronização do Gradle.
4. Conecte um celular Android ou inicie um emulador com Android 8.0/API 26 ou superior.
5. Clique em Run (▶) para instalar e executar.
6. No aplicativo, conceda o acesso às notificações e a permissão para sobrepor outros apps. Depois, ative a opção **Ativar a Ilha**.

## Como baixar o APK pelo GitHub

Este repositório inclui uma automação do GitHub Actions que compila um APK de teste:

1. Envie o conteúdo deste projeto para um repositório GitHub.
2. Abra a aba **Actions** e selecione **Build Android APK**. Também é possível aguardar um envio para a branch `main`.
3. Quando a execução terminar com sucesso, abra a execução e procure a seção **Artifacts**.
4. Baixe `DynamicIsland-APK` e extraia o arquivo `app-debug.apk`.

### Criar uma Release pública

Para publicar o APK na área **Releases** do GitHub:

1. Crie e envie uma tag no formato `v1.0.0`.
2. O GitHub Actions compilará o aplicativo automaticamente.
3. Quando a compilação terminar, uma Release será criada com `app-debug.apk` anexado.

Exemplo de comandos, executados na pasta do projeto:

```bash
git tag v1.0.0
git push origin v1.0.0
```

> **Importante:** o fluxo atual gera um APK `debug`, assinado com a chave de depuração do Android. Ele serve para testes e distribuição inicial, mas não é a configuração ideal para publicação na Google Play. Para uma versão de produção, configure uma chave de assinatura privada e guarde-a em segurança, preferencialmente nos GitHub Secrets. Nunca envie o arquivo keystore ou suas senhas ao repositório.

## Como funciona

- `IslandNotificationListenerService`: recebe as notificações do sistema, mediante autorização especial do usuário.
- `IslandOverlayService`: desenha a janela flutuante por cima dos outros aplicativos e anima sua expansão/retração.
- `MainActivity`: tela para conceder as permissões e ligar/desligar a ilha.

## Permissões necessárias

1. **Acesso às notificações**: permite ler o conteúdo das notificações.
2. **Sobrepor outros apps**: permite desenhar a ilha por cima de outras telas.

As permissões são concedidas manualmente pelo usuário nas configurações do Android, abertas pelos botões do aplicativo.

## Personalizações

- Cores: `app/src/main/res/values/colors.xml`.
- Tempo até recolher: `AUTO_COLLAPSE_MS` em `IslandOverlayService.kt`.
- Tamanho da ilha: `COLLAPSED_WIDTH_DP`, `COLLAPSED_HEIGHT_DP` e `EXPANDED_HEIGHT_DP` em `IslandOverlayService.kt`.
- Quantidade de notificações na fila: condição `queue.size > 5` em `IslandOverlayService.kt`.

## Limitações conhecidas

- Alguns fabricantes, incluindo Xiaomi, Samsung e Motorola, podem exigir liberar a execução em segundo plano ou ajustar a otimização de bateria.
- O ícone exibido é o `smallIcon` fornecido pelo aplicativo que enviou a notificação.
- Ainda não há gestos avançados de deslizar para dispensar notificações; tocar na ilha expande ou recolhe seu conteúdo.
