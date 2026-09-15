# React Native Template

Template de projeto **React Native** com **Expo SDK 54**, **TypeScript** e **Expo Router v6** (file-based routing). Inclui navegação por tabs, suporte a temas claro/escuro, componentes reutilizáveis com theming, parallax scroll animado, feedback háptico no iOS e um script para resetar o projeto e começar do zero.

Pronto para rodar em Android, iOS e Web sem configuração adicional.

---

## Funcionalidades

- Navegação por tabs com Expo Router (file-based routing + typed routes)
- Tela modal de exemplo com apresentação nativa
- Tema claro/escuro automático (segue preferência do sistema)
- Componentes com theming (`ThemedText`, `ThemedView`)
- Parallax scroll view animado com Reanimated
- Ícones cross-platform (SF Symbols no iOS, Material Icons no Android/Web)
- Feedback háptico nos tabs (iOS)
- Seções colapsáveis (Collapsible)
- Links externos com in-app browser no mobile
- Script de reset para limpar o boilerplate e começar um projeto novo
- React Compiler habilitado (experimental)
- New Architecture habilitada

## Stack

| Camada | Tecnologia |
|---|---|
| Framework | React Native 0.81 + Expo SDK 54 |
| Linguagem | TypeScript 5.9 |
| Navegação | Expo Router 6 (file-based) + React Navigation 7 |
| Animações | React Native Reanimated 4 |
| Ícones | @expo/vector-icons + expo-symbols (SF Symbols) |
| Lint | ESLint 9 + eslint-config-expo |

## Estrutura do Projeto

```
├── app/
│   ├── _layout.tsx              # Layout raiz: ThemeProvider + Stack navigator
│   ├── modal.tsx                # Tela modal de exemplo
│   └── (tabs)/
│       ├── _layout.tsx          # Layout das tabs: Home + Explore
│       ├── index.tsx            # Tab Home: tela de boas-vindas com parallax
│       └── explore.tsx          # Tab Explore: seções colapsáveis com docs
├── components/
│   ├── external-link.tsx        # Link que abre in-app browser no mobile
│   ├── haptic-tab.tsx           # Tab button com feedback háptico (iOS)
│   ├── hello-wave.tsx           # Emoji animado com Reanimated
│   ├── parallax-scroll-view.tsx # ScrollView com header parallax animado
│   ├── themed-text.tsx          # Text com suporte a tema claro/escuro
│   ├── themed-view.tsx          # View com suporte a tema claro/escuro
│   └── ui/
│       ├── collapsible.tsx      # Seção expansível/colapsável
│       ├── icon-symbol.tsx      # Ícone cross-platform (Android/Web)
│       └── icon-symbol.ios.tsx  # Ícone nativo SF Symbols (iOS)
├── constants/
│   └── theme.ts                 # Paleta de cores (light/dark) e fontes por plataforma
├── hooks/
│   ├── use-color-scheme.ts      # Hook para detectar tema do sistema
│   ├── use-color-scheme.web.ts  # Variante web do hook
│   └── use-theme-color.ts       # Hook para resolver cor por tema
├── scripts/
│   └── reset-project.js         # Script para limpar boilerplate e começar do zero
└── assets/images/               # Ícones, splash, logo do React
```

## Pré-requisitos

- **Node.js** 18+ (LTS recomendado)
- **npm** ou **yarn**
- **Expo Go** no celular (para testes rápidos) ou um emulador/simulador configurado

## Como Executar

```bash
# 1. Instalar dependências
npm install

# 2. Iniciar o servidor de desenvolvimento
npx expo start
```

A partir do terminal, pressione:

- `a` — abrir no emulador Android
- `i` — abrir no simulador iOS (macOS)
- `w` — abrir no navegador web
- Escaneie o QR code com o **Expo Go** para testar no dispositivo físico

## Scripts Disponíveis

| Script | Comando | Descrição |
|---|---|---|
| `start` | `npx expo start` | Inicia o dev server |
| `android` | `expo start --android` | Inicia direto no Android |
| `ios` | `expo start --ios` | Inicia direto no iOS |
| `web` | `expo start --web` | Inicia direto no navegador |
| `lint` | `expo lint` | Executa ESLint no projeto |
| `reset-project` | `node ./scripts/reset-project.js` | Limpa o boilerplate (ver abaixo) |

## Resetando o Projeto

Quando quiser usar este template como base para seu próprio app, rode:

```bash
npm run reset-project
```

O script pergunta se você quer mover os arquivos de exemplo para `app-example/` (para referência) ou deletá-los. Em seguida, cria uma pasta `app/` limpa com apenas `index.tsx` e `_layout.tsx` — o mínimo para começar.

## Componentes Incluídos

O template vem com um conjunto de componentes prontos para uso, pensados para cobrir padrões comuns em apps mobile.

`ThemedText` e `ThemedView` aplicam automaticamente as cores do tema ativo (claro ou escuro). `ParallaxScrollView` cria um header com efeito parallax usando Reanimated, ideal para telas de conteúdo. `IconSymbol` resolve ícones de forma cross-platform, usando SF Symbols nativos no iOS e Material Icons no Android e Web. `Collapsible` renderiza seções que expandem e colapsam ao toque. `ExternalLink` abre URLs em um browser in-app no mobile, enquanto na web usa o comportamento padrão de nova aba. `HapticTab` adiciona feedback tátil sutil ao tocar nos tabs, exclusivamente no iOS.

## Tema e Cores

As cores estão definidas em `constants/theme.ts` e são acessadas via o hook `useThemeColor`. A paleta padrão:

| Token | Light | Dark |
|---|---|---|
| `text` | `#11181C` | `#ECEDEE` |
| `background` | `#FFFFFF` | `#151718` |
| `tint` | `#0a7ea4` | `#FFFFFF` |
| `icon` | `#687076` | `#9BA1A6` |

As fontes também variam por plataforma — o iOS usa os system designs nativos (`ui-serif`, `ui-rounded`, `ui-monospace`), enquanto Android e Web usam as famílias genéricas equivalentes.

## Licença

Este projeto é de uso livre para fins de estudo e como base para novos apps.
