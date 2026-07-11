<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F6E56,100:173404&height=160&section=header" width="100%" />

# 🧭 ExploradorDEV

### App mobile gamificado para explorar APIs nativas do Expo SDK 54

<br>

[![Repositório](https://img.shields.io/badge/📂_REPOSITÓRIO-0F6E56?style=for-the-badge&logo=github&logoColor=F1F5F9)](https://github.com/raelmz/exploradordev)
[![Expo](https://img.shields.io/badge/⚡_EXPO_SDK_54-173404?style=for-the-badge&logo=expo&logoColor=F1F5F9)](https://docs.expo.dev/versions/v54.0.0/)

<br>

[![React Native](https://img.shields.io/badge/React_Native-0F6E56?style=flat-square&logo=react&logoColor=F1F5F9)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-173404?style=flat-square&logo=expo&logoColor=F1F5F9)](https://expo.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-444441?style=flat-square&logo=javascript&logoColor=F1F5F9)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![Mobile](https://img.shields.io/badge/Mobile-1A1A18?style=flat-square&logo=android&logoColor=F1F5F9)](https://expo.dev/go)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## 📑 Índice

`Sobre` · `Funcionalidades` · `Stack` · `Fluxo` · `Estrutura` · `Rodando localmente` · `Rodando no celular` · `Permissões` · `Correções aplicadas` · `Autores`

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Sobre

> **ExploradorDEV** é um aplicativo mobile em formato de mapa de fases, criado com **React Native** e **Expo SDK 54**, onde cada desafio demonstra uma API nativa do ecossistema Expo.

O projeto foi desenvolvido em dupla durante o módulo de **React Native** do curso **Jovem Tech**, como uma vitrine prática para câmera, acelerômetro, notificações locais e feedback háptico. A proposta é transformar recursos técnicos em pequenas missões interativas, facilitando estudo, demonstração e testes em dispositivo físico.

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Funcionalidades

<table>
<tr>
<td width="25%" valign="top">

**📸 Fase 1**
Solicita permissão de câmera, abre preview ao vivo, captura uma foto e exibe a imagem salva no cache do app.

</td>
<td width="25%" valign="top">

**🧭 Fase 2**
Usa o acelerômetro para mover o explorador horizontalmente conforme a inclinação do celular.

</td>
<td width="25%" valign="top">

**📩 Fase 3**
Agenda uma notificação local e conclui a missão quando o jogador toca na mensagem recebida.

</td>
<td width="25%" valign="top">

**📳 Fase 4**
Permite testar padrões de vibração e reproduzir uma sequência secreta de feedback háptico.

</td>
</tr>
</table>

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Stack

<div align="center">

![React](https://img.shields.io/badge/React-0F6E56?style=flat-square&logo=react&logoColor=F1F5F9)
![React Native](https://img.shields.io/badge/React_Native-0F6E56?style=flat-square&logo=react&logoColor=F1F5F9)
![Expo](https://img.shields.io/badge/Expo-173404?style=flat-square&logo=expo&logoColor=F1F5F9)
![Expo Camera](https://img.shields.io/badge/Expo_Camera-173404?style=flat-square&logo=camera&logoColor=F1F5F9)
![Expo Sensors](https://img.shields.io/badge/Expo_Sensors-444441?style=flat-square&logo=accelerometer&logoColor=F1F5F9)
![Expo Notifications](https://img.shields.io/badge/Expo_Notifications-444441?style=flat-square&logo=maildotru&logoColor=F1F5F9)
![Expo Haptics](https://img.shields.io/badge/Expo_Haptics-1A1A18?style=flat-square&logo=android&logoColor=F1F5F9)

</div>

| Tecnologia | Papel no projeto |
|---|---|
| **Expo SDK 54** | Base de execução e integração com APIs nativas |
| **React Native 0.81.5** | Interface mobile e componentes nativos |
| **React 19.1.0** | Composição das telas e estados |
| **React Navigation** | Navegação entre o mapa e as fases |
| **expo-camera** | Permissão, preview e captura de imagem |
| **expo-sensors** | Leitura do acelerômetro |
| **expo-notifications** | Canal Android, permissão e notificação local |
| **expo-haptics** | Vibrações e feedback tátil |

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Fluxo

```mermaid
flowchart LR
    A["🏠 Mapa de fases"] --> B["📸 Fase 1: câmera"]
    A --> C["🧭 Fase 2: acelerômetro"]
    A --> D["📩 Fase 3: notificação"]
    A --> E["📳 Fase 4: haptics"]
    B --> F["✅ Evidência capturada"]
    C --> G["✅ Movimento testado"]
    D --> H["✅ Mensagem aberta"]
    E --> I["✅ Código desbloqueado"]

    classDef primary fill:#0F6E56,stroke:#0F6E56,stroke-width:1px,color:#F1F5F9
    classDef secondary fill:#173404,stroke:#173404,stroke-width:1px,color:#F1F5F9
    classDef neutral fill:#444441,stroke:#444441,stroke-width:1px,color:#F1F5F9

    class A primary
    class B,C,D,E secondary
    class F,G,H,I neutral
```

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Estrutura

```text
exploradordev/
├── assets/
│   ├── adaptive-icon.png
│   ├── bg_level2.png
│   ├── explorer.png
│   ├── favicon.png
│   ├── icone.png
│   ├── notificacao.caf
│   ├── notificacao.mp3
│   ├── notificacao.wav
│   └── splash-icon.png
├── src/
│   └── screens/
│       ├── Fase1CameraScreen.js
│       ├── Fase3NotificacaoScreen.js
│       ├── HomeScreen.js
│       ├── Level2ExpoSensors.js
│       └── Level4Haptics.js
├── App.js
├── app.json
├── index.js
├── package.json
└── README.md
```

- `App.js` configura a navegação principal com Native Stack.
- `HomeScreen.js` exibe o mapa com as quatro fases.
- `Fase1CameraScreen.js` controla permissão, preview e captura da câmera.
- `Level2ExpoSensors.js` escuta o acelerômetro e move o personagem.
- `Fase3NotificacaoScreen.js` prepara canal, permissão e agendamento local.
- `Level4Haptics.js` concentra os botões de vibração e o desafio da sequência.

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Rodando localmente

```bash
git clone https://github.com/raelmz/exploradordev.git
cd exploradordev
npm install
npm start
```

Scripts disponíveis:

| Script | Descrição |
|---|---|
| `npm start` | Inicia o Expo Dev Server com QR Code |
| `npm run android` | Abre no Android/emulador |
| `npm run ios` | Abre no iOS/simulador |
| `npm run web` | Abre a versão web com React Native Web |

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Rodando no celular

1. Instale o **Expo Go** no celular pela Play Store ou App Store.
2. No computador, rode:

```bash
npm start
```

3. Deixe o celular e o computador na **mesma rede Wi-Fi**.
4. Escaneie o QR Code exibido no terminal ou na página do Expo.
5. Teste preferencialmente em aparelho físico, porque câmera, acelerômetro, notificações e haptics dependem de hardware real.

Se o QR Code não conectar, inicie usando túnel:

```bash
npx expo start --tunnel
```

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Permissões

| Recurso | Onde aparece | Observação |
|---|---|---|
| **Câmera** | Fase 1 | O app solicita permissão antes de abrir o preview |
| **Acelerômetro** | Fase 2 | Funciona melhor em celular físico |
| **Notificações** | Fase 3 | O app solicita permissão antes de agendar a mensagem |
| **Haptics** | Fase 4 | A intensidade varia por aparelho e sistema operacional |

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Correções aplicadas

- Corrigida a codificação dos textos do projeto para UTF-8.
- Corrigido o `app.json`, que apontava o splash para um arquivo inexistente.
- Adicionadas dependências web compatíveis com Expo SDK 54: `react-dom` e `react-native-web`.
- Ajustada a Fase 3 para solicitar permissão antes de agendar notificações.
- Validado o projeto com `expo-doctor`: **18/18 checks passaram**.

<div align="right"><a href="#-índice">⬆ voltar ao topo</a></div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0F6E56&height=3&section=header" width="100%" />

## Autores

<div align="center">

Desenvolvido por **Israel Menezes** e **Allan Maxmo** durante o módulo de **React Native** do curso **Jovem Tech**.

[![GitHub](https://img.shields.io/badge/GitHub-raelmz-0F6E56?style=flat-square&logo=github&logoColor=F1F5F9)](https://github.com/raelmz)
[![GitHub](https://img.shields.io/badge/GitHub-allnmaxmo-173404?style=flat-square&logo=github&logoColor=F1F5F9)](https://github.com/allnmaxmo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Israel_Menezes-173404?style=flat-square&logo=linkedin&logoColor=F1F5F9)](https://www.linkedin.com/in/raelmz/)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-raeldev.vercel.app-444441?style=flat-square&logo=vercel&logoColor=F1F5F9)](https://raeldev.vercel.app)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0F6E56,100:173404&height=100&section=footer" width="100%" />
