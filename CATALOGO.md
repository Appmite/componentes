# Catálogo de 180 componentes do AppmiteUI

Escopo obrigatório de implementação futura de [componentes](RCF.md). Esta edição estabelece 42 essenciais, 73 básicos e 65 avançados. As três categorias são cumulativas para planejamento de cobertura. O consumidor permanece livre para usar cada item isoladamente. Nenhum item recebe selo de disponibilidade por constar aqui. ButtonX e MenuX têm [acervo legado](CONTROLES.md), ainda sem entrega autônoma homologada.

| Categoria | Critério de inclusão | Decisão de adoção |
|---|---|---|
| Essenciais | São necessários para estruturar conteúdo, navegar, preencher e concluir tarefas frequentes ou garantir acesso básico. | Primeiro conjunto de adoção em páginas reais. |
| Básicos | Recorrem em produtos comuns e resolvem uma tarefa adicional bem delimitada. | Escolher conforme dados, navegação, conteúdo, formulário ou mídia. |
| Avançados | Atendem fluxos especializados, edição, coordenação complexa, manipulação direta ou visualizações específicas. | Seleção explícita por necessidade. Manter o caso simples independente. |

**Usos prioritários** — D indica dashboard, A indica webapp, S indica site e E indica blog ou conteúdo editorial. As letras podem coexistir. São hipóteses de frequência de uso para planejar a adoção, sem medição de mercado. Acessibilidade, recuperação, direção, tamanho, tema e todos os requisitos globais valem nas três faixas. Um recurso avançado obrigatório para o caso adotado não pode ter suas garantias adiadas.

**Como ler** — a última coluna usa as [siglas e os nomes originais por fornecedor](ORIGENS.md). A [planilha de correspondências](correspondencias.tsv) preserva inclusive as entradas excluídas. Os identificadores são estáveis para rastreabilidade. Os nomes descritivos não impõem exports ou nova grafia de API. A prova de cada linha complementa os [oito contratos](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md) e os critérios de [controle isolado e integrado](CONTROLES.md).

## Percursos de referência

| Produto | Tarefa de ponta a ponta | Componentes que discriminam o caso |
|---|---|---|
| Dashboard | Filtrar intervalo, comparar indicador e abrir detalhes. | B030, B040, A054, E015. Acrescentar A033 se houver edição por célula. |
| Webapp | Cadastrar, anexar documento, corrigir uma falha e retomar. | E016, E017, E030, E031, B037, E035. A012 apenas para fluxo em etapas. |
| Site | Descobrir seção e pesquisar por destino em tela estreita. | E042, E004, E021, E005, E007. A006 se houver múltiplas categorias. |
| Blog | Localizar uma seção, ler citação e consultar figura ou código. | B010, E009, B049, B048, B050. Preservar texto e navegação sem script. |

## Essenciais · 42

