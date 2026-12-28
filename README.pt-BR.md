<p align="center">
  <img src="images/banner.jpg" alt="Banner do Radar RSS Wear" width="100%" />
</p>

<h1 align="center">
  <img src="images/icon.jpg" alt="Ícone do Radar RSS Wear" width="38" align="absmiddle" />
  Radar RSS Wear
</h1>

<p align="center">
  <strong>Leitor RSS nativo em Wear OS para Samsung Galaxy Watch 7</strong><br/>
  App híbrido (independente e sincronizado com o celular) com Tile, Complicação, notificações com imagem e descoberta de feeds RSS.
</p>

<p align="center">
  <a href="README.md"><strong>🇺🇸 English</strong></a> ·
  <a href="README.pt-BR.md"><strong>🇧🇷 Português (BR)</strong></a>
</p>

<p align="center">
  <a href="https://github.com/dznass-cmd/RadarRSS-Wear/actions/workflows/build.yml"><img src="https://github.com/dznass-cmd/RadarRSS-Wear/actions/workflows/build.yml/badge.svg" alt="Status do Build" /></a>
  <img src="https://img.shields.io/badge/Wear%20OS-3%2B%20%7C%20API%2030--35-F97316?style=flat&logo=wearos&logoColor=white" alt="Wear OS" />
  <img src="https://img.shields.io/badge/Kotlin-2.1-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Wear-10B981?style=flat" alt="Jetpack Compose for Wear OS" />
  <img src="https://img.shields.io/badge/APK%20(perf)-~4.0%20MB-3B82F6?style=flat" alt="Tamanho do APK" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-zinc?style=flat" alt="Licença MIT" /></a>
</p>

---

