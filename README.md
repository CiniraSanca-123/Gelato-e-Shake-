
# 🍦 Gelato & Shake — Plataforma de Cardápio Digital e Delivery

Aplicação web full-stack para pedidos online de sorvetes artesanais e milkshakes, desenvolvida com foco em experiência mobile-first, personalização de sabores e gestão de entregas.

## 🚀 Tecnologias Utilizadas

* **Front-end:** React, TypeScript,Tailwind
* **Back-end:** Node.js, Express
* **Banco de Dados:** SQL (PostgreSQL)
* **Autenticação:** JWT (JSON Web Token) & Bcrypt

## ✨ Funcionalidades

- [x] Protótipo navegável com vitrine de destaques e filtros dietéticos (*Vegano*, *Sem lactose*, *Zero açúcar*)
- [x] Personalização dinâmica de tamanhos, sabores e adicionais
- [x] Carrinho interativo com cálculo de frete por bairro e opção de retirada
- [x] Regras de horário de funcionamento e alerta de encerramento de delivery
- [ ] Cadastro e login de clientes com endereços salvos (SQL)
- [ ] Integração do checkout com API REST e histórico de pedidos
- [ ] Painel administrativo para pausar sabores e gerenciar pedidos

## 🗂️ Estrutura do Projeto

```text
├── frontend/          # Aplicação React (componentes, páginas, assets)
├── backend/           # API Node.js (rotas, controllers, conexão SQL)
├── database/          # Scripts SQL de criação de tabelas e seeds
└── README.md
```

## ⚙️ Como Rodar Localmente

### Pré-requisitos
* Node.js (v18 ou superior)
* Gerenciador de pacotes (`npm` ou `yarn`)
* Banco de dados SQL rodando localmente

### 1. Clonar o repositório
```bash
git clone https://github.com/CiniraSanca-123/Gelato-e-Shake-.
cd gelato-e-shake-
```

### 2. Configurar o Back-end
```bash
cd backend
npm install
cp .env.example .env   # Configure suas credenciais do banco SQL e chave JWT
npm run dev
```

### 3. Configurar o Front-end
> **Em desenvolvimento.** Hoje o repositório contém o protótipo em HTML (`index.html`). O back-end e o banco de dados estão sendo construídos.
```bash
cd frontend
npm install
npm run dev
```

## 🔌 Principais Endpoints da API

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Cadastro de novo cliente |
| `POST` | `/api/auth/login` | Autenticação e retorno de token |
| `GET` | `/api/cardapio` | Lista categorias, produtos, sabores e adicionais |
| `POST` | `/api/pedidos` | Cria um novo pedido a partir do carrinho |

## 📄 Licença

Este projeto está sob a licença MIT.