| ID | Componente | Usos | Prova distintiva de aceite | Fontes |
|---|---|---|---|---|
| E001 | Botão de ação · ButtonX | DASE | Executar uma vez por teclado ou toque, inclusive só com ícone nomeado. | W S R M D H K I N F A U L |
| E002 | Link | DASE | Abrir destino real, preservar menu do navegador e indicação de página atual. | S R D K I N L |
| E003 | Menu de comandos · MenuX | DAS | Abrir, percorrer itens e submenus, executar e devolver foco ao acionador. | S R M T Z H K N F A U L |
| E004 | Navegação de links | DASE | Identificar destino ativo e revelar ramos sem exigir teclado de menu de comandos. | R D Z I N F L |
| E005 | Caminho de navegação | DASE | Voltar ao ancestral e indicar a página atual sem perder contexto. | W S R D H K I N F A U L |
| E006 | Abas | DAS | Mudar o painel associado sem ocultar o foco nem repetir carregamento. | W S R M T D Z H K I N F A U L |
| E007 | Paginação | DASE | Mudar de página, refletir limites e recuperar posição ao voltar. | W Z K N F A U |
| E008 | Ícone | DASE | Distinguir uso decorativo de informação nomeada e tolerar fonte ausente. | W S M H K I N F |
| E009 | Texto e título | DASE | Preservar nível semântico, leitura ampliada e direção local. | S R K I N F A L |
| E010 | Imagem responsiva | DASE | Preservar proporção, alternativa textual e espaço em falha de carga. | S K I N F A L |
| E011 | Avatar | DAS | Substituir imagem indisponível por identidade legível sem duplicar o nome. | W S D Z H K I N F A U L |
| E012 | Separador | DASE | Distinguir mudança de assunto de decoração, inclusive na orientação vertical. | W S R M D H K N F A U L |
| E013 | Cartão de conteúdo | DASE | Reunir assunto e ações sem aninhar dois alvos concorrentes. | W D H K I N F A U L |
| E014 | Lista | DASE | Ler sequência e subitens, preservando ordem e contagem. | M D I N F A U L |
| E015 | Tabela de leitura | DASE | Relacionar células a cabeçalhos, ordenar sem perder contexto e oferecer leitura estreita. | S R D K N A U L |
| E016 | Formulário | DASE | Submeter, validar e restaurar campos sem descartar edição válida. | S R F A U |
| E017 | Campo com rótulo e ajuda | DASE | Associar controle, instrução e erro inequívocos, mesmo com duas instâncias. | R M D K I N F L |
| E018 | Grupo de campos | DASE | Apresentar legenda e desabilitar o conjunto respeitando exceções nativas. | D K N |
| E019 | Entrada de texto | DASE | Editar valor simples com composição de caracteres, seleção e preenchimento automático. | W S R M D H K I N F A L |
| E020 | Texto multilinha | DASE | Preservar quebras e seleção ao redimensionar. | W S R D H K I N F A L |
| E021 | Busca | DASE | Enviar consulta, limpar e comunicar resultado sem roubar foco. | S R I F A L |
| E022 | Senha | AS | Revelar temporariamente sem alterar valor, seleção ou preenchimento. | Z K I N A |
| E023 | Entrada numérica | DAS | Validar passo e limites com separador local e valor serializável. | W S R Z K N F A U L |
| E024 | Seleção fechada | DASE | Escolher opção de conjunto finito, com valor vazio e retorno ao padrão. | W S R M T D Z H K I N F A U L |
| E025 | Seleção com busca | DAS | Filtrar opções, confirmar uma e descartar resposta atrasada. | P S R Z K N U L |
| E026 | Caixa de seleção | DASE | Alternar marcação e expor estado misto sem inventar valor enviado. | W S R M D Z H K I N F A L |
| E027 | Escolha exclusiva | DASE | Selecionar uma opção com setas sem interferir em outro grupo. | W S R M D Z H K I N F A L |
| E028 | Interruptor | DAS | Aplicar preferência binária imediata e reverter se recusada. | W S R M D Z H K I N F A L |
| E029 | Data digitada | DAS | Aceitar segmentos no calendário local, detectar data impossível e manter valor civil. | W P S R Z |
| E030 | Escolha de data | DAS | Abrir calendário, respeitar limites e confirmar ou cancelar sem mudar o dia. | P S R Z K F A |
| E031 | Anexo local | ASE | Escolher ou substituir arquivo, explicitar restrições e cancelamento antes do envio. | P S R D K N |
| E032 | Diálogo modal | DASE | Nomear, conter foco, fechar e devolver controle sem bloquear a página. | W S R M T D Z H K I N F A U L |
| E033 | Seção recolhível | DASE | Revelar conteúdo local sem exigir exclusão de outra seção. | W R T D Z H K N F A U |
| E034 | Dica curta | DASE | Expor explicação não interativa por foco e ponteiro, permitir dispensa. | W S R D Z H K N F A L |
| E035 | Aviso em contexto | DASE | Explicar uma condição e a saída, preservando o restante da tarefa. | W S D H K N F A U L |
| E036 | Notificação transitória | DAS | Anunciar resultado uma vez e manter alternativa para informação indispensável. | W S R D Z K I N A U L |
| E037 | Selo ou contagem | DASE | Associar contagem ou qualificador ao objeto e evitar duplicidade na leitura. | W S D H K I N F A U L |
| E038 | Espera indeterminada | DAS | Indicar atividade e cessar com sucesso, erro ou cancelamento. | W D H K I N F A U L |
| E039 | Progresso de tarefa | DAS | Representar avanço conhecido ou espera indeterminada sem inventar percentual. | W S R M D Z H K I N F A U L |
| E040 | Reserva de carregamento | DASE | Manter geometria até chegada do conteúdo sem criar alvos falsos. | W D H K I N F A U L |
| E041 | Estado vazio | DAS | Distinguir primeiro uso de nenhum resultado e oferecer saída apropriada. | S K N F A U |
| E042 | Salto ao conteúdo | DASE | Ultrapassar navegação repetida por teclado e posicionar no destino correto. | F |

