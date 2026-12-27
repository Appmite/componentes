# Capacidades de referência comercial incluídas para todos

O fornecedor distingue edições. No Appmite, os 18 nomes abaixo geram obrigações para dez IDs, sem assinatura, plano, marca de desbloqueio ou dependência do fornecedor. Estas exigências complementam cada ficha. Implementação própria futura. O [índice técnico P](evidencias/P.tsv) conserva grafias, valores, eventos e pontos de personalização observados. Os nomes das tabelas são pistas de comparação. A seção de eventos do fornecedor também lista entradas sem descrição como request e type. Não lhes atribuir semântica pública sem confirmação.

## E025

[combobox](https://webawesome.com/docs/components/combobox/)

- Permitir escolha única e múltipla, valor inicial, opções agrupadas, pesquisa local personalizada, lista por servidor, limite de opções visíveis, atraso configurável, texto livre e proposta de criação independentes. Em modo fechado só aceitar chave da coleção. Em modo livre preservar texto original. Antes de criar, permitir ao consumidor recusar ou substituir a proposta. A criação confirmada não pode competir com o Enter de envio.
- Configurar nome de envio, obrigatoriedade, validação personalizada, rótulo, pista, texto de exemplo, elementos laterais, ícones de limpar e abrir, etiquetas personalizadas, tamanho, cápsula, estilo e orientação do painel. Respeitar teclado móvel, capitalização, correção, ortografia e tecla de conclusão.
- Expor foco, desfoco, abrir, fechar, recarregar, opção corrente, texto em edição e valores efetivos separadamente. Informar início e fim de exibição, consulta, resultado, falha, criação, limpeza e mudança efetiva. Mensagens distintas para lista vazia, nada encontrado, busca e falha.
- **Prova** — iniciar duas buscas em ordem inversa de resposta. Escolher item da segunda, tentar duplicá-lo como texto, limpar e restaurar. Uma falha posterior da primeira não pode apagar seleção ou editar o formulário.

## E029

[date-input](https://webawesome.com/docs/components/date-input/)

- Admitir valor inicial, corrente, data civil e intervalo. Expor consulta tipada sem converter silenciosamente para UTC. Unir edição localizada e painel, limites inclusivos, exclusão de passado, futuro, datas e dias da semana, validador por dia e duração mínima e máxima. Delimitar hoje por contexto. A mudança de dia não altera valor confirmado.
- Permitir nome, preenchimento, regra de início de interação, habilitação, leitura, obrigatório, ajuda, formato, tamanho, forma, extremidades, limpar, distância e lado do painel. Aceitar conteúdo por data e regiões de navegação ou rodapé. Abrir, fechar, focar, limpar e restaurar validade são operações distintas.
- **Prova** — data parcial permanece editável. Confirmar intervalo em virada de ano, dia inexistente e limite coincidente. Conferir pares enviados e o estado anterior após recusa. Valor ausente não significa hoje.

## E030

[date-picker](https://webawesome.com/docs/components/date-picker/)

- Calendário embutido ou associado a campo. Uma ou duas vistas, salto por página, data inicial, início da semana configurável, abreviação dos dias, semanas numeradas, dias de meses vizinhos, conteúdo dinâmico por dia, cabeçalho, rodapé e ícones substituíveis. Distinguir data focada, visível, escolhida, atual e bloqueada.
- Compartilhar as restrições de E029 com B030. Expor ir para data, ir para hoje, limpar, focar e mudanças de vista, foco e valor. Um dia personalizado não pode perder nome nem incorporar outro controle em sua superfície de seleção.
- **Prova** — em dois meses, cruzar fevereiro bissexto por teclado, trocar localidade e reduzir para um mês. Preservar data ativa sem duas paradas para o mesmo dia. Informar quando não existir destino permitido.

## E031

[file-input](https://webawesome.com/docs/components/file-input/)

- Configurar formulário, nome, obrigatório, tamanho visual, múltiplos, filtro de extensões ou tipos, preferência de captura, instrução, área de soltar e estados de validade. Expor arquivos, quantidade e arraste em curso. Permitir consulta e correção de validade, foco e limpeza.
- Diferenciar seleção local, submissão nativa, câmera e fila de transferência. Na seleção mista, identificar aceitos e recusados com motivo e possibilidade de correção. Não atribuir sucesso de envio à escolha de arquivo.
- **Prova** — escolher dois arquivos homônimos, misturar tipo recusado, negar câmera, abandonar arraste e reabrir o seletor. Conferir contagem, recuperação e submissão apenas dos aceitos.

## A022

[rich-text-editor](https://webawesome.com/docs/components/rich-text-editor/)

- Conteúdo inicial e corrente, HTML restrito, Markdown e texto para consulta. Indicar formato e perdas antes da conversão. Suportar rótulo, instrução, exemplo, contagem, mínimo, máximo, obrigatório, validação, somente leitura, desativado, correção, capitalização e teclado móvel. Definir regra de contagem para grafemas, quebras e mídia.
- Barra configurável por grupos, posição, comandos removíveis, ações adicionais e contexto de tabela. Incluir parágrafos, níveis de título selecionáveis, negrito, itálico, sublinhado, risco, código, citação, listas, recuo, alinhamento, divisores, cores de texto e destaque, links, imagens, figuras, mídia incorporada e tabelas com ações de linha e coluna. Limitar opções de formato de maneira coerente na barra, colagem e atalhos.
- Provedores opcionais de imagem e incorporação, título acessível, alternativa de mídia e política de destino de link. Não confiar em HTML colado nem executar conteúdo fornecido. Preservar texto quando o provedor faltar. Sugestões locais ou remotas com disparador, consulta, seleção, falha e retomada.
- Expor seleção, texto selecionado, formato ativo, possibilidade de desfazer e refazer, alteração não salva e validade. Permitir foco, seleção total, substituição ou exclusão, inserção de texto e conteúdo permitido, comandos e histórico. Distinguir digitação, alteração confirmada e salvamento externo. Composição em andamento não executa comando Markdown.
- **Prova** — colar texto de outra aplicação, desfazer e refazer uma única operação. Alterar seleção enquanto chega sugestão atrasada, negar mídia e alternar leitura. Reabrir o rascunho e comparar listas, cabeçalhos e células semanticamente. A documentação consultada exclui colaboração, localizar/substituir, tela cheia e seletor de emoji. Não contar esses recursos como paridade demonstrada.

## A033

[data-grid](https://webawesome.com/docs/components/data-grid/)

- Colunas por chave e caminho, calculadas ou formatadas, renderização personalizada, ações, rodapés, largura mínima e máxima, ajuste por conteúdo ou área, proporção flexível, alinhamento, densidade, faixas e aparência. Configurar menus gerais ou locais, ocultação, fixação, ordem, redimensionamento por tecla ou ponteiro e restauração. Distinguir prévia de ajuste concluído.
- Busca global configurável e filtros por coluna com opções, facetas e regras personalizadas. Ordenação simples e múltipla com comparador, sentido inicial e limite. Especificar tratamento de vazio e desempate estável por chave. Em modo local aplicar filtro e ordenação antes de paginar. Em servidor, delegar o conjunto contratado e ignorar resultados expirados.
- Seleção única, múltipla, elegibilidade por linha e escopo explícito de selecionar tudo. Expor chaves separadas dos objetos carregados. Suportar grupo, detalhe expansível, hierarquia por caminho ou função, filtro desde folhas e expansão individual ou coletiva. Não confundir hierarquia de dados com os grupos de apresentação.
- Suportar paginação, limites por página, total, contagem filtrada, conjunto processado, janela visível, recarga, rolagem por índice, virtualização opcional e distinção entre carga, vazio, nenhum resultado e falha. Preservar referência de linha ao redimensionar, trocar colunas ou recompor janela.
- Copiar seleção e exportar CSV distinguindo página, filtro e conjunto. Informar campos exportados, limites de acesso e tratamento de fórmulas e quebras. Salvar e restaurar apenas configuração autorizada e versionada, descartando chaves inexistentes. Oferecer retorno aos padrões. Não persistir valores de linhas como configuração.
- Uma entrada por Tab para navegação composta. Setas percorrem células e cabeçalhos, início e fim delimitam linha ou conjunto com modificador, avanço e retorno percorrem páginas. Ativação, menu local e seleção têm sinais separados. A edição por célula também segue a [referência do Ant Design](https://ant.design/components/table/). Separar navegação e edição, confirmar por intenção e cancelar sem alterar valor. Não inferir edição somente pelo clique da referência Pro.
- **Prova** — selecionar linha em página distante, fixar coluna, filtrar até ocultar a linha, restaurar estado em esquema mais novo e exportar. Conferir chaves, foco, total, sequência e custo de memória. Simular resposta tardia, erro e alternativa tabular para leitura.

## A045

[video](https://webawesome.com/docs/components/video/)

- Uma ou várias fontes, imagem inicial, miniaturas de navegação, título, faixas de legenda e subtítulo, transcrição, ícones e controles completos, reduzidos ou externos equivalentes. A opção sem controles depende de alternativa operável. Informar tempo, duração, volume, silêncio e reprodução.
- Expor iniciar, pausar, alternar, buscar no tempo, volume, tela cheia conforme suporte e repetição. Pré-carga ausente, metadados ou automática. Reprodução automática, silenciosa ou condicionada à visibilidade somente por escolha explícita e respeitando preferências e recusa do navegador. Pausa humana vence retomada automática.
- **Prova** — alternar variante de fonte, negar reprodução, perder rede e voltar à aba. Sinalizar metadados, erro, avanço, reprodução, pausa, volume e término. Não anunciar cada quadro. Preservar legenda e posição compatível.

## A046

[video-playlist](https://webawesome.com/docs/components/video-playlist/)

- Coleção ordenada de A045 com controles herdados, ícones, item atual, navegação direta, anterior e próximo, limites e evento de troca. O projeto exige política explícita de avanço e recuperação.
- **Prova** — remover item em execução, recusar reprodução do próximo e saltar duas posições antes de carregar. Conservar uma única fonte audível e permitir voltar à lista e ao item falho.

## A053

[bar-chart](https://webawesome.com/docs/components/bar-chart/) · [bubble-chart](https://webawesome.com/docs/components/bubble-chart/) · [chart](https://webawesome.com/docs/components/chart/) · [doughnut-chart](https://webawesome.com/docs/components/doughnut-chart/) · [line-chart](https://webawesome.com/docs/components/line-chart/) · [pie-chart](https://webawesome.com/docs/components/pie-chart/) · [polar-area-chart](https://webawesome.com/docs/components/polar-area-chart/) · [radar-chart](https://webawesome.com/docs/components/radar-chart/) · [scatter-chart](https://webawesome.com/docs/components/scatter-chart/)

- Configuração por instância, séries, legendas reposicionáveis, rótulo, descrição, títulos dos eixos, limites, grades por eixo, orientação, empilhamento, séries mistas, extensões opcionais e dicas personalizadas. Permitir desativar animação, legenda e dicas independentemente, mantendo acesso aos valores. Encapsular recursos específicos do mecanismo em adaptador opcional.
- **Barras** — orientação horizontal e vertical, agrupamento e empilhamento. Conferir zero e sinais opostos. **Linhas** — pontos, interpolação e lacunas explícitas. Não unir ausências sem opção. **Dispersão** — pares independentes, unidades e pontos coincidentes. **Bolhas** — terceira medida por área, com escala e limites explicitados.
- **Setores e rosca** — proporções, total, recorte central e valor por fatia. Recusar domínio incoerente e mostrar total zero sem proporção fictícia. **Área polar** — valor por raio com setores identificáveis. **Radar** — eixos por dimensão, escalas declaradas e sequência estável entre séries.
- **Prova** — comparar tabela e gráfico para dados nulos, negativos, constantes, agrupados, séries ocultas e seleção por teclado. Testar redução de movimento, alternativa impressa, atualização incremental, descarte de observadores e ausência de biblioteca externa.

## A054

[sparkline](https://webawesome.com/docs/components/sparkline/)

- Série ordenada compacta, descrição, direção da tendência, curva linear, natural ou em degraus e apresentação em linha, área sólida ou gradiente. Definir janela e unidade. Não inferir que alta é boa.
- **Prova** — distinguir série vazia, ponto único, constante e interrupção. Conferir leitura sem cor, valor final e período junto à métrica. Medir custo em várias linhas sem criar dependência obrigatória do mecanismo completo de A053.
