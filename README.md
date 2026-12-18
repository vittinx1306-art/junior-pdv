# 🌿 Junior PDV — Beyond Retail

**Sistema de ponto de venda e gestão comercial para a Mercearia Junior.**

O Junior PDV é uma aplicação web desenvolvida para simplificar as operações de uma pequena mercearia, reunindo vendas, controle de estoque, gestão financeira e relatórios em uma única plataforma.

O projeto tem como prioridade a confiabilidade dos dados, a facilidade de utilização e a eficiência nas operações diárias.

---

## 🎯 Objetivo

Desenvolver um sistema de gestão comercial moderno, intuitivo e responsivo, adequado à realidade de pequenos estabelecimentos brasileiros.

O Junior PDV busca substituir controles manuais e informações dispersas por uma solução centralizada, com histórico confiável e dados organizados.

## ✨ Funcionalidades planejadas

### Ponto de venda
- Busca de produtos por nome e código de barras.
- Carrinho de compras.
- Descontos fixos e percentuais.
- Pagamentos em dinheiro, Pix, débito e crédito.
- Pagamentos divididos.
- Cálculo automático de troco.
- Comprovantes digitais e impressão.

### Produtos e estoque
- Cadastro e gerenciamento de produtos.
- Categorias personalizáveis.
- Controle de preços e custos.
- Movimentações de estoque.
- Alertas de estoque baixo.
- Suporte a quantidades fracionadas.
- Controle de vendas excepcionais com estoque insuficiente.

### Financeiro
- Abertura e fechamento de caixa.
- Entradas e saídas.
- Sangria e suprimento.
- Registro de despesas.
- Conferência de valores.
- Histórico financeiro.

### Relatórios
- Vendas por período.
- Produtos mais vendidos.
- Lucro bruto estimado.
- Formas de pagamento.
- Movimentações de caixa.
- Estoque baixo.
- Histórico de cancelamentos.

### Backup
- Exportação de dados em JSON.
- Restauração com validação.
- Controle de versão do banco.
- Proteção contra substituição acidental de dados.

---

## 🎨 Identidade visual

O projeto utiliza uma identidade visual própria, baseada na paleta **Pistachio**.

| Cor | Código |
|---|---|
| Forest Green | `#1B3B1A` |
| Deep Green | `#2E5D2C` |
| Pistachio Green | `#5B8F43` |
| Bright Green | `#8FCF6A` |
| Soft Green | `#C7E9A5` |
| Mist Green | `#F3FBE6` |

A interface busca combinar estética premium, legibilidade e praticidade.

## 🛠️ Tecnologias planejadas

| Tecnologia | Finalidade |
|---|---|
| React | Interface |
| TypeScript | Tipagem e segurança |
| Vite | Desenvolvimento e build |
| Tailwind CSS | Estilização |
| Motion | Animações |
| Recharts | Gráficos |
| Lucide React | Ícones |
| Dexie.js | Persistência local |
| IndexedDB | Banco de dados |
| PWA | Instalação e funcionamento offline |

## 🏗️ Arquitetura

O projeto será organizado por funcionalidades e responsabilidades, separando:

- Interface e componentes.
- Regras de negócio.
- Persistência de dados.
- Serviços e utilitários.
- Testes e validações.

O banco local será baseado em IndexedDB, utilizando Dexie.js.

As operações de venda, pagamento e estoque deverão preservar a integridade dos dados por meio de transações atômicas.

## 📌 Decisões importantes do projeto

- Aplicação inicialmente local, sem backend.
- Sem login na primeira versão.
- Um único administrador.
- Sem vendas fiado.
- Sem contas a receber.
- Pagamentos divididos permitidos.
- Descontos sujeitos a limite configurável.
- Histórico das vendas preservado.
- Cancelamentos com justificativa e reversão.
- Fornecedores e módulo de compras fora do escopo inicial.
- Backup manual como mecanismo de proteção dos dados.

## 📂 Estrutura de documentação

```text
junior-pdv/
├── README.md
├── CLAUDE.md
└── .claude/
    └── agents/
        ├── project-architect.md
        ├── ui-ux-designer.md
        ├── frontend-engineer.md
        ├── database-architect.md
        ├── financial-logic-specialist.md
        └── qa-engineer.md
```

## 🚧 Status do desenvolvimento

**Fase atual: Planejamento e especificação.**

O projeto está em fase de organização arquitetural e definição das regras de negócio.

As funcionalidades descritas neste README representam o escopo planejado, não funcionalidades já implementadas.

A implementação, os testes e a validação serão realizados progressivamente.

## 🧪 Qualidade e confiabilidade

O desenvolvimento seguirá critérios de qualidade que incluem:

- Testes unitários e de integração.
- Validação das regras financeiras.
- Integridade do estoque.
- Preservação do histórico.
- Segurança de backup e restauração.
- Responsividade e acessibilidade.

## 📜 Licença

Licença ainda não definida.

---

**Junior PDV — Beyond Retail**

*Mais controle, mais organização e uma gestão melhor para o comércio.*
