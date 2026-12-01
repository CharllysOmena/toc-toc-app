<div align="center">

<h1>Toc Toc <sub><sup>• •</sup></sub></h1>

**Confira uma vez. Siga em paz.**

Um checklist diário para aquilo que você sempre fica na dúvida (*tranquei a porta? desliguei o fogão?*), com lembretes na hora certa e confirmação por foto com **IA rodando no próprio aparelho**.

**Português (Brasil)** · [English](README.md)

![Flutter](https://img.shields.io/badge/Flutter-3.47-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.13-0175C2?logo=dart&logoColor=white)
![Plataformas](https://img.shields.io/badge/plataformas-Android%20%7C%20iOS-223B33)
![Estado](https://img.shields.io/badge/estado-BLoC%20%2B%20freezed-3E7C6C)
![IA](https://img.shields.io/badge/IA-YOLO--World%20%28LiteRT%29-3E7C6C)
![Testes](https://img.shields.io/badge/testes-24%20passando-3E7C6C)
![Analyzer](https://img.shields.io/badge/flutter%20analyze-0%20issues-3E7C6C)
![Pesquisa](https://img.shields.io/badge/pesquisa-model%20stealing-B3492E)

<img src="docs/screenshots/banner.png" alt="Toc Toc — checklist, conferência por foto e histórico mensal" width="100%">

</div>

## Sobre

Ao sair de casa, muita gente cai no mesmo ciclo: tranca a porta e, dois quarteirões depois, já não tem certeza se trancou. A memória de uma ação rotineira é fraca justamente *por ser* rotineira.

O Toc Toc transforma essas ações em um **momento consciente e registrado**:

- **Uma conferência, na hora certa.** Cada item tem um horário e os dias da semana em que se repete. Uma notificação local lembra você, e a conferência só pode ser registrada numa **janela de ±1 hora** em torno do horário, para que o registro signifique "conferi *agora*", e não "marquei ontem à noite".
- **Prova em vez de memória.** Para registrar, você tira uma foto. Um modelo **YOLO-World** rodando **no aparelho** (LiteRT) procura na imagem o objeto escolhido (chave, carteira, fogão, porta…). Sem servidor, sem upload: a foto nunca sai do celular.
- **A IA ajuda, não trava.** Se o modelo não encontrar o objeto, você pode **confirmar manualmente**. O histórico diferencia confirmações automáticas (✓) das manuais (✎).
- **Tranquilidade visível.** Um calendário mensal por item mostra em quais dias a conferência aconteceu.

> [!IMPORTANT]
> **O Toc Toc também é um laboratório de pesquisa em segurança.** Além de produto, o app foi construído para estudar **ataques de model stealing (roubo de modelo) e suas defesas** em IA on-device. Esta versão é a **linha de base sem defesas**: o modelo vai dentro do app sem nenhuma proteção. Veja [Pesquisa em segurança: model stealing](#pesquisa-em-segurança-model-stealing).

## Pesquisa em segurança: model stealing

Rodar o modelo no aparelho é o que mantém as fotos do usuário privadas, mas também entrega o próprio modelo a qualquer pessoa que instale o app. O Toc Toc foi pensado para explorar esse trade-off, uma área de interesse pessoal de pesquisa.

**Estado atual: linha de base sem defesas.** Nesta versão, o modelo está totalmente exposto:

- `yoloworld.tflite` (≈25 MB) é empacotado como um asset comum do Flutter. No APK de release ele fica em `assets/flutter_assets/assets/models/yoloworld.tflite` e é **idêntico byte a byte** ao arquivo deste repositório: sem criptografia, sem ofuscação, sem verificação de integridade.
- `labels.txt` vai junto em texto puro, revelando as 22 classes e seus índices de saída.
- O pré e o pós-processamento (letterbox 416×416, escalas, limiares, NMS) estão em código Dart legível, então um modelo copiado pode ser reutilizado como está.

Isso é intencional: uma linha de base sem defesas é o ponto de referência contra o qual cada defesa é medida.

**Roadmap**

1. **Linha de base (esta versão):** documentar a superfície de ataque de um modelo distribuído sem defesas.
2. **Estudo de extração:** um projeto complementar (por enquanto em repositório privado) documenta como o modelo pode ser retirado quando não há defesas.
3. **Defesas, uma de cada vez:** adicionar camadas de proteção ao app (por exemplo, criptografia do asset, ofuscação, verificação de integridade em runtime, armazenamento de chaves em hardware, watermarking do modelo), cada uma acompanhada da documentação de como pode ser contornada e a que custo para o atacante.
4. **Uso acadêmico:** consolidar os resultados de defesa versus ataque como material para um futuro mestrado.

A premissa que guia o projeto: hoje **não existe catalogado nenhum método que proteja 100% um modelo rodando no aparelho do usuário**. As defesas conhecidas aumentam o custo da extração ou ajudam a provar a autoria depois, mas nenhuma a impede por completo. O objetivo deste projeto é medir *o quanto* cada camada realmente ajuda.

## Galeria

<table>
  <tr>
    <th colspan="3">Onboarding e checklist</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/01-welcome.png" width="240"><br><sub>Boas-vindas</sub></td>
    <td align="center"><img src="docs/screenshots/02-checklist-hoje.png" width="240"><br><sub>Hoje: agrupado por período, itens fora da janela bloqueados</sub></td>
    <td align="center"><img src="docs/screenshots/03-checklist-todos.png" width="240"><br><sub>Filtro "Todos", incluindo itens só de fim de semana</sub></td>
  </tr>
  <tr>
    <th colspan="3">Criação e gestão de itens</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/04-menu-acoes.png" width="240"><br><sub>Ações do item: editar, histórico, excluir</sub></td>
    <td align="center"><img src="docs/screenshots/05-novo-item.png" width="240"><br><sub>Formulário preenchido: título, objeto, horário, dias</sub></td>
    <td align="center"><img src="docs/screenshots/06-escolha-objeto.png" width="240"><br><sub>22 objetos que o modelo reconhece</sub></td>
  </tr>
  <tr>
    <th colspan="3">Conferência por foto</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/07-registrar-camera.png" width="240"><br><sub>Prévia da câmera dentro da janela</sub></td>
    <td align="center"><img src="docs/screenshots/08-ia-nao-detectou.png" width="240"><br><sub>Objeto não detectado: tentar de novo ou confirmar manualmente</sub></td>
    <td align="center"><img src="docs/screenshots/09-confirmado-manual.png" width="240"><br><sub>Confirmação manual registrada</sub></td>
  </tr>
  <tr>
    <th colspan="3">Histórico e regras</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/10-historico.png" width="240"><br><sub>Calendário mensal: ✓ automático, ✎ manual</sub></td>
    <td align="center"><img src="docs/screenshots/11-ja-registrado.png" width="240"><br><sub>Item já registrado hoje</sub></td>
    <td align="center"><img src="docs/screenshots/12-fora-do-horario.png" width="240"><br><sub>Fora da janela de horário</sub></td>
  </tr>
</table>

<sub>Prints capturados do build web do app, populado com dados de demonstração. No web não há inferência on-device, então a conferência por foto sempre cai em "não detectado", que é exatamente o fluxo de confirmação manual mostrado acima.</sub>

## Funcionalidades

- **Checklist do dia** com filtro *Hoje / Todos*, contador de registrados/total e agrupamento em *Manhã*, *Tarde* e *Noite*.
- **Regra de janela de horário**: um item só pode ser registrado nos dias configurados e até 1 h antes ou depois do horário; caso contrário, o card mostra o motivo (*"Fora do horário (12:30 ± 1h)"*).
- **Criar e editar itens**: título, objeto para checagem por IA (22 classes), horário e dias da semana. Validação de título vazio e de nenhum dia selecionado.
- **Lembretes locais semanais** (`flutter_local_notifications` + `timezone`), um por dia da semana; tocar na notificação abre a tela de conferência do item, inclusive com o app fechado. Os lembretes são ressincronizados ao carregar a lista e pulados para itens já registrados no dia.
- **Conferência por foto com IA on-device**: a foto é salva na pasta de documentos do app e analisada pelo YOLO-World via LiteRT em um isolate separado.
- **Confirmação manual** quando o modelo não encontra o objeto, gravada como `manual: true` no histórico.
- **Histórico mensal por item** com os dias confirmados e indicação das confirmações manuais.
- **Onboarding que preserva deep links**: se o app for aberto por uma notificação no primeiro uso, a tela de boas-vindas leva o usuário à rota original depois.
- **Deslizar para excluir** com diálogo de confirmação, puxar para atualizar e menu de ações por item.

## Arquitetura

Arquitetura em camadas seguindo as [recomendações oficiais de arquitetura do Flutter](https://docs.flutter.dev/app-architecture), com **fluxo de dados unidirecional**: o estado vai *data → BLoC → UI* e os eventos fazem o caminho inverso.

```mermaid
flowchart TB
    subgraph UI["presenter/ · camada de UI (feature-first)"]
        direction LR
        Pages["Pages e widgets<br/>welcome · checklist · check · history"]
        Blocs["BLoCs<br/>ChecklistBloc · ChecklistFormBloc<br/>CheckBloc · HistoryBloc"]
        Pages -- "eventos" --> Blocs
        Blocs -- "estado imutável (freezed)" --> Pages
    end

    subgraph Domain["domain/ · Dart puro"]
        direction LR
        Entities["Entities (freezed)<br/>ChecklistItem · DayTime<br/>HistoryEntry · CheckResult"]
        Contracts["Interfaces de repositório<br/>Checklist · Check · History · Onboarding"]
    end

    subgraph Data["data/ · camada de dados"]
        direction LR
        Repos["*RepositoryImpl"]
        Services["Services<br/>Preferences · CheckAi (LiteRT) · YoloDecoder<br/>Camera · PhotoStorage · Notification"]
        Repos --> Services
    end

    Blocs --> Contracts
    Repos -. implementa .-> Contracts
    Services --> Platform[("shared_preferences · camera<br/>flutter_litert · notificações locais")]
    Root["app_module.dart<br/>composition root (GetIt + GoRouter)"] -. conecta .-> UI
    Root -. conecta .-> Data
```

### Fluxo da conferência por foto

1. `CheckPage` tira a foto e envia `CheckEvent.captureRequested(path)`.
2. `CheckBloc` revalida a janela de horário, salva a foto (`PhotoStorage`) e chama `CheckRepository.performCheck`.
3. `CheckAiServiceImpl` faz o letterbox da imagem para 416×416 em **4 escalas** (1.0, 0.7, 0.5, 0.35) num isolate (`compute`), roda o modelo num `IsolateInterpreter` e para na primeira escala em que a classe alvo atinge o limiar (padrão **0.30**, IoU **0.45**, ambos ajustáveis com `--dart-define`).
4. Detectado → `markRegistered` + entrada no histórico → `confirmed`. Não detectado → `missing`, onde o usuário pode tentar de novo ou confirmar manualmente.

### Decisões

| Decisão | Por quê |
|---|---|
| Inferência on-device (YOLO-World no LiteRT) em vez de API na nuvem | A foto é do interior da casa do usuário: não sai do celular, funciona offline e não tem custo por requisição. |
| Modelo open-vocabulary exportado com 22 classes fixas | Permite oferecer objetos do dia a dia (fogão, porta, remédio…) que modelos COCO clássicos não cobrem, mantendo uma lista fechada e pequena que a UI consegue exibir. |
| Inferência multiescala com saída antecipada | Objetos fotografados de perto ocupam o quadro todo; escalas menores melhoram o recall nesses casos, e parar no primeiro acerto mantém o caso comum rápido. |
| Confirmação manual como fallback, registrada à parte | O modelo é um auxílio, não um porteiro: um falso negativo nunca deve impedir o registro, mas o histórico continua honesto (✓ vs ✎). |
| Janela de registro de ±1 h | Garante que o registro reflita uma conferência real no momento que importa, e não um item marcado horas antes. |
| BLoC + freezed para todos os eventos e estados | Unions selados com `when`/`maybeMap` deixam explícito cada estado da tela (`loading`, `ready`, `processing`, `confirmed`, `missing`, `unavailable`, `error`) e testável. |
| Interfaces de repositório em `domain/`, implementações em `data/` | Os BLoCs dependem de contratos; os testes usam fakes em vez de mocks, e o armazenamento pode ser trocado sem mexer na UI. |
| `shared_preferences` com entities serializadas em JSON | Volume de dados pequeno e só local; não há necessidade de backend ou banco num MVP. |
| GetIt só para ligar dependências, BLoCs criados nos builders de rota | Um único composition root (`app_module.dart`); cada rota recebe sua instância de BLoC via `BlocProvider`. |
| `go_router` com redirect para o onboarding | Centraliza a lógica de "primeiro acesso" e preserva a rota de destino (`?from=`) para deep links vindos das notificações. |

### Estrutura de pastas

```
app/
├── assets/models/            # yoloworld.tflite + labels.txt
├── lib/
│   ├── main.dart             # bootstrap: orientação, DI, payload de notificação, router
│   ├── app_module.dart       # composition root: GetIt + GoRouter
│   ├── app_widget.dart       # MaterialApp.router + tema
│   ├── domain/
│   │   ├── entities/         # ChecklistItem, DayTime, HistoryEntry, CheckResult, MonitoredObject
│   │   └── repositories/     # contratos abstratos
│   ├── data/
│   │   ├── repositories/     # *RepositoryImpl
│   │   └── services/         # preferências, câmera, fotos, notificações, IA, decoder YOLO
│   └── presenter/
│       ├── welcome/
│       ├── checklist/        # lista + formulário (bloc/, pages/, widgets/)
│       ├── check/            # conferência por foto
│       ├── history/          # calendário mensal
│       └── shared/           # cores, tema, widgets compartilhados
└── test/
    ├── fakes/                # fakes das interfaces de repositório/serviço
    └── *_test.dart
```

## Stack

| Área | Pacotes |
|---|---|
| UI e navegação | Flutter (Material 3), `go_router`, `google_fonts` (Inter + Fraunces) |
| Estado | `flutter_bloc`, `bloc`, `freezed`, `json_serializable` |
| Injeção de dependência | `get_it` |
| IA on-device | `flutter_litert`, `image` |
| Dispositivo | `camera`, `path_provider`, `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| Persistência | `shared_preferences` |
| Formatação | `intl` |
| Qualidade | `flutter_lints`, `build_runner` |

## Qualidade

- **`flutter analyze --fatal-infos`: nenhum problema**, com `flutter_lints` mais `use_build_context_synchronously`, `prefer_const_constructors`, `prefer_single_quotes`, `unnecessary_this` e `discarded_futures`.
- **24 testes passando** (`flutter test`), todos usando fakes das interfaces do domínio:

| Suíte | Testes | Cobre |
|---|---|---|
| `check_bloc_test.dart` | 4 | detecção automática, estado `missing`, confirmação manual, erro sem conferência pendente |
| `check_page_manual_confirmation_test.dart` | 1 | widget: de `missing` a `confirmed` pelo botão manual |
| `widget_test.dart` | 4 | onboarding, navegação, deep link preservado após o welcome, criação de item |
| `yolo_decoder_test.dart` | 6 | filtro de confiança, NMS, limiar customizado, saída com tamanho inesperado, melhores candidatos |
| `monitored_object_mapping_test.dart` | 4 | as 22 classes batem com `labels.txt` e com a ordem de índices do modelo |
| `notification_navigation_test.dart` | 5 | payload da notificação → rota de conferência (IDs vazios, em branco e codificados) |

## Como rodar

Requisitos: Flutter **3.47** (Dart 3.13), Android SDK (minSdk 26) ou Xcode.

```bash
cd app
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # só se alterar modelos freezed/json
flutter run
```

O modelo precisa estar em `app/assets/models/yoloworld.tflite` (≈25 MB), ao lado de `labels.txt`. Os limiares de detecção podem ser ajustados no build:

```bash
flutter run --dart-define=AI_CONF_THRESHOLD=0.35 --dart-define=AI_IOU_THRESHOLD=0.5
```

Testes e análise estática:

```bash
flutter analyze --fatal-infos
flutter test
```

## Próximos passos

- Primeira camada de defesa do modelo on-device, com a forma de contorná-la documentada (veja [Pesquisa em segurança](#pesquisa-em-segurança-model-stealing)).
- Localização do Material (`flutter_localizations`) para que widgets do sistema, como o seletor de horário, fiquem em português e no relógio de 24 h.
- Desfazer/confirmação também ao excluir pelo menu de ações (hoje só o deslizar pede confirmação).
- Tirar os acessos ao `GetIt` que ainda estão em widgets (`WelcomePage`, `HistoryPage`, `CheckPage`) e levá-los para os builders de rota.
- Exibir a foto salva no histórico mensal.
- Identidade de produção: application ID, ícone do app, assinatura de release e pipeline de CI (analyze + test + build).

## Autor

**Charllys Eduardo Omena Oliveira** · [GitHub @CharllysOmena](https://github.com/CharllysOmena)
