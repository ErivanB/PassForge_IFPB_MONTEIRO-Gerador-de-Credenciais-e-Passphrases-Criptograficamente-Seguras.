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