## Básicos · 73

| ID | Componente | Usos | Prova distintiva de aceite | Fontes |
|---|---|---|---|---|
| B001 | Grupo de ações | DAS | Preservar ordem e nomes de ações contíguas inclusive quando o espaço acaba. | W S H K I F |
| B002 | Botão de alternância | DASE | Expor comando pressionado sem confundir com preferência ou envio. | S R Z N U L |
| B003 | Grupo de alternâncias | DA | Coordenar seleção única ou múltipla de ferramentas e a opção de limpar. | S R Z F |
| B004 | Controle segmentado | DA | Escolher modo entre opções visíveis sem prometer painéis de abas. | Z K I N A |
| B005 | Barra de ferramentas | DAE | Navegar por ações relacionadas preservando foco e estado na redução. | R I N F U L |
| B006 | Ação flutuante | AS | Oferecer ação prioritária sem cobrir conteúdo, mesmo junto ao teclado virtual. | M D I A |
| B007 | Cópia para área de transferência | DASE | Confirmar cópia, tratar recusa e oferecer seleção manual. | W T Z H K N F U |
| B008 | Download | DASE | Indicar arquivo, formato e opção de acesso quando a transferência falha. | K N |
| B009 | Retorno ao início | DSE | Voltar ao início e reposicionar foco sem impor animação. | F A |
| B010 | Sumário navegável | DSE | Percorrer seções por âncoras e manter endereço da seção selecionada. | K N F A |
| B011 | Acordeão | DASE | Coordenar conjunto de seções com expansão única ou múltipla explícita. | W S R Z K I N F L |
| B012 | Painel lateral | DAS | Abrir painel transitório ou persistente com retorno previsível ao conteúdo. | W D Z H K N F A L |
| B013 | Painel contextual | DASE | Expor conteúdo interativo perto da origem, fechar e restaurar contexto. | W R T Z H K I N F A U L |
| B014 | Painel suspenso | DAS | Ancorar conteúdo expansível e resolver bordas sem atribuir semântica de menu por padrão. | W T D H F A |
| B015 | Confirmação de decisão | DAS | Explicar consequência e preservar alternativa segura ao cancelar. | S I A |
| B016 | Indicador de etapas | DAS | Indicar etapa atual, concluídas e indisponíveis sem assumir validação do fluxo. | W D Z K N F A |
| B017 | Linha do tempo | DASE | Ordenar eventos e datas preservando leitura cronológica na mudança de orientação. | W D K N A |
| B018 | Lista de seleção | DA | Percorrer opções expostas separando seleção de foco. | S R Z U |
| B019 | Seleção múltipla em grupo | DAS | Aplicar limite de escolhas e comunicar quantidade válida. | W S R U |
| B020 | Seleção múltipla compacta | DA | Selecionar vários valores em painel, revisar e remover individualmente. | K N |
| B021 | Sugestões de texto | DASE | Sugerir completamentos sem proibir valor digitado fora da coleção. | R T K N A |
| B022 | Entrada de etiquetas | DAE | Criar, editar e remover termos livres sem repetir valores. | W R Z K N L |
| B023 | Etiqueta | DASE | Associar termos a conteúdo e permitir remoção nomeada quando aplicável. | W S R M H K I N A L |
| B024 | Filtro por opções | DASE | Aplicar restrições e permitir identificar e limpar critérios ativos. | M D |
| B025 | Telefone | AS | Distinguir país, prefixo e número preservando edição local. | K N |
| B026 | Entrada com máscara | AS | Permitir colagem e exclusão parcial, distinguindo máscara do valor submetido. | N |
| B027 | Código de verificação | AS | Aceitar código inteiro por colagem ou preenchimento e corrigir dígito isolado. | W D Z K I N A U |
| B028 | Hora | DA | Validar limites e convenção de 12 ou 24 horas sem assumir fuso. | W S R K F A |
| B029 | Calendário em linha | DAS | Explorar dias e meses por teclado com indicação de hoje e datas bloqueadas. | S R D K F A |
| B030 | Intervalo de datas | DAS | Escolher início e fim, impedir inversão e permitir cancelar a escolha parcial. | S R |
| B031 | Controle deslizante | DASE | Ajustar valor contínuo ou discreto também pelo teclado. | W S R M D Z H K I N F A U L |
| B032 | Intervalo numérico | DA | Ajustar dois limites distinguíveis e garantir intervalo permitido. | S Z U |
| B033 | Avaliação | ASE | Escolher pontuação em escala rotulada, limpar e diferenciar leitura de edição. | W D Z H K N A L |
| B034 | Seleção de cor | DAE | Escolher por valor e painel, conferir formato e transparência. | W S R Z H N A U L |
| B035 | Amostras de cor | DASE | Comparar paleta discreta e identificar opção pelo nome sem depender da cor. | S R N U L |
| B036 | Área de recebimento | DAE | Receber objetos arrastados e oferecer seleção equivalente sem arraste. | S R |
| B037 | Envio de arquivos | DAE | Acompanhar fila e repetir ou cancelar cada falha sem perder concluídos. | Z K F A |
| B038 | Indicador de estado | DAS | Comunicar disponibilidade por texto além do sinal visual. | S D L |
| B039 | Medidor de nível | DAS | Expressar valor em escala, limites e faixa desejável sem sugerir tarefa em curso. | S R U |
| B040 | Indicador numérico | DAS | Vincular métrica a unidade, período e comparação, distinguindo zero de ausência. | D N A |
| B041 | Lista de registros | DA | Percorrer registros com dados e ações, sem perder identidade ao ordenar. | S K N F |
| B042 | Pares de termo e valor | DASE | Associar cada chave à descrição, inclusive com valores longos ou repetidos. | S F A |
| B043 | Árvore navegável | DA | Expandir ramos e navegar por nível, preservando seleção e foco. | W S R Z H K N F A L |
| B044 | Região rolável | DAE | Indicar continuação e permitir entrada e saída por teclado quando rolagem local for justificada. | W Z K N |
| B045 | Carrossel | ASE | Percorrer itens também sem gesto e interromper reprodução automática. | W D Z H K I A L |
| B046 | Visualizador de mídia | ASE | Ampliar mídia com legenda, mover entre itens e voltar à miniatura original. | W K |
| B047 | Galeria | ASE | Percorrer conjunto de miniaturas nomeadas com seleção e legenda coerentes. | D K |
| B048 | Figura com legenda | SE | Associar imagem ou diagrama à sua legenda e fonte de leitura. | K |
| B049 | Citação | SE | Separar trecho citado e atribuição mantendo o idioma original. | N |
| B050 | Trecho de código | DAE | Preservar indentação e cópia limpa com ou sem realce de sintaxe. | W K N F U |
| B051 | Atalho apresentado | DAE | Ler combinações e sequência de teclas conforme plataforma. | S R D K N U |
| B052 | Marcação de resultados | DASE | Indicar trechos coincidentes mantendo texto íntegro para leitura e cópia. | K N |
| B053 | Expansão de texto longo | ASE | Expor conteúdo integral e recolher sem perder posição de leitura. | N F |
| B054 | Data e hora locais | DASE | Apresentar instante com fuso explícito e valor original recuperável. | W H F |
| B055 | Tempo relativo | DASE | Informar tempo decorrido e disponibilizar instante absoluto. | W H |
| B056 | Número localizado | DASE | Exibir sinal, moeda, casas e agrupamento segundo localidade. | W H N |
| B057 | Tamanho de arquivo | DAE | Distinguir base binária e decimal e apresentar quantidade exata. | W H |
| B058 | Contagem temporal | DAS | Contar até ou desde uma referência sem anunciar cada atualização. | W D Z |
| B059 | Código QR | DAS | Exibir representação legível e oferecer destino textual equivalente. | W Z H N A |
| B060 | Resultado de operação | DAS | Distinguir conclusão, recusa e falha parcial, com próxima ação disponível. | A |
| B061 | Faixa de aviso | DASE | Comunicar condição global persistente sem encobrir o foco. | F |
| B062 | Identidade de pessoa | DAE | Combinar nome, papel e presença com alternativa textual contextual. | N L |
| B063 | Entrada com ações anexas | DASE | Associar prefixo, unidade e ação auxiliar ao campo sem envio indevido. | F |
| B064 | Ajuda sob demanda | DASE | Expor explicação extensa com links por teclado ou toque sem abandonar tarefa. | S L |
| B065 | Escolha por cartões | AS | Oferecer opções com descrição rica sem duplicar ativação do controle associado. | K |
| B066 | Retorno contextual | DAS | Voltar à origem anterior válida e oferecer destino seguro em entrada direta. | I |
| B067 | Participantes | DASE | Apresentar membros sem perder identidades excedentes, com lista acessível. | L |
| B068 | Botão com ação alternativa | DAE | Separar disparo da ação principal e abertura de alternativas com dois alvos nomeados. | L |
| B069 | Conteúdo exclusivo para leitura assistida | DASE | Oferecer contexto adicional sem criar foco invisível ou duplicar anúncio. | S R H N |
| B070 | Destaque editorial | SE | Apresentar chamada, mídia e ação principal preservando ordem em tela estreita. | D F |
| B071 | Elemento aderente | DASE | Manter acesso ao item durante rolagem e liberar espaço quando o foco seria coberto. | N A |
| B072 | Alternância entre representações | DSE | Trocar duas representações de um valor com nome e estado compreensíveis. | D |
| B073 | Quadro proporcional | ASE | Preservar área da mídia antes da carga e permitir adaptação sem distorção. | K N |

