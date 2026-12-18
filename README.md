Vou ler a skill de Premium UI Design para te explicar com base no que ela realmente diz.

Li a skill. Ela define o Junior PDV como um sistema de ponto de venda para uma pequena mercearia/loja de conveniência brasileira, e a interface deve parecer um **produto comercial polido**, não um painel administrativo genérico, sem perder a rapidez no uso diário.

## Cores da identidade visual (paleta Pistachio)

| Cor | Código | Papel sugerido |
|---|---|---|
| Verde floresta | `#1B3B1A` | O mais escuro, bom para textos importantes e fundos fortes |
| Verde profundo | `#2E5D2C` | Cor principal de marca, botões e elementos de destaque |
| Pistache | `#5B8F43` | Tom intermediário, ícones e estados ativos |
| Verde vivo | `#8FCF6A` | Destaques e acentos |
| Verde suave | `#C7E9A5` | Fundos de realce e selos |
| Verde névoa | `#F3FBE6` | Fundos de página e áreas claras |

Além dessas, usa-se **branco e cinzas neutros** nas superfícies de leitura. A regra de ouro é que **verde claro nunca deve ser usado em texto pequeno sobre fundo branco**, porque o contraste fica baixo e a leitura sofre.

**Tipografia e ícones:** fonte Inter ou Manrope, e ícones da biblioteca Lucide.

**Direção visual:** premium e moderno, com um *glassmorphism* contido. Glassmorphism é o efeito de vidro fosco, com translucidez e desfoque. Pode aparecer em uma barra lateral flutuante e na barra superior, mas formulários, tabelas, totais e dados financeiros devem ficar em superfícies sólidas e de alto contraste. Nem tudo deve ser translúcido.

## Princípios de UX

- **Velocidade e clareza antes de decoração**, principalmente na tela do PDV (a tela de vendas).
- **Hierarquia clara:** espaçamento previsível, rótulos legíveis e uma ação principal óbvia em cada tela.
- **Estados vazios que orientam:** quando não há dados, a tela explica o que a pessoa pode fazer em seguida.
- **Todos os estados cobertos:** carregamento, sucesso, validação e erro.
- **Animações sutis**, que respeitam a preferência do sistema de reduzir movimento (`prefers-reduced-motion`).
- **Nada de controles decorativos** que não fazem nada.
- **Nada de métricas, atividades ou dados de negócio falsos** apresentados como se fossem reais.

## Cuidados com responsividade

A skill exige que o layout funcione em **desktop, tablet e celular**. Na prática, isso significa:

- O layout precisa se adaptar a telas estreitas (item 3 do checklist).
- Totais e valores financeiros devem ser fáceis de enxergar em qualquer tamanho de tela.
- Foco, hover, estados desabilitados, carregamento e erro precisam existir em todos os tamanhos.

A skill não detalha números específicos, como larguras de quebra de layout ou tamanho mínimo de botões. Isso fica para definirmos na hora de construir. Como a loja pode usar tablet ou celular no balcão, vale pensar em botões grandes o bastante para toque.

## Checklist de revisão da skill

1. A ação principal é óbvia?
2. Um operador de loja entende a tela sem treinamento?
3. O layout se adapta a telas estreitas?
4. Totais e valores importantes são fáceis de ler rapidamente?
5. O contraste é suficiente?
6. Foco, hover, desabilitado, carregamento e erro estão cobertos?
7. As animações respeitam a redução de movimento?

**Regra para alterações:** em telas já existentes, preservar os tokens de marca (cores, fontes e espaçamentos já definidos) e evitar redesenhar o que não tem relação com o pedido.

Quando quiser, podemos começar pelo plano da tela do PDV, ainda sem código, definindo o que fica visível, o que é ação principal e como ela se reorganiza no tablet e no celular.
