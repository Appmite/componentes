# RCF · Componentes do AppmiteUI

Este RCF especializado está subordinado ao [RCF global da organização Appmite](https://github.com/Appmite/RCF-transversal/blob/dev/RCF.md). Sua leitura, consulta e observância são obrigatórias em toda revisão. Em conflito prevalece o global. A revisão de impacto e as adaptações nos demais repositórios atingidos são condição de conclusão. Esta especificação define o destino e os critérios de aceite. O suporte comprovado depende das evidências indicadas.

## C1. Titularidade e migração

Este repositório detém a especificação, protótipos, estados, evolução, fontes, compatibilidade, testes e distribuição dos controles individuais, inclusive de formulário. [Appmite #6](https://github.com/Appmite/Appmite/issues/6) transfere ButtonX e MenuX integralmente para cá. O layout recebe apenas dimensões intrínsecas, regiões de ação e referências visuais. Nenhum controle deve exigir PageZone ou a instalação do layout.

Aplicar a cada item a matriz G4, a aprovação G5 e os três formatos G3. Preservar contratos do perfil Preact herdado, inclusive grafias públicas, eventos, configuração de classes, escopo e ícones. Mudança incompatível exige transição versionada, equivalência demonstrada e manutenção de caminhos anteriores durante a migração.

## C1.1 Escopo do catálogo

Vincular as decisões visuais pela [matriz de variáveis CSS](VARIAVEIS.md) ao [registro transversal](https://github.com/Appmite/RCF-transversal/blob/dev/VARIAVEIS.md). Exigir prova de alcance por formato e compatibilidade por versão antes de divulgar uma chave. Uma leitura opcional não autoriza emissão indiscriminada nem descarte por ausência de folha externa.

Cumprir a [norma de personalização por componente](PERSONALIZACAO.md) e as quatro linhas de cada ficha para ambos os padrões e para os arquivos externos, nos dois modos. Registrar o limite de cada parte na versão de estrutura. Não inferir autorização de tema a partir de opção funcional ou de detalhe privado observado em concorrente.

Aplicar a [norma de reutilização](REUTILIZACAO.md) e a [matriz por ID](MATRIZ-REUSO.md) em cada ficha. Reutilizar o contrato e provar separadamente o benefício de compartilhar código ou CSS emitido em cada formato. Os únicos temas internos são os dois padrões de G5. Toda personalização adicional por tema permanece em folha externa independente.

Para cada ID, cumprir o [anexo funcional](especificacoes/README.md), sua ficha e os [complementos de referência comercial](especificacoes/AMPLIADO.md) aplicáveis. Disponibilizar todos os equivalentes próprios nas mesmas condições de acesso dos demais controles, sem edição Pro, pagamento adicional, serviço ou pacote comercial obrigatório. As três categorias medem uso. É vedado usá-las como barreira comercial. Preservar formatos, autoria independente e avaliação individual de suporte sob G3–G7.

Os [relatos de uso](especificacoes/CASOS.md) integram os casos de regressão pertinentes. Na divergência entre o detalhe de um fornecedor e a regra global, preservar a tarefa no modelo de interação compatível. Os [índices técnicos](especificacoes/evidencias/README.md) delimitam a investigação de equivalência. Antes do aceite, resolver diferenças por função e registrar as lacunas conforme o anexo. Não expor como requisito de API os nomes internos ou eventos privados encontrados nas distribuições.

O [catálogo de 180 componentes](CATALOGO.md) é a linha de base obrigatória da evolução do produto. Abrange 42 essenciais, 73 básicos e 65 avançados. A classificação indica disponibilidade planejada por necessidade de uso. As três categorias integram o escopo. Não descartar uma tarefa distinta por ocorrer em um único concorrente nem criar outro item apenas por variação de tema, fabricante, estilo ou nome. Reavaliar os [vínculos de origem](ORIGENS.md) em cada revisão G7. Preservar os IDs em eventuais mudanças de classificação.

O registro de cada ID deve distinguir requisito, desenho de conjunto, aprovação, protótipo individual, implementação, evidências de compatibilidade e versão publicada. Na ausência de prova, aplicar o estado de requisito. Acervo herdado, nomenclatura pública de terceiros e presença em um desenho não promovem estado. Avaliar instalação seletiva, acessibilidade, modos claro e escuro, interação, dimensões, ausência de opcionais e erros por item e por composição. Em cada versão e formato G3 demonstrar a parcela coberta, a limitação e a alternativa utilizável. Não confundir as três categorias de uso com os três formatos de distribuição ou com a classificação do suporte sem JS.

## C2. ButtonX

- Compor ícone esquerdo opcional, legenda opcional e ícone direito opcional nessa ordem visual de referência. Manter as combinações de texto, um ou dois ícones e somente ícone. Preservar dimensões dos ícones, centralização, tamanho, modo compacto e contenção de texto longo sem deslocamento. Testar RTL, rótulo extenso e ausência de biblioteca de ícones.
- Conservar os aliases caption e label até transição versionada. Verificar a precedência legada quando ambos estiverem presentes. Sem texto visível exigir nome acessível via aria-label e preservar o mapeamento de ariaLabel. Ícone decorativo não duplica o nome. Uma ação sem representação ou nome utilizável reprova.
- Distinguir comando, navegação e rótulo associado. Exigir semântica e comportamento do elemento adequado. A propriedade htmlFor preserva a associação a um controle. Para ações, provar uma única ativação por Enter, Espaço e toque, foco perceptível e bloqueio quando desabilitado. Em formulário, demonstrar que uma ação auxiliar não envia dados e que envio e reset explícitos preservam o contrato nativo.

## C3. MenuX

Especializa a ação visual de ButtonX e controla coleção aninhada. Preservar itens, checked, escopo, alinhamento, variantes horizontal e dropdown, personalização do painel e acionador. Manter estado básico por HTML/CSS nativos. O adaptador opcional pode coordenar foco, posicionamento e estado. Identidades e vínculos entre controle e painel são únicos por instância.

| Origem e estímulo | Resultado e prova |
|---|---|
| Fechado, ativar acionador de comandos | Abrir uma vez, anunciar expansão e mover foco ao primeiro item habilitado. |
| Aberto, setas e submenu | Navegar no nível correto, respeitar direção e impedir vazamento para menus vizinhos. |
| Aberto, Escape | Fechar o nível atual, reconciliar estado e devolver foco ao acionador correspondente. |
| Aberto, selecionar ou sair | Executar no máximo uma ação, aplicar política de fechamento e preservar sequência de foco. |
| Sem itens, desabilitado ou desmontado | Sem painel órfão ou ação indevida. Expor indisponibilidade e limpar observadores. |
| Navegação simples de links | Usar divulgação acessível com links e Tab. Não anunciar menu de comandos sem seu modelo de teclado. |

## C4. Aceite e limites do legado

Na revisão de origem, ButtonX retorna um label e avisa sobre nome ausente. MenuX usa hook de Preact e NavIcon para o painel. Esses fatos não comprovam semântica de botão, teclado completo ou paridade sem JS. Validar esses casos com e sem adaptador e com duas instâncias antes de classificar qualquer versão. As FTs de interação, ícones e testes (016, 020 e 027) mantêm os critérios do layout no titular de origem e os de controle neste repositório.

Referências para os ensaios de [botão de menu](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/), [divulgação de navegação](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/examples/disclosure-navigation/) e [associação de rótulos](https://www.w3.org/WAI/tutorials/forms/labels/).

## C5. Comprovação por controle

A prova de conformidade deve identificar o item, sua configuração e o formulário hospedeiro, quando aplicável. Os identificadores do anexo global têm escopo distinto da numeração deste RCF. Aplicar os [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md) conforme a [matriz local](CONTROLES.md).

### C5.1 Instâncias no mesmo formulário

Aplicar o [protocolo de G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md) à abertura, seleção e recuperação do acionador. Registrar o valor inicial com a propriedade omitida, com valor explícito e após serialização e nova leitura. Duas instâncias autônomas precisam demonstrar independência de seleção **e** invariância dos pares de envio quando o estado for apenas visual. Nome de escopo não autoriza emissão de dados de formulário. Para ações de comando verificar o foco do primeiro item habilitado, inclusive com adaptador externo. Usar o [inventário](inventario.md) e o [ensaio de formulário](ENSAIO-FORMULARIO.md) como casos de caracterização.

### C5.2 Responsável pelo estado

Distinguir inicialização, solicitação de mudança e estado confirmado. Com controle externo, demonstrar aceite, recusa e confirmação tardia. Não anunciar expansão, mover foco para painel inacessível ou executar ação em duplicidade enquanto a mudança não estiver confirmada. No uso autônomo, omissão, valor falso explícito e restauração de estado têm casos distintos. A associação de instâncias é explícita. A simples proximidade no layout não cria exclusão mútua. Preservar a grafia de checked no perfil legado e documentar separadamente sua relação com seleção e visibilidade. Não reutilizar uma só opção para ambos no contrato canônico.

Na troca de HTML nativo para adaptador, preservar estado efetivo, foco e valores já editados. Confrontar o segundo clique, Escape e remoção do acionador com a matriz C3. Quando a alternativa nativa só expuser links, identificar o alcance em G3. Não declarar paridade de menu de comandos.

### C5.3 Isolamento visual

Aplicar o [ensaio de cascata](acervo/6c4449e/README.md) também por controle. CSS importado indiretamente conta no custo e no teste de isolamento. Aparência de documento ou de layout não pode ser efeito da inclusão isolada de controle. O acervo histórico não integra entradas públicas nem exemplos de adoção.

### C5.4 Falha de campo e retomada

Aplicar o [contrato de campos compostos](CAMPOS-COMPOSTOS.md) ao integrar ações internas, seleção, ícones e ajuda de preenchimento. A integração visual não autoriza alteração implícita de valor, foco ou envio.

Aplicar C1.1, C5.1 e C7.1 dos [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md). O controle identifica o campo, expõe instrução e erro associados e oferece destino de foco. O formulário coordena o resumo e a primeira correção. Selecionar a opção de um menu não confirma envio implicitamente. Testar edição com falha de rede, segunda tentativa e associação correta após reordenação. O [recorte do formulário](docs/prototipos/ampliacao/README.md) verifica apenas a acomodação visual.

### C5.5 Projeto verificável e classificação por tarefa

As [decisões por ID](DECISOES.md) integram as fichas. Conferir a variante e a condição de recusa no conjunto. Para cada operação registrar o resultado separado das três rotas de consumo. Hipóteses sobre capacidades do navegador devem ser verificadas antes de classificar suporte.

Usar o [inventário de operações por formato](OPERACOES.md) com as fichas completas. Aplicar a [escolha de meios de G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md#escolha-e-combinação-dos-meios-de-prototipação) à dúvida de cada tarefa. Preservar o caso de regressão de qualquer falha observada na prototipação. A eventual incorporação de HTML ou SCSS experimental ao controle cabe exclusivamente ao titular na etapa 8, após revisão.

Vincular o ID à [pauta do conjunto](COBERTURA-CONJUNTO.md) e aplicar a [ordem de engenharia](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md). Antes do desenho individual, registrar a variante representativa do conjunto e sua aprovação. Antes da implementação correspondente, exigir revisão integral do ID e dos percursos que dependem dele. A ficha escrita define requisitos, sem promover o estado visual. Um componente que usa outro não herda automaticamente sua aprovação.

| Caso de fronteira | Comprovar separadamente | Circunstância que invalida a conclusão |
|---|---|---|
| E001, E003 e E004 em E016 | Tipo de botão, expansão, retorno, escolha, destino nativo e pares de envio antes e depois de mudar tema. | Envio auxiliar, vínculo pelo nome de grupo vizinho, comportamento de link declarado como menu de comandos. |
| E026 e E028 | Em caixa mista distinguir exibição e valor de envio. No interruptor verificar curso e área efetiva com bordas ampliadas. | Confundir misto com terceiro valor enviado ou posição com confirmação. |
| B007 e A041 | Selecionar texto, copiar por comando, escolher arquivo, solicitar captura e controlar fluxo são operações distintas. | Declarar automação pela alternativa manual ou sucesso após recusa. |
| E015, A033 e A035 | Leitura, edição, filtro, seleção, ordenação, posição da janela e retorno após mudança de dimensão. | Encobrir perda de edição com tabela estática, perder chave ou movimentar dados por decisão visual. |
| B032, A053 e A055 | Indicadores adjacentes em foco, valor nulo, paleta substituída, legenda e cores forçadas. | Contraste aprovado apenas contra fundo vazio ou ausência confundida com zero. |
| A022, A045 e A046 | Distinguir leitura, edição, reprodução, transcrição, posição, pausa e avanço. | Tratar texto disponível como edição ou lista de fontes como operação de mídia. |

Manter o inventário completo por função, inclusive equivalentes comerciais. Aplicar G3 a cada escopo documentado e registrar a classe agregada somente com provas suficientes. Não somar variações de um ID como novos componentes. Uma alternativa nativa útil permanece exigida mesmo quando uma operação especializada exigir integração. O isolamento do legado e a retirada só podem ser aceitos após executar os percursos no consumidor sem dependência obrigatória do layout.