## Avançados · 65

| ID | Componente | Usos | Prova distintiva de aceite | Fontes |
|---|---|---|---|---|
| A001 | Ações sobre seleção | DA | Atualizar contagem e comandos em lote sem perder seleção válida ao paginar. | S N |
| A002 | Escolha de ações em folha | AS | Apresentar ações de contexto e cancelamento em superfície móvel. | I |
| A003 | Folha deslizante | AS | Expandir ou dispensar superfície de conteúdo, inclusive sem gesto. | R U |
| A004 | Menu de contexto | DAE | Abrir no objeto por teclado ou ponteiro e agir sobre o alvo correto. | Z U |
| A005 | Barra de menus | DAE | Percorrer menus da aplicação com setas, atalhos e Escape. | N |
| A006 | Navegação por categorias | SE | Explorar múltiplas seções e destinos agrupados sem depender de hover. | D |
| A007 | Barra de destinos principais | AS | Trocar área ativa preservando posição e área segura em tela pequena. | D |
| A008 | Paleta de comandos | DAE | Buscar ação, conferir contexto e executá-la sem deixar o teclado. | T K |
| A009 | Ações excedentes | DA | Recolher ações por espaço mantendo foco e sem duplicar comandos. | N F L |
| A010 | Prévia contextual | DASE | Inspecionar objeto sem navegar, também por foco e toque. | R Z K N |
| A011 | Visita guiada | DAS | Ancorar passos em alvos disponíveis, pular e encerrar retomando a tarefa. | Z K N A L |
| A012 | Assistente de etapas | DAS | Validar etapa, voltar preservando dados e concluir uma única vez. | R F |
| A013 | Central de notificações | DA | Revisar histórico e controlar leitura sem perder avisos pendentes. | F |
| A014 | Janela flutuante | DA | Reposicionar, redimensionar e recuperar painel fora da área útil. | Z N |
| A015 | Divisor ajustável | DAE | Redimensionar painéis com limites e teclado. O layout continua externo. | W Z H K N A |
| A016 | Escolha em cascata | DA | Filtrar opções por ancestral e invalidar apenas descendentes incompatíveis. | Z N A |
| A017 | Seleção hierárquica | DA | Escolher nós, inclusive múltiplos, com regra explícita para descendentes. | K N A |
| A018 | Transferência entre listas | DA | Mover e devolver subconjunto sem perder ordem e itens indisponíveis. | F A |
| A019 | Menções | AE | Localizar referência durante digitação e desfazer associação sem perder texto. | N A |
| A020 | Edição no local | DAE | Alternar entre leitura e edição, confirmar ou recusar sem apagar o original. | Z |
| A021 | Editor de dados estruturados | DA | Apontar erro de sintaxe e preservar rascunho inválido. | N |
| A022 | Editor de texto rico | AE | Manter seleção, desfazer, refazer e gerar saída semântica legível. | P |
| A023 | Leitor de Markdown | ASE | Apresentar marcação permitida com estrutura de títulos, links e código. | W |
| A024 | Coleta de traço | AS | Traçar, corrigir, limpar e oferecer alternativa acessível para a tarefa. | Z |
| A025 | Seletor angular | DAE | Ajustar direção em graus respeitando transição entre fim e início da escala. | Z N |
| A026 | Área de cor bidimensional | DAE | Manipular dois canais independentemente com valores numéricos equivalentes. | S R L |
| A027 | Ajuste de canal de cor | DAE | Ajustar canal isolado preservando os demais e informando limites. | S R L |
| A028 | Disco cromático | DAE | Explorar matiz circular sem depender do ponteiro. | S R N |
| A029 | Seletor por colunas móveis | AS | Percorrer valores sincronizados e confirmar conjunto de colunas. | I |
| A030 | Data e hora combinadas | DA | Escolher data e hora mantendo convenção de fuso declarada. | I |
| A031 | Agenda | DA | Navegar compromissos sobrepostos e disponibilizar visão cronológica. | K |
| A032 | Operador de condições | DA | Mudar conjunção de filtros e expor efeito no conjunto de condições. | S |
| A033 | Grade interativa | DA | Navegar por célula, editar e cancelar mantendo linha e coluna ativas. | P A L |
| A034 | Coleção com navegação em grade | DA | Percorrer itens com ações internas e alternar seleção pelo teclado. | R |
| A035 | Coleção virtualizada | DA | Preservar posição, total e identidade fora da janela renderizada, com alternativa paginada. | R |
| A036 | Carregamento incremental | DASE | Solicitar próximo trecho uma vez, recuperar falha e oferecer avanço manual. | I |
| A037 | Atualização por gesto | AS | Atualizar sob demanda com comando equivalente e preservar posição. | I |
| A038 | Reordenação de itens | DAE | Mover por teclado ou gesto, cancelar e informar nova posição. | I |
| A039 | Ações por deslizamento | AS | Revelar ações da linha sem exigir gesto ou executar por acidente. | I |
| A040 | Prévia de arquivo | DAE | Inspecionar formato aceito e retornar à fila, com alternativa se indisponível. | K |
| A041 | Captura de foto | AS | Solicitar câmera, revisar resultado e oferecer arquivo se houver recusa. | K |
| A042 | Recorte de imagem | AE | Ajustar enquadramento e desfazer sem destruir original. | Z K |
| A043 | Comparação de imagens | ASE | Deslocar divisor e identificar cada alternativa com leitura independente. | W D H K N |
| A044 | Imagem animada controlável | ASE | Pausar e fornecer representação estática com movimento reduzido. | W H |
| A045 | Reprodutor de vídeo | ASE | Controlar reprodução e legendas, acessar transcrição e recuperar posição. | P |
| A046 | Fila de reprodução | ASE | Selecionar outro item mantendo contexto, sem início inesperado. | P |
| A047 | Quadro incorporado com zoom | DAE | Ampliar conteúdo incorporado e sair da interação pelo teclado. | W |
| A048 | Paleta derivada de mídia | ASE | Sugerir cores a partir da imagem e preservar contraste com alternativa determinística. | W |
| A049 | Conversa | AS | Distinguir autoria, ordem e novas mensagens sem roubar posição de leitura. | D |
| A050 | Conteúdo remoto incorporado | DASE | Substituir fragmento autorizado com alternativa estática, erro e descarte local. | W H |
| A051 | Mural de alturas variáveis | ASE | Distribuir cartões heterogêneos preservando sequência de leitura e foco. | A |
| A052 | Marca de identificação | DAE | Identificar prévia sem prejudicar leitura, seleção ou operação do documento. | A |
| A053 | Visualização de dados | DAE | Comparar séries, valores ausentes e unidades com tabela equivalente. Suportar famílias cartesianas, circulares e radiais. | P K |
| A054 | Minigráfico de tendência | DA | Resumir série dentro de indicador ou célula, com direção e período em texto. | P |
| A055 | Mapa de atividade por data | DA | Localizar dia e intensidade com legenda, valor exato e alternativa tabular. | K |
| A056 | Progresso de tarefas paralelas | DA | Acompanhar estado individual e total, distinguir falha parcial de conclusão. | R |
| A057 | Espera sobre região | DA | Bloquear apenas operação indisponível, manter saída e restaurar foco local. | N |
| A058 | Progresso de navegação | ASE | Comunicar mudança de destino e encerrar o indicador da navegação cancelada. | K |
| A059 | Faixa de conteúdo em movimento | SE | Pausar e revelar todo o conteúdo em fluxo estático. | D Z N |
| A060 | Transição numérica | DA | Evidenciar mudança de valor sem anunciar cada quadro e mostrar o final sem movimento. | W N |
| A061 | Moldura de demonstração | SE | Contextualizar tela de exemplo sem confundir comandos ilustrativos com ações reais. | D |
| A062 | Anúncio de mudanças | DASE | Coordenar prioridade e deduplicação de anúncios sem deslocar foco ou repetir o histórico. | L |
| A063 | Seleção de conteúdo alternativo | SE | Exibir uma opção disponível sem trocar o conteúdo em leitura nem depender disso para informação essencial. | W |
| A064 | Insígnia de conquista | DAE | Representar conquista por categoria e estágio, com descrição legível e estado de obtenção. | K |
| A065 | Limite de foco temporário | DA | Isolar interação modal, permitir saída e devolver foco à origem, inclusive em aninhamento. | N |

