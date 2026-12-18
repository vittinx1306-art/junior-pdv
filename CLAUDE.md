# CLAUDE.md — Junior PDV | Beyond Retail

## 1. Identidade do projeto

**Junior PDV — Beyond Retail** é um sistema de ponto de venda e gestão operacional desenvolvido para a Mercearia Junior, uma pequena mercearia brasileira.

O objetivo é oferecer um sistema rápido, confiável, intuitivo e visualmente profissional, com foco nas operações reais do comércio.

O sistema deve ser simples de operar, mas rigoroso com dados financeiros, estoque e histórico de movimentações.

**Idioma:** Português brasileiro (pt-BR).  
**Moeda:** Real brasileiro (BRL).  
**Formato de datas:** DD/MM/AAAA.  
**Primeira versão:** aplicação local, sem login e sem backend.

## 2. Objetivos e princípios obrigatórios

- Priorizar velocidade e simplicidade nas operações do PDV.
- Desenvolver uma aplicação responsiva para computador, tablet e celular.
- Funcionar offline após o carregamento inicial e a instalação dos recursos necessários.
- Utilizar dados reais do banco local.
- Não criar métricas, produtos, vendas ou movimentações fictícias para simular funcionamento.
- Não apresentar botões sem funcionalidade.
- Não declarar uma funcionalidade concluída sem implementação real.
- Preservar a integridade dos dados financeiros.
- Não apagar silenciosamente registros históricos.
- Não complicar a experiência com recursos que não fazem parte do escopo.
- Preparar a arquitetura para futuras expansões sem implementá-las antecipadamente.

## 3. Tecnologias

Stack planejada:

- React.
- TypeScript.
- Vite.
- Tailwind CSS.
- Motion ou Framer Motion.
- Recharts.
- Lucide React.
- Dexie.js.
- IndexedDB.
- PWA.

Não adicionar bibliotecas sem necessidade justificada.

O banco principal da primeira versão será IndexedDB, acessado exclusivamente pela camada de dados.

Não utilizar localStorage como banco principal.

## 4. Identidade visual

Nome: **Junior PDV — Beyond Retail**.

### Paleta Pistachio

| Cor | Código |
|---|---|
| Forest Green | #1B3B1A |
| Deep Green | #2E5D2C |
| Pistachio Green | #5B8F43 |
| Bright Green | #8FCF6A |
| Soft Green | #C7E9A5 |
| Mist Green | #F3FBE6 |

Utilizar branco e tons neutros como cores de apoio.

### Diretrizes visuais

- Aparência premium, moderna e profissional.
- Tipografia Inter ou Manrope.
- Ícones Lucide.
- Glassmorphism seletivo, sem comprometer legibilidade.
- Sidebar flutuante com transparência controlada.
- Topbar translúcida.
- Gradientes discretos e iluminação difusa.
- Transições suaves e funcionais.
- Respeitar `prefers-reduced-motion`.
- Formulários, tabelas, valores financeiros e telas do PDV devem priorizar contraste e legibilidade.
- A tela de venda deve ser rápida, objetiva e sem animações desnecessárias.
- Não utilizar um template genérico de dashboard sem identidade própria.

## 5. Arquitetura

Organizar o projeto por funcionalidades e responsabilidades.

Estrutura sugerida:

```text
src/
├── app/
│   ├── routes/
│   ├── providers/
│   └── layout/
├── db/
│   ├── database.ts
│   ├── schema.ts
│   ├── migrations/
│   └── backup/
├── domain/
│   ├── sales/
│   ├── payments/
│   ├── inventory/
│   ├── cash/
│   └── finance/
├── features/
│   ├── dashboard/
│   ├── pos/
│   ├── products/
│   ├── inventory/
│   ├── customers/
│   ├── cash/
│   ├── expenses/
│   ├── reports/
│   └── settings/
├── components/
│   ├── ui/
│   └── shared/
├── hooks/
├── services/
├── types/
└── lib/
```

Ajustes na estrutura são permitidos quando houver justificativa arquitetural.

### Responsabilidades

- UI não deve acessar IndexedDB diretamente.
- Regras de negócio devem ficar na camada de domínio.
- Persistência deve ficar na camada de dados.
- Componentes devem ser reutilizáveis.
- Tipos TypeScript devem representar os dados reais.
- Operações financeiras e de estoque devem utilizar transações atômicas.

