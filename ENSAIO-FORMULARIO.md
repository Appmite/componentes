# Duas instâncias de MenuX no mesmo formulário

Estudo de [Appmite #6](https://github.com/Appmite/Appmite/issues/6), [RCF #3](https://github.com/Appmite/RCF-transversal/issues/3) e [RCF #6](https://github.com/Appmite/RCF-transversal/issues/6). Os blobs transferidos são idênticos aos de origem. Executou-se o grafo de origem, que ainda fornece NavIcon. A prova não atribui autonomia ao acervo migrado.

## Experimento

Usar o [ambiente de navegador isolado](https://github.com/Appmite/Appmite/blob/dev/docs/ensaio-dom.md). Montar ButtonX com caption Abrir e ariaLabel Detalhes. O elemento raiz é LABEL. Sem controle associado, não apareceu button, input, link com destino ou tabindex. Montar MenuX com `itens` vazio produziu uma div e um input. O nome inglês `items` não cumpre IMenuX.

Repetir com caption A e uma entrada de tipo button, legenda Inside. Variar dropdown, vertical e horizontal com checked falso e verdadeiro. Nas seis montagens o primeiro rótulo aponta ao id do radio. Clicar no rótulo marca o radio inicialmente desmarcado e mantém o já marcado. Em nenhuma apareceu aria-expanded. O teste não inferiu visibilidade do painel a partir de checked.

Em um formulário vazio montar ButtonX com legenda Solo e dois MenuX, A e B, sem escopo personalizado. Cada menu contém um item de tipo button com legenda Item A ou Item B. Serializar o interior de body. Carregar a marcação em outro contexto de Chrome offline, com JavaScript desativado e sem estilos externos. Usar cliques reais nos rótulos, conferir checked e ler a lista ordenada de FormData pela ferramenta de inspeção. Nenhum script da aplicação roda no segundo contexto.

| Etapa | A | B | Pares observados |
|---|---|---|---|
| Inicial e após clicar Solo | livre | livre | nenhum |
| Abrir A | marcado | livre | global_menu = on |
| Clicar A de novo | marcado | livre | global_menu = on |
| Abrir B | livre | marcado | global_menu = on |
| Pressionar Escape após B | livre | marcado | seleção preservada |

## Interpretação e decisão

O identificador único de cada painel não separa os grupos de radio. A [regra de agrupamento HTML](https://html.spec.whatwg.org/multipage/input.html#radio-button-state-(type=radio)) e a [construção da lista de envio](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#constructing-the-entry-list) explicam por que seleção de navegação e dados do formulário podem interferir. O par observado seria indistinguível entre A e B. Esta prova caracteriza o legado. Não demonstrou envio a servidor.

| Necessidade | Alternativa a comparar | Condição de aprovação |
|---|---|---|
| Mostrar destinos | [Divulgação nativa](https://html.spec.whatwg.org/multipage/interactive-elements.html#the-details-element) com links | Teclado, fechar e reabrir, dois grupos independentes e zero par adicional. |
| Abrir superfície não modal | [Popover declarativo](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/popover) | Comparar fechamento externo, Escape e retorno de foco. Manter acesso ao conteúdo em ambiente sem suporte. |
| Executar comandos de menu | [Padrão de botão de menu](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/) | Distinguir ativação, setas, item desabilitado, submenu, cancelamento e retorno de foco. O popover por si só não prova navegação de comandos. |
| Ajustar apresentação | [Detecção de suporte CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@supports) | Estilo básico útil antes da melhoria, sem confundir suporte sintático com semântica ou envio. |

Preservar a associação de rótulo quando for intencional. Para ações auxiliares, exigir igualdade exata dos pares de dados antes e depois de abrir cada menu. Repetir com dois formulários, nomes coincidentes do hospedeiro, duas instâncias aninhadas, reset, teclado, RTL e remoção. Nenhum selo de compatibilidade pode decorrer de uma serialização estática isolada.
