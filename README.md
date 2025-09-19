# 🚀 Ignite UI - Design System

[![npm version](https://badge.fury.io/js/%40ignite-ui%2Freact.svg)](https://badge.fury.io/js/%40ignite-ui%2Freact)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Storybook](https://img.shields.io/badge/Storybook-FF4785?logo=storybook&logoColor=white)](https://ignite-ui-storybook.vercel.app)

> Um sistema de design moderno e acessível construído com React, TypeScript e Stitches CSS

## 📋 Índice

- [Sobre](#-sobre)
- [Tecnologias](#-tecnologias)
- [Instalação](#-instalação)
- [Uso Rápido](#-uso-rápido)
- [Componentes](#-componentes)
- [Design Tokens](#-design-tokens)
- [Storybook](#-storybook)
- [Desenvolvimento](#-desenvolvimento)
- [Contribuição](#-contribuição)
- [Licença](#-licença)

## 🎯 Sobre

O **Ignite UI** é um sistema de design completo e moderno que oferece componentes React reutilizáveis, acessíveis e altamente customizáveis. Construído com as melhores práticas de desenvolvimento, ele fornece uma base sólida para criar interfaces de usuário consistentes e profissionais.

### ✨ Características

- 🎨 **Design System Completo** - Componentes, tokens de design e documentação
- ⚡ **Performance Otimizada** - Construído com Stitches CSS para CSS-in-JS eficiente
- 🔧 **TypeScript First** - Tipagem completa para melhor experiência de desenvolvimento
- ♿ **Acessibilidade** - Componentes construídos seguindo as diretrizes WCAG
- 📱 **Responsivo** - Design adaptável para todos os dispositivos
- 🎭 **Temas** - Sistema de temas flexível e customizável
- 📚 **Documentação Interativa** - Storybook integrado para exploração de componentes

## 🛠 Tecnologias

- **React 19** - Biblioteca de interface de usuário
- **TypeScript** - Tipagem estática
- **Stitches** - CSS-in-JS performático
- **Radix UI** - Componentes primitivos acessíveis
- **Phosphor Icons** - Ícones modernos
- **Storybook** - Documentação interativa
- **Turborepo** - Monorepo otimizado
- **Changesets** - Versionamento semântico

## 📦 Instalação

```bash
# Instalar o pacote principal
npm install @ignite-ui/react

# ou com yarn
yarn add @ignite-ui/react

# ou com pnpm
pnpm add @ignite-ui/react
```

### Dependências Peer

Certifique-se de ter o React instalado:

```bash
npm install react react-dom
```

## 🚀 Uso Rápido

```tsx
import { Button, Text, Box } from '@ignite-ui/react'

function App() {
  return (
    <Box css={{ padding: '$4' }}>
      <Text size="lg" weight="bold">
        Bem-vindo ao Ignite UI!
      </Text>
      <Button variant="primary" size="md">
        Começar
      </Button>
    </Box>
  )
}
```

## 🧩 Componentes

### 📝 Texto e Tipografia

#### Text
Componente para renderizar textos com diferentes tamanhos e pesos.

```tsx
import { Text } from '@ignite-ui/react'

<Text size="sm" color="gray600">
  Texto pequeno
</Text>
<Text size="lg" weight="bold">
  Texto grande e negrito
</Text>
```

#### Heading
Componente para títulos com diferentes níveis hierárquicos.

```tsx
import { Heading } from '@ignite-ui/react'

<Heading size="2xl" as="h1">
  Título Principal
</Heading>
<Heading size="lg" as="h2">
  Subtítulo
</Heading>
```

### 🎛 Formulários

#### Button
Botões com múltiplas variantes e tamanhos.

```tsx
import { Button } from '@ignite-ui/react'

<Button variant="primary" size="md">
  Botão Primário
</Button>
<Button variant="secondary" size="sm">
  Botão Secundário
</Button>
<Button variant="tertiary" disabled>
  Botão Desabilitado
</Button>
```

#### TextInput
Campo de entrada de texto com estados visuais.

```tsx
import { TextInput } from '@ignite-ui/react'

<TextInput placeholder="Digite seu nome" />
<TextInput prefix="cal.com/" placeholder="username" />
<TextInput suffix=".com" />
```

#### TextArea
Campo de texto multilinha.

```tsx
import { TextArea } from '@ignite-ui/react'

<TextArea placeholder="Digite sua mensagem..." />
```

#### Checkbox
Caixas de seleção acessíveis.

```tsx
import { Checkbox } from '@ignite-ui/react'

<Checkbox label="Aceito os termos de uso" />
<Checkbox label="Receber notificações" checked />
```

### 🎨 Layout e Estrutura

#### Box
Container flexível para layout e estilização.

```tsx
import { Box } from '@ignite-ui/react'

<Box css={{ padding: '$4', backgroundColor: '$gray100' }}>
  Conteúdo da caixa
</Box>
```

#### Avatar
Componente para exibir avatares de usuário.

```tsx
import { Avatar } from '@ignite-ui/react'

<Avatar src="https://github.com/username.png" alt="Avatar" />
<Avatar fallback="JD" />
```

### 🔄 Navegação

#### MultiStep
Componente para processos de múltiplas etapas.

```tsx
import { MultiStep } from '@ignite-ui/react'

<MultiStep 
  size={4} 
  currentStep={2} 
/>
```

## 🎨 Design Tokens

O sistema inclui tokens de design organizados e tipados:

```tsx
import { colors, space, radii, fonts } from '@ignite-ui/tokens'

// Cores
colors.ignite500 // #00875F
colors.gray100  // #E1E1E6

// Espaçamentos
space[1] // 4px
space[4] // 16px

// Raios
radii.sm // 4px
radii.md // 8px

// Fontes
fonts.default // 'Nunito Sans'
```

## 📚 Storybook

Explore todos os componentes de forma interativa:

```bash
# Executar Storybook localmente
npm run dev

# Acessar em http://localhost:6006
```

O Storybook inclui:
- 📖 Documentação interativa
- 🎛 Controles para testar propriedades
- ♿ Testes de acessibilidade
- 📱 Visualização responsiva
- 🎨 Galeria de tokens de design

## 🛠 Desenvolvimento

### Pré-requisitos

- Node.js 18+
- npm 9+

### Configuração do Ambiente

```bash
# Clonar o repositório
git clone https://github.com/username/ignite-ui.git
cd ignite-ui

# Instalar dependências
npm install

# Executar em modo de desenvolvimento
npm run dev
```

### Scripts Disponíveis

```bash
# Desenvolvimento
npm run dev          # Executa todos os pacotes em modo dev
npm run build        # Build de todos os pacotes
npm run lint         # Linting do código

# Storybook
npm run storybook    # Executa o Storybook
npm run build-storybook # Build do Storybook

# Versionamento
npm run changeset    # Cria um changeset
npm run version      # Aplica changesets
npm run release      # Publica pacotes
```

### Estrutura do Projeto

```
packages/
├── react/           # Componentes React
├── tokens/          # Design tokens
├── docs/            # Storybook e documentação
├── eslint-config/   # Configuração ESLint
└── ts-config/       # Configuração TypeScript
```

## 🤝 Contribuição

Contribuições são bem-vindas! Por favor, leia nosso guia de contribuição:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### Padrões de Código

- Use TypeScript para tipagem
- Siga as convenções do ESLint configurado
- Escreva testes para novos componentes
- Documente componentes no Storybook
- Mantenha a acessibilidade em mente

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🙏 Agradecimentos

- [Radix UI](https://www.radix-ui.com/) pelos primitivos acessíveis
- [Stitches](https://stitches.dev/) pelo CSS-in-JS performático
- [Phosphor Icons](https://phosphoricons.com/) pelos ícones
- [Storybook](https://storybook.js.org/) pela documentação interativa

---

Feito com ❤️ pela equipe Ignite