## 6. Escopo funcional

### 6.1 Dashboard

Exibir dados reais:

- Faturamento do dia.
- Quantidade de vendas.
- Ticket médio.
- Lucro bruto estimado.
- Produtos com estoque baixo.
- Situação do caixa.
- Gráfico de vendas dos últimos sete dias.
- Produtos mais vendidos.
- Distribuição por forma de pagamento.
- Vendas recentes.
- Acesso rápido a uma nova venda.

Não apresentar valores fictícios quando o banco estiver vazio. Utilizar estados vazios informativos.

### 6.2 PDV — Ponto de venda

Funcionalidades:

- Busca de produtos por nome.
- Busca por código interno.
- Busca por código de barras.
- Compatibilidade com leitor USB que funciona como teclado.
- Carrinho de compras.
- Alteração de quantidade.
- Remoção de itens.
- Descontos em valor fixo ou percentual.
- Cálculo automático de subtotal e total.
- Identificação opcional do cliente.
- Pagamento em dinheiro, Pix, débito e crédito.
- Pagamento dividido entre duas ou mais modalidades.
- Cálculo de troco.
- Finalização e registro da venda.
- Geração de comprovante digital.
- Impressão pelo navegador.

Não integrar máquinas de cartão nesta versão.

### 6.3 Produtos e categorias

Dados de cada produto:

- Nome.
- Código interno.
- Código de barras opcional.
- Categoria.
- Preço de custo.
- Preço de venda.
- Quantidade em estoque.
- Estoque mínimo.
- Unidade de medida.
- Status ativo/inativo.
- Data de criação e atualização.

Categorias iniciais:

1. Estivas ou mercearia.
2. Frios.
3. Bebidas.
4. Lanches.

Permitir criar, editar e desativar categorias.

Não apagar categorias ou produtos que possuam histórico relacionado.

### 6.4 Estoque

Funcionalidades:

- Entrada manual.
- Saída manual.
- Ajuste de estoque.
- Histórico de movimentações.
- Alertas de estoque baixo.
- Bloqueio de venda quando o estoque estiver zerado ou insuficiente.
- Exceção autorizada pelo administrador para venda com estoque insuficiente.

A exceção deve exigir confirmação explícita e justificativa, registrando a operação no histórico.

O sistema poderá registrar estoque negativo somente mediante essa exceção.

### 6.5 Clientes

Cadastro simples e opcional:

- Nome.
- Telefone.
- Observações.
- Data de cadastro.

O cadastro de clientes serve para identificação e histórico de compras.

**Não implementar fiado, dívidas, contas a receber, cobrança ou crédito de clientes.**

Nenhuma venda poderá ser finalizada com saldo pendente.

### 6.6 Financeiro e caixa

Funcionalidades:

- Abertura de caixa.
- Registro do saldo inicial.
- Entradas e saídas.
- Sangria.
- Suprimento.
- Despesas.
- Fechamento de caixa.
- Conferência do dinheiro físico.
- Comparação entre saldo esperado e saldo contado.
- Registro de divergências.
- Histórico de fechamentos.

O caixa deve distinguir dinheiro físico de valores recebidos por Pix, débito e crédito.

Não contabilizar pagamentos eletrônicos como dinheiro físico disponível.

### 6.7 Despesas

Permitir registrar:

- Descrição.
- Categoria.
- Valor.
- Data.
- Forma de pagamento.
- Observações opcionais.

Categorias iniciais sugeridas:

- Compra de mercadorias.
- Energia elétrica.
- Água.
- Transporte.
- Manutenção.
- Outras despesas.

Despesas pagas com dinheiro do caixa devem gerar saída correspondente.

Despesas pagas por outros meios devem ser registradas sem alterar artificialmente o saldo físico do caixa.

### 6.8 Relatórios

Disponibilizar:

1. Vendas por dia, semana e mês.
2. Produtos mais vendidos.
3. Lucro bruto estimado.
4. Formas de pagamento.
5. Movimentações e fechamentos de caixa.
6. Produtos com estoque baixo.
7. Histórico de cancelamentos.

Recursos:

- Filtros por período.
- Exportação CSV.
- Impressão pelo navegador, com possibilidade de salvar em PDF.

Os relatórios devem ser calculados a partir dos registros reais.

### 6.9 Configurações

Permitir configurar:

- Dados da Mercearia Junior.
- Limite de desconto.
- Estoque mínimo e preferências relacionadas.
- Preferências de caixa.
- Categorias.
- Backup e restauração.

### 6.10 Comprovantes

Gerar comprovantes com:

- Nome da Mercearia Junior.
- Data e horário.
- Número ou identificador da venda.
- Produtos.
- Quantidades.
- Preços unitários.
- Descontos.
- Formas de pagamento.
- Total.
- Valor recebido.
- Troco.

Permitir visualizar, imprimir e compartilhar quando suportado pelo navegador.

Não apresentar o comprovante como nota fiscal ou documento fiscal.

## 7. Regras de negócio obrigatórias

### 7.1 Dinheiro

- Nunca utilizar ponto flutuante como representação principal de valores monetários.
- Armazenar dinheiro em centavos inteiros.
- Utilizar funções centralizadas para cálculos e formatação BRL.
- Evitar arredondamentos inconsistentes.

### 7.2 Descontos

- Permitir desconto em valor fixo.
- Permitir desconto percentual.
- O limite máximo será configurável.
- Descontos acima do limite exigirão confirmação explícita do administrador.
- Registrar valor original, desconto, percentual ou modalidade aplicada e total final.
- Não permitir desconto que gere total negativo.
- Não permitir descontos superiores ao valor da venda.

Como existe apenas um administrador e não haverá login, não criar fluxo de aprovação entre usuários.

### 7.3 Pagamentos

- Não permitir vendas fiado.
- Não permitir finalizar vendas com valores pendentes.
- Permitir pagamentos divididos.
- A soma dos pagamentos deve corresponder ao total da venda, descontado eventual troco.
- Se houver pagamento excedente em dinheiro, calcular e devolver o troco.
- Não gerar crédito artificial para o cliente.
- Registrar individualmente cada modalidade de pagamento.

### 7.4 Estoque

- Bloquear vendas sem estoque suficiente por padrão.
- Permitir exceção mediante confirmação explícita do administrador.
- Registrar justificativa da exceção.
- Atualizar estoque automaticamente na venda.
- Restaurar estoque em cancelamentos.
- Registrar toda entrada, saída e ajuste.

### 7.5 Quantidades fracionadas

Permitir quantidades inteiras e fracionadas.

Exemplos:

- 1 unidade.
- 2 pacotes.
- 0,350 kg.
- 1,500 kg.
- 0,750 litro.

Cada produto terá unidade de medida definida.

Utilizar precisão decimal controlada para quantidades e regras consistentes de arredondamento monetário.

### 7.6 Histórico das vendas

Cada item de venda deverá preservar uma fotografia dos dados existentes no momento da operação:

- Nome do produto.
- Código.
- Código de barras, quando existente.
- Quantidade.
- Unidade.
- Preço de venda.
- Custo unitário.
- Desconto.
- Subtotal.

Alterações posteriores no cadastro não podem modificar vendas antigas.

O lucro bruto histórico deve utilizar o custo registrado na venda original.

### 7.7 Cancelamentos

- Permitir cancelar vendas finalizadas.
- Exigir justificativa.
- Não apagar a venda original.
- Registrar cancelamento no histórico.
- Reverter os efeitos financeiros.
- Restaurar o estoque.
- Manter rastreabilidade da operação.
- Impedir cancelamento duplicado.

### 7.8 Caixa

- Exigir abertura antes das operações que movimentem o caixa físico.
- Registrar entradas e saídas.
- Distinguir dinheiro físico e meios eletrônicos.
- Registrar sangria e suprimento.
- Não permitir alterações silenciosas em caixas fechados.
- Registrar divergências de fechamento.

### 7.9 Fornecedores e compras

**Fora do escopo da primeira versão.**

Não implementar cadastro de fornecedores nem módulo de compras.

A atualização de produtos, custos e estoque será manual.

## 8. Banco de dados

Utilizar Dexie.js sobre IndexedDB.

Tabelas planejadas:

- products
- categories
- stockMovements
- customers
- sales
- saleItems
- payments
- cashSessions
- cashMovements
- expenses
- auditLog
- settings

Não criar tabelas para dívidas, contas a receber, fornecedores ou compras nesta versão.

### Integridade