## Fronteiras que evitam dupla contagem

- E001 reúne ícones, contorno, preenchimento e ênfase. B068 tem dois alvos independentes. E003 opera comandos, E004 navega por links e B014 controla posicionamento e abertura de conteúdo em painel. O agrupamento de regiões do NavIcon continua no layout.
- E024 trabalha com lista fechada. E025 permite filtrar opções. B021 admite texto fora do conjunto. B022 cria termos. B020 retorna uma coleção de escolhas preexistentes. O fabricante pode reunir esses casos em uma única API.
- E029 inclui data conhecida segmentada. E030 cuida da escolha de um dia. B029 expõe calendário navegável independente e B030 coordena limites de período. B016 mostra avanço. A012 coordena validação e retorno entre etapas.
- E031 seleciona arquivo, B036 recebe por arraste, B037 coordena transferência, A040 oferece inspeção. Cancelar uma etapa não deve iniciar silenciosamente a seguinte.
- E015 exige associação de cabeçalhos e dados. A033 exige contrato de foco e edição. A034 organiza ações dentro de uma coleção. A035 trata do ciclo de vida do que sai da janela visível.
- A053 inclui barras, linhas, bolhas, dispersão, setores, rosca, área polar e radar. As variantes exigem provas próprias sem multiplicar a contagem. A054 resume uma tendência dentro de outro item. A055 cruza data, valor e intensidade. A045 e A046 distinguem reprodução individual e coordenação da fila.
- B069, A062 e A065 são utilitários de interface reutilizáveis com contrato observável. A obrigação de leitura assistida, anúncio e gestão de foco já se aplica aos demais itens. A classificação desses utilitários não posterga a acessibilidade.
- Atribuir ID estável a cada nova responsabilidade verificável. Preservar a origem, registrar fusões e divisões e manter aliases antigos rastreáveis. Uma família pode compartilhar implementação ou composição com outras. Não forçar 180 pacotes, downloads, máquinas de estado ou artefatos por página.
