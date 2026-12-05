# MVP Financeiro - Reserva de Nozes

RESERVA DE NOZES: DESENVOLVIMENTO DE UM APLICATIVO MOBILE PARA GESTÃO DE METAS FINANCEIRAS PESSOAIS

Autora e desenvolvedora: Diovanna Katiussi Retamero Araújo

Orientador: Prof. Me. Antonio Pires de Almeida Junior

Unigran EAD, curso de Engenharia de Software

## Sobre o projeto

A baixa utilização de aplicativos de gestão financeira, aliada aos índices de endividamento e inadimplência apresentados na contextualização, indica a necessidade de soluções que ajudem o usuário a organizar suas finanças, considerando também a importância da reserva de emergência.

Assim, o aplicativo proposto, denominado Reserva de Nozes, organiza o planejamento em torno de metas, chamadas de caixinhas, e de uma Reserva de Emergência dimensionada automaticamente em três vezes a renda mensal informada pelo usuário. Cada caixinha acumula um saldo líquido, resultante dos aportes e das retiradas registrados pelo usuário, e seu progresso em relação ao valor-alvo é comunicado por faixas de prazo (Urgente, Atenção e Tranquilo) e por um indicador visual temático. Para reduzir o esforço de uso, o projeto das interfaces considera critérios de usabilidade e adota elementos lúdicos moderados, como a barra de progresso temática baseada em castanhas, no escopo definido para o MVP, sem sistema de pontuação, desafios ou recompensas.

## Funcionalidades

- Cadastro, login por e-mail e senha e recuperação de senha;
- Onboarding financeiro: a partir da renda mensal, o app cria automaticamente a Reserva de Emergência (3 vezes a renda mensal);
- Criação e edição de caixinhas, com valor-alvo, data-limite e prioridade;
- Registro de aportes e retiradas em cada caixinha, com histórico e filtros;
- Progresso por barra temática de nozes e por faixas de prazo;
- Desistência e arquivamento de caixinhas, com o progresso mantido como histórico;
- Dashboard de evolução, notificações e alertas sobre as metas;
- Perfil com edição de dados, alteração de senha, termos de uso e exclusão de conta.

## Tecnologias e ferramentas utilizadas

Para o desenvolvimento do aplicativo, foi selecionado um conjunto de tecnologias que atendesse ao escopo do MVP com baixa complexidade de configuração. A interface foi construída com o framework Flutter (3.47.1) e a linguagem Dart (3.13.1), que permitem desenvolver aplicações móveis a partir de uma única base de código, e a gerência de estado foi realizada com o Riverpod.

No back-end, utilizou-se o Firebase: o Firebase Authentication ficou responsável pelo cadastro e pela autenticação dos usuários, e o Cloud Firestore, banco de dados não relacional, pelo armazenamento das informações. Nele, os dados de cada usuário são organizados sob a coleção raiz identificada pelo seu próprio código de usuário, e as regras de segurança do Firestore restringem a leitura e a escrita ao usuário autenticado proprietário dos dados.

## Estrutura do projeto

O código-fonte fica em lib/, organizado por prefixo de nome:

lib/
├── main.dart, tema.dart, paleta.dart # entrada do app, tema e cores
├── modelos.dart # modelo de domínio (Usuário, Caixinha, Movimentação, Resumo)
├── repositorio.dart # acesso aos dados no Firestore
├── providers.dart # provedores do Riverpod
├── util.dart # formatação e validação
├── tela*\*.dart # telas
└── wdg*\*.dart # componentes reutilizáveis
test/
├── util_test.dart
└── resumo_test.dart

## Plataformas

| Plataforma                        | Situação                      |
| --------------------------------- | ----------------------------- |
| Android (emulador e dispositivos) | Executado e testado           |
| Web (Chrome)                      | Executado e testado           |
| iOS                               | Configurado, mas não validado |

## Como executar

### Pré-requisitos:

- Flutter 3.47.1 (inclui o Dart 3.13.1);
- Um emulador Android (Android Studio) ou um dispositivo Android ou utilizar o Chrome;
- Uma conta Google para criar o projeto no Firebase;
- FlutterFire CLI.

### Passo a passo

```
git clone https://github.com/DiovannaRetamero/mvp_reserva_de_nozes
cd mvp_reserva_de_nozes
flutter pub get
dart pub global activate flutterfire_cli   # só na primeira vez
flutterfire configure                      # escolha o seu projeto (gera lib/firebase_options.dart)
flutter run                                # Android; use -d chrome para a Web
```

Depois, publique no Firestore as regras de segurança da seção abaixo.

## Regras do Firestore

Cada usuário lê e escreve só os próprios dados:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
      match /{document=**} {
        allow read, write: if request.auth != null && request.auth.uid == uid;
      }
    }
  }
}
```

## Testes

```
flutter test    # 49 casos de teste unitário
```

Cobrem funções utilitárias e o modelo de domínio. Não cobrem a interface nem a integração com o Firebase.