Parte do ecossistema [**Radar RSS**](https://github.com/dznass-cmd/RadarRSS) — projetado para a tela AMOLED circular e a rolagem pela coroa/borda do **Samsung Galaxy Watch 7** (Wear OS 5 / One UI 6 Watch, compatível com Wear OS 3+ / API 30+).

## Prévia

<p align="center">
  <img src="images/screens-showcase.jpg" alt="Prévia das telas do Radar RSS Wear — Manchetes, Leitor Rápido e Tile" width="100%" />
</p>

<p align="center">
  <img src="images/features-notifications-discover.jpg" alt="Notificações com imagem e Descoberta de RSS no Radar RSS Wear" width="100%" />
</p>

<sub>*Imagens conceituais ilustrando o layout do app, miniaturas, leitor, Tile no mostrador, notificações com foto e menu de descoberta de RSS.*</sub>

## Recursos

- **Motor RSS Híbrido**
  - **Independente**: busca feeds RSS 2.0, RSS 1.0/RDF e Atom direto pelo Wi-Fi ou LTE usando 17 feeds padrão (`DefaultFeeds.kt`).
  - **Sincronização com o celular**: compatível com Google Play Services Wearable Data Layer (`WearDataListenerService` + `PhoneSyncManager`) para receber feeds, notícias, ajustes, favoritos e histórico de leitura do app Android [Radar RSS](https://github.com/dznass-cmd/RadarRSS) (`applicationId = com.dznasscmd.radarrss`).
- **Interface AMOLED Circular** (Jetpack Compose for Wear OS)
  - **Manchetes**: destaque para notícias urgentes, bolinha de não lida, fonte + tempo relativo, miniaturas leves via Coil (`RGB_565`, `44×44 dp`, downsample `96×96 px`) e atalhos rápidos para Filtrar / Atualizar / Ajustes.
  - **Categorias**: filtre por Brasil, Tech, IA, Mundo, Economia, Esportes, Cultura ou Salvas, além da chave **Apenas não lidas**.
  - **Leitura rápida**: resumo limpo com imagem de capa opcional, botão **Abrir no celular** (`RemoteActivityHelper`), favoritar e marcar como lida/não lida.
  - **Ajustes**: status do celular, sincronização manual, chave **Mostrar imagens**, controles de **Notificações** (pedido de permissão Android 13+), 8 cores de destaque do Radar RSS, troca de idioma **PT-BR / EN / Sistema** e limpar histórico de lidas.
- **Descobrir e Adicionar RSS (`DiscoverFeedsScreen`)**
  - Catálogo curado com **33+ feeds** (Brasil, Tech, IA e Mundo) para adicionar ou remover com um toque.
  - Adicione qualquer **domínio ou URL de feed** usando a entrada nativa do relógio (ditado por voz, teclado ou **Digitar no celular**).
  - Auto-descoberta (`RssDiscoveryEngine.kt`) verifica XML direto, tags HTML `<link rel="alternate">` e caminhos comuns (`/feed/`, `/rss.xml`, `/rss`, `/atom.xml`, `/feed.xml`).
  - Pause/ative feeds padrão, remova feeds personalizados ou restaure os padrões quando quiser.
- **Notificações com Imagem e Segundo Plano**
  - `WatchNotificationHelper` exibe alertas `BigPictureStyle` (quando imagens estão ativadas) com seed silencioso na primeira abertura, deduplicação e limite anti-spam (máx. 2 alertas por checagem).
  - `FeedRefreshWorker` verifica os feeds a cada 30 minutos com notificações ativadas (somente com rede e bateria não baixa), além de alertas instantâneos quando o celular envia novidades via Bluetooth.
- **Bloco / Tile no Mostrador (`RadarTileService`)**
  - Exibe as 3 últimas manchetes e o contador de não lidas ao deslizar o mostrador, abrindo o artigo direto no leitor e com botão de atualização manual (`↻`).
- **Complicação no Mostrador (`RadarComplicationService`)**
  - Suporta `SHORT_TEXT` (contador de não lidas + ícone do radar) e `LONG_TEXT` (última manchete não lida + contador).
- **Otimizado para o Galaxy Watch 7**
  - APK **`perf` minificado com R8 (~4.0 MB)**, recursos enxutos e perfil ART AOT (`androidx.profileinstaller`).
  - Modelos `@Immutable` no Compose, zero overdraw de `Vignette`, rolagem rotativa `RotaryScrollableDefaults.behavior`, I/O fora da main thread e debounce no IPC do Tile/Complicação.
- **Localização Bilíngue**: Português do Brasil (`values-pt-rBR/strings.xml`) e Inglês (`values/strings.xml`).

## Instalar no Samsung Galaxy Watch 7

Baixe o arquivo **`Radar-RSS-Wear-<versão>-perf.apk`** mais recente em [**Releases**](https://github.com/dznass-cmd/RadarRSS-Wear/releases) ou em [**Actions → Artifacts**](https://github.com/dznass-cmd/RadarRSS-Wear/actions).

1. No relógio: **Configurações → Sobre o relógio → Informações do software → toque 7 vezes em Versão do software** para ativar as Opções do desenvolvedor.
2. Abra **Configurações → Opções do desenvolvedor → Depuração ADB** e ative a **Depuração sem fio**.
3. Instale na mesma rede Wi-Fi:
   - **Pelo celular Android (sem PC)**: use **Wear Installer 2** ou **Bugjaeger**, conecte com IP/porta/código do relógio e selecione o APK baixado.
   - **Pelo computador (`adb`)**:
     ```bash
     adb pair <ip-do-relogio>:<porta-pareamento> <codigo>
     adb connect <ip-do-relogio>:<porta-conexao>
     adb install -r Radar-RSS-Wear-0.2.1-perf.apk
     ```
4. Adicione o Tile **Radar RSS Manchetes** e a Complicação **Radar RSS Não Lidas** pelo editor de mostradores ou pelo app Galaxy Wearable.
5. *(Opcional)* Abra **Ajustes → Notificações** no app do relógio para ativar os alertas e conceder a permissão.

> **Dica**: se estiver migrando de um APK `debug` antigo assinado com outra chave, desinstale `com.dznasscmd.radarrss` do relógio antes. Para sincronização Bluetooth celular ↔ relógio em produção, os dois APKs precisam ser assinados com o mesmo keystore.

## Compilar e Testar

Requisitos: **JDK 17+** (o CI usa JDK 21) e **Android SDK 35**.

```bash
./gradlew testDebugUnitTest      # Executa os testes unitários
./gradlew assemblePerf           # Gera o APK otimizado com R8 (~4.0 MB, debug-signed)
./gradlew assembleDebug          # Gera o APK debug
```

APK otimizado gerado em:
`app/build/outputs/apk/perf/app-perf.apk`

Para builds release assinados, configure `~/.config/RadarRSS/signing.properties`, `signing.properties` ou as variáveis `RADARRSS_STORE_FILE`, `RADARRSS_STORE_PASSWORD`, `RADARRSS_KEY_ALIAS` e `RADARRSS_KEY_PASSWORD`.

## Contrato Wearable Data Layer

Usado para sincronização com o app Android [Radar RSS](https://github.com/dznass-cmd/RadarRSS) (`WearSyncPlugin.java` / `src/services/wearSyncService.ts`).

| Caminho | Tipo | Direção | Payload |
| --- | --- | --- | --- |
| `/radarrss/feeds` | DataItem (`payload_json`) | Celular → Relógio | Array de `{id, title, url, category, icon, active}` |
| `/radarrss/articles` | DataItem ou Message | Celular → Relógio | Array de `{id, title, link, snippet/contentSnippet, pubDate, timestamp, sourceId, sourceName, sourceCategory, author, imageUrl, isBreaking}` |
| `/radarrss/settings` | DataItem (`payload_json`) | Celular → Relógio | `{accentColor, breakingKeywords, language, showImages, notificationsEnabled, notifyAllHeadlines}` |
| `/radarrss/bookmarks` | DataItem (`payload_json`) | Celular → Relógio | Array de IDs favoritados |
| `/radarrss/read_ids` | DataItem (`payload_json`) | Celular → Relógio | Array de IDs lidos |
| `/radarrss/request_sync` | Message | Relógio → Celular | Bytes vazios |
| `/radarrss/toggle_bookmark` | Message | Relógio → Celular | `{id, bookmarked}` |

## Estrutura do Projeto

```text
app/src/main/java/com/dznasscmd/radarrss/wear/
├── MainActivity.kt               # Navegação, deep-links e idioma em tempo de execução
├── RadarWearApp.kt               # Configuração do Coil e agendamento do worker
├── complication/                 # Complicação do mostrador (SHORT_TEXT / LONG_TEXT)
├── data/                         # DefaultFeeds, FeedCatalog, RssXmlParser, RssFetcher, RssDiscoveryEngine, RadarCacheStore
├── model/                        # WatchFeed, WatchArticle, WatchSettings, WatchUiState (@Immutable)
├── notifications/                # WatchNotificationHelper (BigPictureStyle) e FeedRefreshWorker
├── sync/                         # DataLayerContract, PhoneSyncManager, WearDataListenerService
├── tile/                         # RadarTileService e WatchSurfaceUpdater
└── ui/                           # RadarWearViewModel, tema AMOLED e telas (Home, Categories, Discover, Article, Settings)
```

## Licença

Licenciado sob a [Licença MIT](LICENSE). Copyright (c) 2026 dznass-cmd.
