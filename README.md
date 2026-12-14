<div align="center">

# 🧮 Calculadora de Bobinas

**Ordens de serviço e cálculo de corte de bobinas: largura necessária, melhor bobina e aproveitamento.**

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-state-433E38?style=for-the-badge)

![Vitest](https://img.shields.io/badge/testes-Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![ESLint](https://img.shields.io/badge/lint-ESLint_+_Prettier-4B32C3?style=flat-square&logo=eslint&logoColor=white)
![Husky](https://img.shields.io/badge/pre--commit-Husky-42b983?style=flat-square)

</div>

---

## ✨ O que faz

| | |
|---|---|
| 🔐 **Login** | Autenticação de usuários com Supabase Auth |
| 📋 **Ordens de serviço** | Criar, listar e acompanhar OS (aberta, fechada ou cancelada), com cliente e itens |
| 📐 **Itens da OS** | Cada item tem largura, comprimento, repetições e quantidade (em mm) |
| 🧮 **Cálculo da bobina** | Soma a largura dos itens + folga lateral e sugere a **menor bobina** que comporta tudo |
| 📊 **Aproveitamento** | Percentual de uso da bobina com cor: 🟢 ≥ 85% · 🟡 70–85% · 🔴 < 70% |

## 🚀 Como rodar

```bash
git clone https://github.com/Barbosinha04/calculadora.git
cd calculadora
npm install
cp .env.example .env   # preencha com a URL e a chave anon do seu projeto Supabase
npm run dev
```

Testes das regras de cálculo:

```bash
npx vitest
```

## 🧱 Estrutura

```
src/
├── lib/calculations.ts     regras de cálculo (largura, melhor bobina, aproveitamento) + testes
├── lib/supabase.ts         cliente Supabase
├── hooks/                  useAuth e useOS
├── stores/                 estado global com Zustand
├── components/os/          formulário, tabela e linhas de OS e itens
├── components/bobina/      resultado do cálculo
├── components/ui/          Button, Input, Modal, Badge, Spinner
└── pages/Dashboard.tsx     tela principal
```

> 🔒 A chave `anon` do Supabase é pública por natureza; a proteção dos dados vem do **Row Level Security (RLS)** ativado nas tabelas.