- Utilizar UUIDs.
- Registrar datas de criação e atualização.
- Registrar versão do esquema.
- Implementar migrações.
- Preservar relacionamentos históricos.
- Não excluir registros financeiros definitivamente.
- Utilizar transações atômicas para venda, pagamento, estoque e movimentação de caixa.
- Uma falha deve impedir que apenas parte da operação seja persistida.

### Venda atômica

A finalização de uma venda deve executar, em uma única transação:

1. Validar produtos e quantidades.
2. Validar estoque ou exceção autorizada.
3. Validar descontos.
4. Validar pagamentos.
5. Registrar venda.
6. Registrar itens e fotografias dos produtos.
7. Registrar pagamentos.
8. Atualizar estoque.
9. Registrar movimentações financeiras aplicáveis.

Se qualquer etapa falhar, reverter a operação inteira.

## 9. Backup e restauração

O sistema deve oferecer:

- Exportação manual de todos os dados em JSON.
- Identificação da versão do esquema.
- Data e hora do backup.
- Validação da estrutura antes da restauração.
- Verificação de integridade.
- Confirmação explícita antes de substituir dados existentes.
- Aviso de backup periódico.
- Tratamento de arquivos inválidos ou incompatíveis.

Nunca sobrescrever dados existentes antes de validar o arquivo de restauração.

O sistema deve deixar claro que o backup precisa ser baixado e armazenado pelo usuário em local seguro.

## 10. Segurança e acesso

- Apenas um administrador utilizará o sistema inicialmente.
- Não haverá tela de login na primeira versão.
- Não haverá níveis de permissão.
- Não haverá autenticação de operadores.
- Registrar operações relevantes no auditLog.
- Preparar a arquitetura para autenticação futura, sem implementá-la agora.

A ausência de login não deve ser apresentada como proteção contra acesso físico ao dispositivo ou ao navegador.

## 11. PWA e funcionamento offline

- Aplicação instalável quando suportado pelo navegador.
- Cache dos recursos essenciais.
- Funcionamento offline após o carregamento inicial.
- Dados persistidos em IndexedDB.
- Indicação clara do estado de conexão quando relevante.
- Não depender de chamadas de internet para operações locais.

## 12. Qualidade e testes

Utilizar Vitest para testes unitários e de integração quando aplicável.

Testar obrigatoriamente:

- Cálculo de totais.
- Descontos fixos e percentuais.
- Limites de desconto.
- Pagamentos divididos.
- Troco.
- Estoque insuficiente.
- Venda excepcional.
- Quantidades fracionadas.
- Atualização de estoque.
- Cancelamento e reversão.
- Abertura e fechamento de caixa.
- Despesas.
- Exportação e restauração de backup.
- Integridade das transações.

Não apagar o banco local para facilitar testes sem autorização explícita.

Não declarar testes executados se apenas foram escritos ou revisados.

Distinguir claramente:
- Código implementado.
- Testes escritos.
- Testes executados.
- Build executado.
- Funcionalidades ainda não verificadas.

## 13. Fora do escopo da primeira versão

Não implementar sem nova decisão explícita:

- Fiado e contas a receber.
- Cobrança de clientes.
- Fornecedores.
- Módulo de compras.
- Integração fiscal ou emissão de NFC-e.
- Integração com máquinas de cartão.
- Gestão multiusuário.
- Login obrigatório.
- Backend e sincronização em nuvem.
- Aplicativo nativo.
- Integrações externas não aprovadas.

## 14. Protocolo de trabalho

Antes de implementar:

1. Ler este arquivo.
2. Consultar os agentes relevantes.
3. Consultar as Skills disponíveis.
4. Entender a arquitetura existente.
5. Identificar dependências e impactos.
6. Planejar a implementação.
7. Definir critérios de aceitação.

Durante o desenvolvimento:

- Não modificar funcionalidades sem necessidade.
- Não duplicar regras de negócio.
- Não ignorar erros.
- Não utilizar dados fictícios como substitutos de funcionalidades.
- Não instalar dependências sem justificativa.
- Não criar abstrações excessivas.

Ao concluir uma tarefa, informar:

1. O que foi implementado.
2. Quais arquivos foram criados ou alterados.
3. Quais regras de negócio foram aplicadas.
4. Quais testes foram escritos.
5. Quais testes foram realmente executados.
6. O que ainda está pendente.
7. Limitações conhecidas.

**Regra final:** a integridade financeira e a preservação dos dados têm prioridade sobre velocidade de implementação ou aparência visual.
