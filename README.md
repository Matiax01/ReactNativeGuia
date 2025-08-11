# Como Criar um Projeto React Native — Com e Sem Expo

Este guia explica passo a passo como iniciar um projeto React Native de duas maneiras:

- **Com Expo** → Mais rápido para começar, ideal para protótipos, testes rápidos e MVPs.  
- **Sem Expo (React Native CLI)** → Mais controle e flexibilidade, ideal para projetos complexos e de longo prazo.

---

## 1. Pré-requisitos

Antes de criar um projeto React Native, é necessário preparar o ambiente de desenvolvimento.

### Para qualquer opção (Com ou Sem Expo)
- **Node.js** (versão LTS recomendada) → [Baixar](https://nodejs.org)  
  O Node.js é necessário para executar comandos JavaScript no terminal e gerenciar pacotes via NPM ou Yarn.
- **Editor de código** (VS Code recomendado) → [Baixar](https://code.visualstudio.com)  
  O editor é onde você escreverá o código do seu aplicativo.

### Requisitos adicionais para **Sem Expo**
- **Java JDK** → [Baixar](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)  
  Necessário para compilar e rodar o app no Android.
- **Android Studio** → [Baixar](https://developer.android.com/studio)  
  Inclui o emulador Android e as ferramentas de desenvolvimento.
- **CocoaPods** (apenas para macOS, desenvolvimento iOS)  
  ```bash
  sudo gem install cocoapods
  ```
  O CocoaPods gerencia bibliotecas nativas para iOS.

### Requisitos adicionais para **Com Expo**
- **App Expo Go** instalado no celular (Android/iOS)  
  - [Android](https://play.google.com/store/apps/details?id=host.exp.exponent)  
  - [iOS](https://apps.apple.com/app/expo-go/id982107779)  
  O Expo Go permite testar o aplicativo diretamente no celular sem precisar configurar emuladores.

---

## 2. Criando Projeto Com Expo

O Expo é uma ferramenta que abstrai grande parte da configuração inicial do React Native, permitindo iniciar um projeto rapidamente.

**Passo 1 - Criar o projeto**
```bash
npx create-expo-app MeuApp
cd MeuApp
```

**Passo 2 - Rodar no celular usando o Expo Go**
```bash
npx expo start
```
Após executar o comando acima, será exibido um QR Code no terminal ou no navegador.  
Abra o aplicativo **Expo Go** no seu celular e escaneie o código para visualizar o app.

**Passo 3 - Rodar no emulador**
```bash
# Android
npx expo start --android

# iOS (apenas macOS)
npx expo start --ios
```

---

## 3. Criando Projeto Sem Expo (React Native CLI)

Essa abordagem oferece controle total do projeto, mas exige configuração de ferramentas nativas.

**Passo 1 - Instalar o React Native CLI**
```bash
npm install -g react-native-cli
```

**Passo 2 - Criar o projeto**
```bash
npx react-native init MeuApp
cd MeuApp
```

**Passo 3 - Rodar no Android**
```bash
npx react-native run-android
```

**Passo 4 - Rodar no iOS (apenas macOS)**
```bash
npx pod-install ios
npx react-native run-ios
```

---

## 4. Principais Diferenças

| Com Expo | Sem Expo (CLI) |
|----------|----------------|
| Configuração inicial simples, não exige Android Studio imediatamente | Necessário instalar Android Studio/Xcode antes de começar |
| Permite rodar no celular via QR Code sem cabos | Requer emulador ou dispositivo físico com cabo |
| Algumas bibliotecas nativas não são compatíveis diretamente | Compatível com qualquer biblioteca nativa |
| Ideal para protótipos, testes rápidos e apps simples | Ideal para projetos complexos e de produção |
| Atualizações gerenciadas pelo Expo | Você gerencia as versões e dependências manualmente |

---

## 5. Quando escolher cada um?

- **Use Expo** se você quer começar rápido, não precisa de bibliotecas nativas complexas e quer rodar no celular sem complicações.  
- **Use React Native CLI** se você precisa de controle total, vai integrar recursos avançados ou pretende publicar um app com funcionalidades nativas personalizadas.

