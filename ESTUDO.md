# Estudo de caso · migração e custo de CSS

Em 26/12/2026 a revisão de [Appmite 833d3ed](https://github.com/Appmite/Appmite/tree/833d3ed/src/scripts/components) foi comparada com [componentes 50450b8](https://github.com/Appmite/componentes/tree/50450b8/src/scripts/components). As quatro entradas de [proveniência](README.md) têm os mesmos objetos Git. A pergunta seguinte é se uma folha pode ser compilada de forma isolada e com que custo.

## Reprodução

Usar Node 22.21.0 e Dart Sass 1.93.2 da mesma instalação nos dois diretórios. Para cada arquivo SCSS, chamar o compilador Sass diretamente, sem caminho de carga adicional, uma vez com estilo expanded e outra com compressed. Medir a string CSS em UTF-8, depois gzipSync e brotliCompressSync com os padrões do módulo zlib dessa versão de Node. Comparar as strings antes de comprimir. Não incluir mapa, quebra de linha adicional ou envelope HTTP.

| MenuX.scss | CSS em bytes | gzip | Brotli |
|---|---:|---:|---:|
| Appmite, expandido | 341 | 238 | 186 |
| componentes, expandido | 341 | 238 | 186 |
| Appmite, minificado | 227 | 174 | 113 |
| componentes, minificado | 227 | 174 | 113 |

A saída minificada foi idêntica nos dois locais. No recorte isolado, a minificação retirou 114 bytes antes da compressão e 73 depois de Brotli. A folha não cobre sozinha as classes utilitárias do TSX. Não extrapolar esses valores para o custo da aplicação ou para uma classificação Vanilla CSS.

Na compilação isolada com estilo compressed de **ButtonX.scss**, as duas origens interromperam na primeira linha ao resolver o módulo relativo de variáveis. Em Appmite existe src/scss/global/_variables.scss, enquanto a folha procura src/scss/variables. O segundo import, common, também depende de um recurso da árvore original. Nenhuma substituição foi presumida. Comparar as definições e a ordem de cascata antes de mudar o contrato. O erro preexiste na origem e impede provar autonomia. Não contar falha de compilação como tamanho zero.

## Decisões de avaliação

- A documentação do [Sass sobre extend](https://sass-lang.com/documentation/at-rules/extend/) explica a relação entre seletores e regras. Comparar saída, especificidade e estilos computados antes de unificar seletores ou substituir mixins. O [descarte de duplicatas do cssnano](https://cssnano.github.io/cssnano/docs/optimisations/discardduplicates/) trata duplicação exata. Esses mecanismos não provam equivalência visual.
- A [divisão de código do webpack](https://webpack.js.org/guides/code-splitting/) e a [documentação do Rollup](https://rollupjs.org/faqs/) servem de referência para comparar uma entrada e duas entradas simultâneas. Contar módulos comuns, pedidos, trabalho repetido e bytes efetivamente carregados. Não selecionar bundler pelo tamanho de um único chunk.
- [Web Awesome](https://webawesome.com/docs/components/button/) e [React Aria](https://react-spectrum.adobe.com/react-aria/Button.html) separam semântica e modalidades de ativação. Confrontar o label herdado com comando, link e rótulo associado. Verificar com teclado, toque, retorno de foco e envio de formulário.
- Comparar o painel visual do [DaisyUI](https://daisyui.com/components/dropdown/) e a coordenação de estado do [Zag.js](https://zagjs.com/components/react/menu) em ensaios separados. Alinhamento não comprova navegação por teclado. Preservar caso básico sem dependência externa.

Condições para retirar os caminhos antigos de Appmite — resolver a fronteira MenuX/NavIcon, demonstrar as duas folhas e suas dependências em consumidor limpo, verificar G3–G6 e repetir as medições com pacote completo, sem registrar suporte antes da prova.

O [ensaio posterior em navegador e sem JavaScript](ENSAIO-FORMULARIO.md) registra interferência entre menus e nos dados do formulário de origem.
