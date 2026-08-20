🚀 Como Executar o Projeto
Pré-requisitos

    Node.js (versão 18.x ou superior)

    Gerenciador de pacotes: npm, pnpm ou yarn

Instalação

    Clone o repositório:

Bash

git clone [https://github.com/seu-usuario/passforge.git](https://github.com/seu-usuario/passforge.git)
cd passforge

    Instale as dependências:

Bash

npm install

    Inicie o servidor de desenvolvimento:

Bash

npm run dev

    Acesse a aplicação no seu navegador: http://localhost:5173

🧪 Testes

Para executar a suíte de testes unitários e verificar a distribuição estatística do gerador:
Bash

npm run test

📄 Licença

Este projeto é distribuído sob a licença MIT. Consulte o arquivo LICENSE para mais detalhes.

with open("README.md", "w", encoding="utf-8") as f:
f.write(readme_content)

print("README.md gerado com sucesso!")


```text?code_stdout&code_event_index=1
README.md gerado com sucesso!

Your Markdown file is ready
[file-tag: code-generated-file-f43f20ef-e2d3-4021-9219-884fe544c83e]

O arquivo README.md foi gerado com estrutura profissional para o repositório no GitHub.
Conteúdo do README.md
Markdown

# 🔐 PassForge — Gerador de Senhas Criptograficamente Seguras

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18.x-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Zero Knowledge](https://img.shields.io/badge/Architecture-Zero--Knowledge-success)](#-arquitetura-e-segurança)

> **PassForge** é uma aplicação web moderna, de alta performance e foco estrito em segurança, desenvolvida para gerar senhas aleatórias de alta entropia e *passphrases* memorizáveis (método Diceware) diretamente no navegador.

---

## 📌 Sumário

- [Visão Geral](#-visão-geral)
- [Arquitetura e Segurança](#-arquitetura-e-segurança)
- [Funcionalidades Principais](#-funcionalidades-principais)
- [Stack Tecnológica](#-stack-tecnológica)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Executar o Projeto](#-como-executar-o-projeto)
- [Testes](#-testes)
- [Licença](#-licença)

---

## 📖 Visão Geral

Diferente de geradores tradicionais que processam requisições em servidores remotos, o **PassForge** opera sob o paradigma **100% Client-Side (Zero-Knowledge)**. Isso significa que nenhuma informação trafega pela rede ou fica armazenada em bancos de dados — a geração ocorre estritamente na memória volátil do dispositivo do usuário.

---

## 🛡️ Arquitetura e Segurança

A aplicação foi projetada seguindo as melhores práticas de criptografia e engenharia de software:

* **CSPRNG (Cryptographically Secure Pseudo-Random Number Generator):** Utilização exclusiva da Web Crypto API nativa (`crypto.getRandomValues()`), eliminando os riscos associados ao `Math.random()`.
* **Mitigação de Viés Estatístico (*Modulo Bias*):** Algoritmo de amostragem por rejeição (*rejection sampling*) para garantir distribuição uniforme e probabilidade matematicamente idêntica para cada caractere do *charset*.
* **Cálculo de Entropia em Tempo Real:** Medição exata da força da senha através da fórmula de Shannon:
  $$\text{Entropia} = L \times \log_2(N)$$
  *(Onde $L$ é o comprimento da senha e $N$ é o tamanho do conjunto de caracteres).*
* **Proteção de Clipboard:** Cópia segura para a área de transferência com limpeza automática programada para reduzir a exposição em memória.

---

## ✨ Funcionalidades Principais

- [x] **Gerador Personalizável:** Seleção de maiúsculas, minúsculas, números e caracteres especiais.
- [x] **Filtro de Ambiguidade:** Opção para remover caracteres visualmente similares (ex: `0`, `O`, `l`, `1`, `I`).
- [x] **Modo Passphrase (Diceware):** Geração de frases-senha com palavras aleatórias e separadores configuráveis.
- [x] **Indicador de Força & Tempo de Quebra:** Estimativa realista contra ataques de dicionário e força bruta offline.
- [x] **Interface Responsiva & Dark Mode:** Design minimalista, intuitivo e acessível.
- [x] **Exportação Rápida:** Cópia com um clique e feedback visual instantâneo.

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologia | Propósito |
| :--- | :--- | :--- |
| **Linguagem** | [TypeScript](https://www.typescriptlang.org/) | Tipagem estática rigorosa e prevenção de erros em tempo de compilação |
| **Frontend** | [React](https://react.dev/) + [Vite](https://vitejs.dev/) | Renderização reativa e empacotamento ultrarrápido |
| **Estilização** | [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/) | Componentes acessíveis e interface moderna |
| **Criptografia** | [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) | Geração nativa de entropia com segurança criptográfica |
| **Análise de Força** | [@zxcvbn-ts/core](https://github.com/zxcvbn-ts/zxcvbn) | Avaliação heurística de resistência a ataques de força bruta |
| **Testes** | [Vitest](https://vitest.dev/) | Cobertura de testes unitários para o motor criptográfico |

---

## 📂 Estrutura do Projeto

```text
passforge/
├── public/
├── src/
│   ├── core/                  # Motor criptográfico isolado (lógica pura)
│   │   ├── crypto.ts          # Chamadas à Web Crypto API e amostragem
│   │   ├── entropy.ts         # Cálculo matemático de entropia
│   │   └── wordlist.ts        # Dicionário para passphrases (Diceware)
│   ├── components/            # Componentes React reutilizáveis
│   │   ├── PasswordDisplay.tsx
│   │   ├── StrengthMeter.tsx
│   │   └── OptionsPanel.tsx
│   ├── hooks/                 # Custom React Hooks
│   ├── types/                 # Definições de interfaces e tipos TypeScript
│   ├── App.tsx
│   └── main.tsx
├── tests/                     # Testes unitários do motor criptográfico
├── package.json
├── tsconfig.json
└── vite.config.ts

🚀 Como Executar o Projeto
Pré-requisitos

    Node.js (versão 18.x ou superior)

    Gerenciador de pacotes: npm, pnpm ou yarn

Instalação

    Clone o repositório:

Bash

git clone [https://github.com/seu-usuario/passforge.git](https://github.com/seu-usuario/passforge.git)
cd passforge

    Instale as dependências:

Bash

npm install

    Inicie o servidor de desenvolvimento:

Bash

npm run dev

    Acesse a aplicação no seu navegador: http://localhost:5173

🧪 Testes

Para executar a suíte de testes unitários e verificar a distribuição estatística do gerador:
Bash

npm run test

📄 Licença

Este projeto é distribuído sob a licença MIT. Consulte o arquivo LICENSE para mais detalhes.
