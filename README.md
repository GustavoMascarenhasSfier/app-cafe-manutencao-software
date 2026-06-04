# ☕ Software Café — A Sua Cafeteria Tech

Aplicação web de e-commerce para uma cafeteria, desenvolvida com React, TypeScript e Vite. Permite que usuários naveguem pelo catálogo de cafés, adicionem itens ao carrinho, finalizem pedidos com endereço de entrega e forma de pagamento, além de oferecer páginas institucionais como franquia, tutorial e contato.

---

## 📋 Índice

- [Funcionalidades](#-funcionalidades)
- [Páginas da Aplicação](#-páginas-da-aplicação)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação e Execução](#-instalação-e-execução)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Catálogo de Cafés](#-catálogo-de-cafés)
- [Fluxo de Compra](#-fluxo-de-compra)
- [Scripts Disponíveis](#-scripts-disponíveis)

---

## ✨ Funcionalidades

- **Catálogo de cafés** com 14 tipos diferentes, cada um com nome, descrição, preço e tags de categoria
- **Carrinho de compras** persistido no `localStorage`, com controle de quantidade por item
- **Checkout completo** com formulário de endereço de entrega e escolha de forma de pagamento
- **Preenchimento automático de endereço** via API do ViaCEP ao digitar o CEP
- **Confirmação de pedido** com resumo de entrega exibido após finalização
- **Página de Franquia** com formulário de interesse para novos franqueados
- **Tutorial** com guia passo a passo de como comprar e vídeos sobre o mundo do café
- **Página de Contato** e **Sobre Nós**
- **Navbar responsiva** com destaque da rota ativa e ícone de carrinho

---

## 📄 Páginas da Aplicação

| Rota | Página | Descrição |
|---|---|---|
| `/` | Home | Página inicial com destaques, dicas de preparo e menu de navegação |
| `/loja` | Loja | Catálogo completo de cafés com adicionar ao carrinho |
| `/checkout` | Checkout | Formulário de endereço + resumo do pedido + pagamento |
| `/sobre-nos` | Sobre Nós | Informações institucionais sobre a cafeteria |
| `/tutorial` | Faça Você Mesmo | Guia de compra e vídeos educativos sobre café |
| `/franqueado` | Seja um Franqueado | Formulário de interesse em franquia com dados financeiros |
| `/contato` | Contato | Formulário ou informações de contato |
| `/mensagem` | Mensagem | Página de confirmação após envio de formulário de franquia |

---

## 🛠 Tecnologias Utilizadas

| Tecnologia | Versão | Uso |
|---|---|---|
| [React](https://react.dev/) | 19.x | Biblioteca principal de UI |
| [TypeScript](https://www.typescriptlang.org/) | 5.8.x | Tipagem estática |
| [Vite](https://vitejs.dev/) | 6.x | Bundler e servidor de desenvolvimento |
| [React Router DOM](https://reactrouter.com/) | 7.x | Roteamento entre páginas |
| [Ant Design (antd)](https://ant-design.antgroup.com/) | 5.x | Componentes de UI (Layout, Menu, Form, Button, Input) |
| [React Hook Form](https://react-hook-form.com/) | 7.x | Gerenciamento e validação de formulários |
| [Zod](https://zod.dev/) | 3.x | Schema de validação integrado com React Hook Form |
| [Phosphor React](https://phosphoricons.com/) | 1.x | Ícones (ShoppingCart, Package, Timer, Coffee) |
| [React Icons](https://react-icons.github.io/react-icons/) | 5.x | Ícones adicionais |
| [Font Awesome](https://fontawesome.com/) | 6.x | Ícones (carrinho, loja, contato, WhatsApp) |
| [ViaCEP API](https://viacep.com.br/) | — | Preenchimento automático de endereço pelo CEP |

---

## ✅ Pré-requisitos

Antes de começar, certifique-se de ter instalado na sua máquina:

- **Node.js** versão 18 ou superior → [Download](https://nodejs.org/)
- **npm** (vem junto com o Node.js) ou **yarn**

Para verificar se já está instalado:

```bash
node --version
npm --version
```

---

## 🚀 Instalação e Execução

### 1. Clone ou extraia o projeto

Se recebeu o projeto como `.zip`, extraia-o. Se for via Git:

```bash
git clone <url-do-repositorio>
cd app-cafe-manutencao-software-main
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

A aplicação estará disponível em **http://localhost:5173** (porta padrão do Vite).

---

## 📁 Estrutura de Pastas

```
app-cafe-manutencao-software-main/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/                     # Imagens, SVGs e ícones
│   │   ├── Cafes/                  # SVGs individuais de cada café (14 arquivos)
│   │   ├── Icons/                  # Ícones de investimento, retorno e faturamento
│   │   └── *.png / *.svg / *.jpg   # Banners, logos e imagens diversas
│   │
│   ├── components/
│   │   ├── CardCafes/
│   │   │   └── CatalogCoffee.tsx   # Array de dados dos 14 cafés disponíveis
│   │   ├── CheckoutConfim/
│   │   │   └── index.tsx           # Tela de confirmação após pedido finalizado
│   │   ├── CheckoutForm/
│   │   │   └── index.tsx           # Formulário de endereço + resumo do carrinho
│   │   └── Layout/
│   │       └── PageTemplate.tsx    # Template global: Header (navbar) + Content + Footer
│   │
│   ├── pages/
│   │   ├── Home/                   # Página inicial
│   │   ├── Loja/                   # Catálogo de cafés + carrinho
│   │   ├── Checkout/               # Finalização do pedido
│   │   ├── Franqueado/             # Página de franquia com formulário
│   │   ├── Tutorial/               # Guia de uso e vídeos
│   │   ├── Contato/                # Página de contato
│   │   ├── SobreNos/               # Sobre a empresa
│   │   └── Mensagem/               # Confirmação pós-formulário de franquia
│   │
│   ├── types/
│   │   └── types.ts                # Tipos TypeScript e schemas Zod globais
│   │
│   ├── App.tsx                     # Configuração de rotas da aplicação
│   └── main.tsx                    # Ponto de entrada (ReactDOM.render)
│
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## ☕ Catálogo de Cafés

A aplicação conta com 14 opções de café, organizadas por categorias/tags:

| # | Nome | Tags |
|---|---|---|
| 1 | Expresso Tradicional | Tradicional |
| 2 | Expresso Americano | Tradicional |
| 3 | Expresso Cremoso | Tradicional |
| 4 | Expresso Gelado | Tradicional, Gelado |
| 5 | Café com Leite | Tradicional, Com Leite |
| 6 | Latte | Tradicional, Com Leite |
| 7 | Capuccino | Tradicional, Com Leite |
| 8 | Macchiato | Tradicional, Com Leite |
| 9 | Mocaccino | Tradicional, Com Leite |
| 10 | Chocolate Quente | Especial, Com Leite |
| 11 | Cubano | Especial, Alcoólico, Gelado |
| 12 | Havaiano | Especial |
| 13 | Árabe | Especial |
| 14 | Irlandês | Especial, Alcoólico |

Todos os itens custam **R$ 9,90** e possuem ilustrações SVG individuais.

---

## 🛒 Fluxo de Compra

1. **Loja** → Usuário seleciona a quantidade de cada café e clica no ícone de carrinho para adicionar
2. Os itens são salvos no `localStorage` com id, nome, imagem, preço e quantidade
3. **Checkout** → Usuário acessa pelo ícone de carrinho na navbar
   - Preenche o CEP → endereço preenchido automaticamente via ViaCEP
   - Preenche número, complemento e seleciona forma de pagamento (Crédito, Débito, Dinheiro ou Pix)
   - Vê o resumo dos itens com subtotal, frete (R$ 3,50) e total
4. Ao confirmar, o carrinho é limpo do `localStorage` e o usuário vê a **tela de confirmação** com os dados de entrega

---

## 📦 Scripts Disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o servidor de desenvolvimento com hot-reload |
| `npm run build` | Compila o TypeScript e gera o build de produção em `/dist` |
| `npm run preview` | Pré-visualiza o build de produção localmente |
| `npm run lint` | Executa o ESLint para verificar problemas no código |

---

## 🔗 Dependências Externas

- **ViaCEP** (`https://viacep.com.br/ws/{cep}/json/`) — API pública e gratuita usada para buscar logradouro, bairro, cidade e UF a partir do CEP digitado no checkout. Não requer autenticação.

---

> Projeto desenvolvido como aplicação de e-commerce de cafeteria com foco em React moderno, validação de formulários com Zod e experiência de compra fluida.
