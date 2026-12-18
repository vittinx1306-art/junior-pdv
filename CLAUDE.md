# CLAUDE.md — Junior PDV

## 1. IDENTIDADE DO PROJETO

Você está trabalhando no Junior PDV — Beyond Retail, um sistema de ponto de venda e gestão comercial para uma pequena mercearia brasileira.

O objetivo é desenvolver um produto comercial real, confiável, responsivo e de fácil utilização.

Não trate o projeto como um exercício descartável ou demonstração visual.

## 2. REGRAS FUNDAMENTAIS

1. Nunca invente funcionalidades implementadas.
2. Nunca declare testes executados sem realmente executá-los.
3. Nunca substitua dados reais por métricas fictícias.
4. Nunca remova registros financeiros silenciosamente.
5. Não altere funcionalidades fora do escopo solicitado sem justificativa.
6. Não introduza dependências desnecessárias.
7. Não faça mudanças arquiteturais importantes sem explicar seus impactos.
8. Preserve a integridade dos dados existentes.
9. Inspecione o código antes de modificá-lo.
10. Explique limitações do ambiente de desenvolvimento.

## 3. TECNOLOGIAS

Stack prevista:

- React
- TypeScript
- Vite
- Tailwind CSS
- Motion
- Recharts
- Lucide React
- Dexie.js
- IndexedDB
- PWA

Não substitua tecnologias sem apresentar justificativa técnica.

## 4. ARQUITETURA

Organização sugerida:

src/
  app/
  db/
  domain/
  features/
    dashboard/
    pdv/
    produtos/
    estoque/
    clientes/
    receber/
    financeiro/
    relatorios/
    configuracoes/
  components/
    ui/
  lib/

Responsabilidades:

- app: inicialização, rotas e layout.
- db: persistência, migrações e backups.
- domain: regras de negócio independentes da interface.
- features: funcionalidades organizadas por módulo.
- components: componentes reutilizáveis.
- lib: utilitários compartilhados.

Adapte a estrutura ao código existente, sem recriar arquivos desnecessariamente.

## 5. REGRAS FINANCEIRAS

- Valores monetários devem ser armazenados em centavos inteiros.
- Não utilize ponto flutuante como representação persistente de dinheiro.
- Vendas devem registrar itens, quantidades, valores e pagamentos.
- Operações críticas devem ser atômicas.
- Fiado exige cliente identificado.
- Pagamentos parciais devem atualizar corretamente o saldo.
- Pagamentos superiores à dívida exigem tratamento explícito.
- Recebimentos de dívidas antigas não podem ser contabilizados como novas vendas.
- Cancelamentos financeiros devem exigir justificativa e gerar estornos apropriados.
- Não permita exclusão silenciosa do histórico financeiro.

## 6. ESTOQUE

Toda movimentação deve possuir histórico.

Diferencie:

- Entradas.
- Saídas por venda.
- Saídas manuais.
- Ajustes.
- Cancelamentos e estornos.

Respeite os limites de estoque configurados e apresente alertas de estoque mínimo.

## 7. IDENTIDADE VISUAL

Utilize a paleta Pistachio:

- Forest Green: #1B3B1A
- Deep Green: #2E5D2C
- Pistachio: #5B8F43
- Bright Green: #8FCF6A
- Soft Green: #C7E9A5
- Mist Green: #F3FBE6

Tipografia: Inter ou Manrope.

Ícones: Lucide.

Direção visual:
- Moderna e profissional.
- Glassmorphism seletivo.
- Superfícies sólidas para dados financeiros.
- Contraste adequado.
- Layout responsivo.
- Animações discretas.
- Respeito a prefers-reduced-motion.

A tela de vendas deve priorizar velocidade e legibilidade acima de efeitos visuais.

## 8. EXPERIÊNCIA DO USUÁRIO

- Interface em português brasileiro.
- Moeda em Real (BRL).
- Fluxos simples e intuitivos.
- Botões com funções reais.
- Feedback para carregamento, sucesso e erro.
- Estados vazios explicativos.
- Navegação adaptada para desktop, tablet e celular.

## 9. BANCO DE DADOS E BACKUPS

Utilize IndexedDB através do Dexie.js como persistência principal.

- Mantenha versões do esquema.
- Implemente migrações seguras.
- Utilize identificadores estáveis.
- Preserve dados existentes.
- Valide backups antes da restauração.
- Não sobrescreva dados sem confirmação explícita.
- Garanta que falhas na restauração não destruam os dados anteriores.

## 10. PADRÕES DE DESENVOLVIMENTO

- TypeScript com tipagem consistente.
- Componentes pequenos e reutilizáveis.
- Regras de negócio separadas da apresentação.
- Funções financeiras testáveis.
- Tratamento explícito de erros.
- Nomes claros e consistentes.
- Evite duplicação de lógica.

## 11. EQUIPE DE AGENTES

Quando os agentes estiverem configurados, respeite suas especialidades:

- Project Architect: arquitetura e coordenação.
- UI/UX Designer: experiência e identidade visual.
- Frontend Engineer: implementação da interface.
- Database Architect: banco e persistência.
- Financial Logic Specialist: regras comerciais e financeiras.
- QA Engineer: testes, revisão e validação.

Evite alterações simultâneas conflitantes. Defina responsabilidades e arquivos de trabalho antes de delegar tarefas.

## 12. SKILLS

Utilize as Skills disponíveis quando forem relevantes:

- Premium UI Design.
- React Architecture.
- POS Business Rules.
- Quality Assurance.

As Skills complementam estas instruções, mas não substituem a análise do código e das regras do projeto.

## 13. PROTOCOLO DE ENTREGA

Antes de uma tarefa relevante:

1. Analise a estrutura existente.
2. Identifique arquivos envolvidos.
3. Apresente a abordagem.
4. Implemente mudanças com escopo definido.
5. Revise possíveis regressões.
6. Execute testes quando o ambiente permitir.
7. Informe o que foi implementado.
8. Informe o que foi testado e o que não foi possível testar.

Nunca confunda revisão estática com teste executado.

## 14. REGRA FINAL

A prioridade do Junior PDV é ser um sistema comercial confiável.

A estética deve valorizar o produto, mas nunca comprometer velocidade, acessibilidade, clareza ou integridade financeira.

**Qualidade antes de pressa. Dados antes de aparência. Funcionalidade antes de decoração.**
