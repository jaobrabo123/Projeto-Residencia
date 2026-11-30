# Projeto Residência — Mobile Educational

Aplicativo mobile educacional para alunos de todas as séries, desenvolvido na disciplina de **Residência em Software**. Ele reúne em um só lugar as informações e os serviços do dia a dia escolar: notas, horários, atividades, calendário e solicitações à secretaria.

> **MVP sem back-end:** os dados exibidos (aluno, notas, atividades, eventos e protocolos) são exemplos fictícios, definidos no código. Veja [Limitações](#limitações-do-mvp).

## Acesse o app

| Plataforma                         | Link                                                              |
| ---------------------------------- | ----------------------------------------------------------------- |
| 🌐 **Site (qualquer dispositivo)** | https://jaobrabo123.github.io/Projeto-Residencia/                 |
| 🤖 **APK (Android)**               | https://github.com/jaobrabo123/Projeto-Residencia/releases/latest |

**Dica para testar o site:** ele foi pensado para celular. No computador, abra as ferramentas do navegador (`F12`) e ative o **modo dispositivo** (ícone de celular/tablet).

### Como instalar o APK no Android

1. Abra o link da tabela acima pelo celular e baixe o arquivo `.apk` da versão mais recente.
2. Abra o arquivo baixado. Se o Android pedir, permita a instalação de **fontes desconhecidas** para o navegador ou gerenciador de arquivos usado.
3. Se o Google Play Protect exibir um aviso de app não verificado, é esperado: o APK não passa pela Play Store. Escolha instalar mesmo assim.

> O iOS não tem instalação gratuita fora da App Store. Em iPhone, use o site.

### Como entrar no app

Não há servidor de autenticação. Na tela de login, use:

- **Matrícula ou CPF:** qualquer número (ex.: `2024005847`) ou CPF no formato `000.000.000-00`;
- **Senha:** qualquer texto.

## Funcionalidades

| Tela                        | O que faz                                                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Login / Esqueci a senha** | Entrada por matrícula ou CPF com validação do formato e fluxo de recuperação de senha.                                         |
| **Início**                  | Resumo do dia, atividades em destaque e avisos da escola.                                                                      |
| **Horários**                | Grade de aulas da semana.                                                                                                      |
| **Boletim**                 | Notas por disciplina e bimestre.                                                                                               |
| **Atividades e Tarefas**    | Lista de atividades pendentes e concluídas, com prazo, professor e marcação de entrega.                                        |
| **Calendário Escolar**      | Calendário mensal com feriados, provas, reuniões e entregas, além do detalhe do dia e dos próximos eventos.                    |
| **Serviços**                | Atalhos para serviços da secretaria e lista de "Meus protocolos".                                                              |
| **Histórico Escolar**       | Notas finais por ano letivo e situação (aprovado/reprovado).                                                                   |
| **Novo Protocolo**          | Abertura de solicitação à secretaria: troca de escola, segunda chamada, declaração de matrícula, histórico, atestado e outros. |
| **Detalhe do Protocolo**    | Status, dados da solicitação e linha do tempo de acompanhamento.                                                               |
| **Rematrícula**             | Formulário de rematrícula do aluno.                                                                                            |
| **Menu lateral**            | Acesso rápido a Calendário, Atividades, Rematrícula e saída da conta.                                                          |

## Tecnologias utilizadas

| Categoria           | Tecnologia                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------ |
| Framework           | [Expo](https://expo.dev) SDK 57 e [React Native](https://reactnative.dev) 0.86                               |
| Linguagem           | [TypeScript](https://www.typescriptlang.org)                                                                 |
| Interface           | [React](https://react.dev) 19 e [React Native Web](https://necolas.github.io/react-native-web/) (versão web) |
| Navegação           | [Expo Router](https://docs.expo.dev/router/introduction) (rotas baseadas em arquivos, com _typed routes_)    |
| Ícones              | [Lucide React Native](https://lucide.dev)                                                                    |
| Animações e gestos  | React Native Reanimated, Gesture Handler e Screens                                                           |
| Qualidade de código | ESLint (`eslint-config-expo`) e verificação de tipos com `tsc`                                               |
| Build Android       | [EAS Build](https://docs.expo.dev/build/introduction/) (APK)                                                 |
| Publicação web      | [GitHub Pages](https://pages.github.com) com [GitHub Actions](https://docs.github.com/actions)               |

## Estrutura do projeto

```
src/
├── app/            Telas (cada arquivo é uma rota do Expo Router)
├── components/     Componentes reutilizáveis (barra de abas, cartão de disciplina)
├── data/           Dados de exemplo (protocolos, histórico escolar)
└── utils/          Funções auxiliares (validação de matrícula/CPF)
assets/             Ícones, imagens e splash
app.json            Configuração do app Expo
app.config.js       Ajuste do caminho base para o GitHub Pages
eas.json            Perfis de build do EAS (APK)
.github/workflows/  Deploy automático no GitHub Pages
```

## Como executar o projeto

### Pré-requisitos

- [Node.js](https://nodejs.org) 20 ou superior (o projeto foi testado com a versão 22);
- [Git](https://git-scm.com);
- Opcional, para rodar no celular: o app [Expo Go](https://expo.dev/go) ou um emulador Android/iOS.

### Passo a passo

```bash
# 1. Clonar o repositório
git clone https://github.com/jaobrabo123/Projeto-Residencia.git
cd Projeto-Residencia

# 2. Instalar as dependências
npm install

# 3. Iniciar o servidor de desenvolvimento
npx expo start
```

O terminal mostra um QR code e atalhos de teclado:

- **`w`**: abre a versão web no navegador;
- **`a`**: abre no emulador Android (requer Android Studio);
- **`i`**: abre no simulador iOS (requer macOS e Xcode);
- **QR code**: escaneie com o Expo Go no celular (celular e computador na mesma rede Wi-Fi). Se a rede bloquear a conexão, use `npx expo start --tunnel`.

> A versão do Expo SDK é recente. Se o Expo Go da sua loja de aplicativos ainda não suportar o SDK 57, use a versão web ou o APK.

### Outros comandos

```bash
npm run web        # inicia direto na versão web
npm run android    # inicia e abre no Android
npm run lint       # verifica o código com ESLint
npx tsc --noEmit   # verifica os tipos do TypeScript
```

### Gerar a versão web (build estático)

```bash
npx expo export --platform web
```

Os arquivos são gerados na pasta `dist/`.

### Publicação no GitHub Pages

O deploy é automático: a cada _push_ na branch `main`, o workflow `.github/workflows/deploy-pages.yml` gera a versão web e publica no GitHub Pages. Para ativar, em **Settings → Pages**, escolha **Source: GitHub Actions**.

### Gerar o APK Android

O build roda na nuvem pelo [EAS Build](https://docs.expo.dev/build/introduction/) e exige uma conta gratuita na Expo.

```bash
npm install -g eas-cli
eas login
eas build -p android --profile preview
```

Ao terminar, o EAS informa o link para baixar o `.apk`. O perfil `preview` está configurado em `eas.json`.

## Limitações do MVP

- Não há back-end: o login aceita qualquer matrícula/CPF numérico e qualquer senha.
- Notas, atividades, eventos, horários e protocolos são dados fictícios fixos no código (pasta `src/data` e dentro das próprias telas).
- Protocolos criados em **Novo Protocolo** não são salvos: o app mostra apenas a confirmação.
- Marcar uma atividade como entregue vale só enquanto a tela está aberta.

## Equipe

- João Pedro Azevedo Freire Mecenas
- Vinicius de Oliveira Santos
- Guilherme Augusto Alves Menezes Gomes
- Arthur Santiago Lima
- Rafael Santos Justiniano
- Nathalia Dos Santos Reis
- José Gustavo Matos Guimarães

O histórico completo de contribuições está em [Contributors](https://github.com/jaobrabo123/Projeto-Residencia/graphs/contributors).
