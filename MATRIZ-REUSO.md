# Aplicação do reuso aos 180 componentes

Anexo da [norma de reutilização](REUTILIZACAO.md). As letras remetem aos contratos abaixo. Cada ocorrência indica uma responsabilidade direta a avaliar nas variantes pertinentes, inclusive as opcionais. A ficha vinculada define a obrigação exata. Não somar capacidades dos filhos ao hospedeiro. O hífen indica somente o contrato transversal. A família visual é o ponto de partida da superfície principal. Partes compostas usam os papéis próprios dos filhos.

## Comportamentos e provas

| Sinal | Contrato | IDs | Entrada e resultado compartilháveis | Limite de aceitação |
|---|---|---:|---|---|
| A | Ação | 40 | intenção, origem e indisponibilidade → um disparo por ativação nativa válida | não enviar formulário acidentalmente, deduplicar teclado e clique |
| N | Destino | 11 | destino, referência atual e retorno → resolução de link ou âncora | preservar ações nativas, endereço, foco no destino e retorno sem histórico |
| C | Coleção | 68 | chave estável, ordem, total conhecido ou não e itens indisponíveis → índice por identidade | remoção, vazio e reordenação sem confundir índice e chave |
| K | Foco composto | 27 | item ativo, orientação, direção, limites, busca por prefixo quando prevista → próximo destino válido | padrão do papel decide teclas, Tab, quebra circular e foco real ou descendente ativo |
| S | Escolha | 32 | seleção única, conjunto, marca ou pressão → reconciliação com regra de vazio e limite | foco não seleciona por si só, misto exige suporte próprio |
| V | Valor | 44 | valor tipado inicial e confirmado, proprietário e restauração → proposta comparável | preservar valor externo, tipo, ausência, falso e zero |
| E | Edição | 21 | rascunho, composição, seleção e histórico aplicável → confirmação ou cancelamento | não formatar no meio da composição nem perder colagem ou edição anterior |
| F | Formulário | 46 | vínculo, nome, restrições, instrução e erro → validação, envio ou associação | campo, agrupador e formulário têm papéis distintos, conferir pares submetidos e reset |
| O | Visibilidade | 37 | origem, expansão ou abertura, motivo de fechamento → relação entre acionador e região | independência por instância, Escape e nova ativação conforme a ficha |
| P | Painel | 27 | origem, região, limites e lado lógico → posicionamento, dispensa e retorno aplicáveis | testar colisão, rolagem, alvo removido, painel deslocado e contexto do tema |
| X | Contenção modal | 7 | pilha de escopos, primeiro foco e retorno → isolamento só durante modalidade | desempilhar um nível, restaurar contexto e permitir saída, jamais conter superfície comum |
| R | Faixa | 21 | domínio, extremos, passo, precisão e unidade → validação ou posição normalizada | declarar rejeição, saturação ou ciclo, nunca aplicar arredondamento monetário a data ou ângulo |
| D | Operação pendente | 13 | identidade da operação, estado e invalidação → aceitar somente resposta vigente | testar cancelamento, repetição, falha parcial e descarte, sem impor cliente de rede |
| G | Manipulação | 18 | início, referência, deslocamento e cancelamento → proposta limitada | alternativa sem arraste e por teclado, captura perdida não confirma mudança |
| T | Tempo e movimento | 10 | referência, pausa, duração e preferência → política de atualização e término | preferir CSS para efeito puro, interromper ao sair e preservar resultado sem movimento |
| M | Mídia | 17 | fonte, proporção, alternativa e disponibilidade → reserva e recuperação | sem impor decodificador comum, preservar transcrição, privacidade e controles aplicáveis |
| H | Comunicação | 17 | mensagem, prioridade, chave e contexto → anúncio coordenado quando necessário | conteúdo estático não exige região viva, evitar anúncio duplo e deslocamento de foco |
| L | Representação | 23 | valor, unidade, localidade e precisão → apresentação e equivalente legível | não derivar o valor submetido do texto exibido, separar data civil de instante |
| - | Composição local | 19 | somente contrato transversal e decisões visuais indicadas | sem núcleo comportamental adicional presumido, preservar a ficha inteira |

## Estilização

Cada ID tem uma família primária. O total por família mede cobertura de planejamento. Foco, preferências, modo, direção e contraste são transversais. Medir a emissão real antes de agrupar seletores.

| Família | IDs | Decisões visuais candidatas e limites |
|---|---:|---|
| comando | 9 | altura útil, preenchimento lógico, espaço de ícone e contorno de ação • proteger alvo, foco e nome |
| texto | 16 | escala, entrelinha, largura e realce • proteger direção, quebra sem perda e conteúdo copiável |
| grupo | 23 | ritmo entre pares, eixo e separador • não inverter leitura nem criar seleção |
| marca | 12 | limite, traço, preenchimento e distância ao rótulo • preservar formas e significados além da cor |
| campo | 28 | altura mínima, alinhamento de texto, borda externa e reserva de erro • respeitar conteúdo nativo e ampliação |
| coleção | 21 | recuo, linha, cabeçalho e separador interno • preservar relações, item ativo e posição |
| bloco | 14 | fundo, raio, borda externa, espaço e áreas disponíveis • sem interferir nos controles filhos |
| painel | 18 | superfície elevada, sombra, margem útil e fundo de proteção quando modal • não determinar pilha de interação |
| aviso | 5 | tom por gravidade, acento e espaço de mensagem • preservar texto, ação e urgência |
| trilha | 11 | espessura de pista, trecho ativo e marcador • distinguir indicador de controle e manter área de toque |
| mídia | 17 | caixa de reserva, proporção, tratamento de borda e legenda • sem cortar informação essencial |
| gráfico | 3 | papéis de série, grade, rótulos e traços • manter ordem de dados, padrões e alternativa textual |
| acesso | 3 | nenhum ajuste decorativo direto • proteger finalidade assistiva, visibilidade ao foco e retorno |

## Essenciais

| Ficha | Componente | Contratos | Família | Decisão preservada no item |
|---|---|---|---|---|
| [E001](especificacoes/E001.md#e001) | Botão de ação · ButtonX | A | comando | disparo único e tipo de botão |
| [E002](especificacoes/E001.md#e002) | Link | N | texto | destino real e menu nativo |
| [E003](especificacoes/E001.md#e003) | Menu de comandos · MenuX | A C K O P | painel | submenus e retorno ao acionador |
| [E004](especificacoes/E001.md#e004) | Navegação de links | C N O | grupo | ramos de destinos sem teclado de menu |
| [E005](especificacoes/E001.md#e005) | Caminho de navegação | C N | grupo | ancestral e página atual |
| [E006](especificacoes/E001.md#e006) | Abas | C K S O | grupo | ligação aba–painel e ativação manual ou automática |
| [E007](especificacoes/E001.md#e007) | Paginação | C N | grupo | limites e posição ao voltar |
| [E008](especificacoes/E001.md#e008) | Ícone | - | marca | decorativo ou nomeado |
| [E009](especificacoes/E001.md#e009) | Texto e título | - | texto | nível e direção |
| [E010](especificacoes/E001.md#e010) | Imagem responsiva | M | mídia | alternativa e proporção |
| [E011](especificacoes/E001.md#e011) | Avatar | M | mídia | iniciais sem duplicar nome |
| [E012](especificacoes/E001.md#e012) | Separador | - | grupo | mudança de assunto ou ornamento |
| [E013](especificacoes/E001.md#e013) | Cartão de conteúdo | - | bloco | alvos irmãos sem aninhamento |
| [E014](especificacoes/E001.md#e014) | Lista | C | coleção | ordem e subitens |
| [E015](especificacoes/E001.md#e015) | Tabela de leitura | C | coleção | cabeçalhos e ordenação |
| [E016](especificacoes/E016.md#e016) | Formulário | A F D H | grupo | envio, resumo e restauração do conjunto |
| [E017](especificacoes/E016.md#e017) | Campo com rótulo e ajuda | F | campo | vínculo de instrução e erro |
| [E018](especificacoes/E016.md#e018) | Grupo de campos | F | grupo | legenda e exceção à desabilitação |
| [E019](especificacoes/E016.md#e019) | Entrada de texto | V E F | campo | seleção de texto e preenchimento |
| [E020](especificacoes/E016.md#e020) | Texto multilinha | V E F | campo | quebras e redimensionamento |
| [E021](especificacoes/E016.md#e021) | Busca | A V E F H | campo | consulta e limpeza |
| [E022](especificacoes/E016.md#e022) | Senha | A V E F | campo | visibilidade sem expor o segredo em evento extra |
| [E023](especificacoes/E016.md#e023) | Entrada numérica | V E F R L | campo | passo e separador decimal |
| [E024](especificacoes/E016.md#e024) | Seleção fechada | C S V F | campo | opção vazia e restauração nativa |
| [E025](especificacoes/E016.md#e025) | Seleção com busca | C K S V E F O P D | campo | filtro e resposta obsoleta |
| [E026](especificacoes/E016.md#e026) | Caixa de seleção | S V F | marca | misto não enviado |
| [E027](especificacoes/E016.md#e027) | Escolha exclusiva | C K S V F | marca | exclusão por grupo |
| [E028](especificacoes/E016.md#e028) | Interruptor | S V F | marca | preferência binária imediata |
| [E029](especificacoes/E016.md#e029) | Data digitada | V E F R L | campo | data civil segmentada |
| [E030](especificacoes/E016.md#e030) | Escolha de data | C K S V F O P R L | campo | confirmação do dia |
| [E031](especificacoes/E016.md#e031) | Anexo local | V F | campo | escolha, substituição e cancelamento nativos |
| [E032](especificacoes/E032.md#e032) | Diálogo modal | O P X | painel | modalidade e origem de retorno |
| [E033](especificacoes/E032.md#e033) | Seção recolhível | O | bloco | expansão independente |
| [E034](especificacoes/E032.md#e034) | Dica curta | O P | painel | explicação sem ação interna |
| [E035](especificacoes/E032.md#e035) | Aviso em contexto | H | aviso | gravidade e saída |
| [E036](especificacoes/E032.md#e036) | Notificação transitória | H T | aviso | prazo e recuperação |
| [E037](especificacoes/E032.md#e037) | Selo ou contagem | L | marca | contagem ou qualificador |
| [E038](especificacoes/E032.md#e038) | Espera indeterminada | T | trilha | atividade sem percentual |
| [E039](especificacoes/E032.md#e039) | Progresso de tarefa | R L | trilha | indeterminado sem valor fictício |
| [E040](especificacoes/E032.md#e040) | Reserva de carregamento | T | bloco | reserva sem foco |
| [E041](especificacoes/E032.md#e041) | Estado vazio | - | aviso | primeiro uso ou filtro vazio |
| [E042](especificacoes/E032.md#e042) | Salto ao conteúdo | N | texto | salto e foco no destino |

## Básicos

| Ficha | Componente | Contratos | Família | Decisão preservada no item |
|---|---|---|---|---|
| [B001](especificacoes/B001.md#b001) | Grupo de ações | C | grupo | ordem de comandos sem foco composto obrigatório |
| [B002](especificacoes/B001.md#b002) | Botão de alternância | A S | comando | pressionado não é envio |
| [B003](especificacoes/B001.md#b003) | Grupo de alternâncias | C K S | grupo | ferramentas alternáveis |
| [B004](especificacoes/B001.md#b004) | Controle segmentado | C K S | grupo | modo sem painel associado |
| [B005](especificacoes/B001.md#b005) | Barra de ferramentas | C K | grupo | posição de foco na redução |
| [B006](especificacoes/B001.md#b006) | Ação flutuante | A | comando | área segura com teclado virtual |
| [B007](especificacoes/B001.md#b007) | Cópia para área de transferência | A D H | comando | recusa e cópia manual |
| [B008](especificacoes/B001.md#b008) | Download | N | comando | formato e transferência nativa |
| [B009](especificacoes/B001.md#b009) | Retorno ao início | N | comando | início e foco sem animação obrigatória |
| [B010](especificacoes/B001.md#b010) | Sumário navegável | C N | grupo | endereço da seção |
| [B011](especificacoes/B001.md#b011) | Acordeão | C O | grupo | expansão exclusiva opcional |
| [B012](especificacoes/B001.md#b012) | Painel lateral | O P X | painel | contenção só quando modal |
| [B013](especificacoes/B001.md#b013) | Painel contextual | O P | painel | conteúdo interativo e retorno |
| [B014](especificacoes/B001.md#b014) | Painel suspenso | O P | painel | ancoragem sem impor papel |
| [B015](especificacoes/B001.md#b015) | Confirmação de decisão | A O P X | painel | saída segura e confirmação |
| [B016](especificacoes/B001.md#b016) | Indicador de etapas | C | grupo | etapa informativa sem validação |
| [B017](especificacoes/B001.md#b017) | Linha do tempo | C L | coleção | cronologia |
| [B018](especificacoes/B018.md#b018) | Lista de seleção | C K S | coleção | foco independente da escolha |
| [B019](especificacoes/B018.md#b019) | Seleção múltipla em grupo | C S V F | marca | limite de escolhas |
| [B020](especificacoes/B018.md#b020) | Seleção múltipla compacta | C K S V F O P | campo | remoção de cada valor |
| [B021](especificacoes/B018.md#b021) | Sugestões de texto | C K V E F O P D | campo | aceita texto livre |
| [B022](especificacoes/B018.md#b022) | Entrada de etiquetas | A C V E F | campo | termos livres e deduplicação |
| [B023](especificacoes/B018.md#b023) | Etiqueta | A | marca | remoção opcional nomeada |
| [B024](especificacoes/B018.md#b024) | Filtro por opções | A C S V | grupo | critérios aplicados |
| [B025](especificacoes/B018.md#b025) | Telefone | V E F L | campo | prefixo e valor local |
| [B026](especificacoes/B018.md#b026) | Entrada com máscara | V E F | campo | máscara e valor submetido |
| [B027](especificacoes/B018.md#b027) | Código de verificação | V E F | campo | colagem integral e correção parcial |
| [B028](especificacoes/B018.md#b028) | Hora | V E F R L | campo | hora civil sem fuso implícito |
| [B029](especificacoes/B018.md#b029) | Calendário em linha | C K S R L | coleção | hoje e datas bloqueadas |
| [B030](especificacoes/B018.md#b030) | Intervalo de datas | C K S V F O P R L | campo | dois extremos e rascunho parcial |
| [B031](especificacoes/B018.md#b031) | Controle deslizante | V F R G | trilha | escala contínua ou discreta |
| [B032](especificacoes/B018.md#b032) | Intervalo numérico | V F R G | trilha | duas alças com limites mútuos |
| [B033](especificacoes/B018.md#b033) | Avaliação | C K S V F R | marca | leitura ou voto |
| [B034](especificacoes/B018.md#b034) | Seleção de cor | V E F O P | campo | formato, canais e transparência |
| [B035](especificacoes/B018.md#b035) | Amostras de cor | C K S | marca | nome da cor |
| [B036](especificacoes/B018.md#b036) | Área de recebimento | G V F | bloco | alternativa ao arraste |
| [B037](especificacoes/B018.md#b037) | Envio de arquivos | A C D H | coleção | fila e repetição por arquivo |
| [B038](especificacoes/B038.md#b038) | Indicador de estado | - | marca | estado em texto |
| [B039](especificacoes/B038.md#b039) | Medidor de nível | R L | trilha | faixa ideal sem progresso |
| [B040](especificacoes/B038.md#b040) | Indicador numérico | L | bloco | zero, ausência e unidade |
| [B041](especificacoes/B038.md#b041) | Lista de registros | C | coleção | identidade após ordenação |
| [B042](especificacoes/B038.md#b042) | Pares de termo e valor | C | coleção | termos com vários valores |
| [B043](especificacoes/B038.md#b043) | Árvore navegável | C K S O | coleção | ramo e ancestral |
| [B044](especificacoes/B038.md#b044) | Região rolável | - | bloco | rolagem e saída por teclado |
| [B045](especificacoes/B038.md#b045) | Carrossel | A C G T | mídia | pausa e alternativa ao gesto |
| [B046](especificacoes/B038.md#b046) | Visualizador de mídia | A C M O P X | painel | origem na miniatura |
| [B047](especificacoes/B038.md#b047) | Galeria | C S M | mídia | seleção e legenda |
| [B048](especificacoes/B038.md#b048) | Figura com legenda | M | mídia | legenda e fonte |
| [B049](especificacoes/B038.md#b049) | Citação | - | texto | atribuição e idioma |
| [B050](especificacoes/B038.md#b050) | Trecho de código | - | texto | cópia sem realce decorativo |
| [B051](especificacoes/B038.md#b051) | Atalho apresentado | - | texto | sequência por plataforma |
| [B052](especificacoes/B038.md#b052) | Marcação de resultados | - | texto | texto íntegro após destaque |
| [B053](especificacoes/B038.md#b053) | Expansão de texto longo | O | texto | retomar leitura |
| [B054](especificacoes/B054.md#b054) | Data e hora locais | L | texto | instante e fuso |
| [B055](especificacoes/B054.md#b055) | Tempo relativo | L T | texto | referência absoluta |
| [B056](especificacoes/B054.md#b056) | Número localizado | L | texto | moeda e precisão |
| [B057](especificacoes/B054.md#b057) | Tamanho de arquivo | L | texto | base decimal ou binária |
| [B058](especificacoes/B054.md#b058) | Contagem temporal | L T | texto | referência sem anúncio por segundo |
| [B059](especificacoes/B054.md#b059) | Código QR | - | mídia | conteúdo textual equivalente |
| [B060](especificacoes/B054.md#b060) | Resultado de operação | H | aviso | falha parcial e próximo passo |
| [B061](especificacoes/B054.md#b061) | Faixa de aviso | H | aviso | persistência e foco livre |
| [B062](especificacoes/B054.md#b062) | Identidade de pessoa | M | bloco | identidade e presença |
| [B063](especificacoes/B054.md#b063) | Entrada com ações anexas | F | grupo | unidade sem alterar envio |
| [B064](especificacoes/B054.md#b064) | Ajuda sob demanda | O P | painel | explicação interativa |
| [B065](especificacoes/B054.md#b065) | Escolha por cartões | C K S V F | bloco | uma ativação por opção |
| [B066](especificacoes/B054.md#b066) | Retorno contextual | N | comando | reserva na entrada direta |
| [B067](especificacoes/B054.md#b067) | Participantes | C M | grupo | identidades excedentes |
| [B068](especificacoes/B054.md#b068) | Botão com ação alternativa | A O P | comando | dois alvos distintos |
| [B069](especificacoes/B054.md#b069) | Conteúdo exclusivo para leitura assistida | - | acesso | nenhum alvo invisível |
| [B070](especificacoes/B054.md#b070) | Destaque editorial | M | bloco | ordem de chamada e ação |
| [B071](especificacoes/B054.md#b071) | Elemento aderente | - | bloco | liberar espaço de foco |
| [B072](especificacoes/B054.md#b072) | Alternância entre representações | S | marca | duas representações de um estado |
| [B073](especificacoes/B054.md#b073) | Quadro proporcional | - | mídia | reserva proporcional |

## Avançados

| Ficha | Componente | Contratos | Família | Decisão preservada no item |
|---|---|---|---|---|
| [A001](especificacoes/A001.md#a001) | Ações sobre seleção | A C S | grupo | ações sobre seleção paginada |
| [A002](especificacoes/A001.md#a002) | Escolha de ações em folha | A C O P X | painel | cancelamento de contexto móvel |
| [A003](especificacoes/A001.md#a003) | Folha deslizante | O P G X | painel | dispensa sem gesto e modalidade condicional |
| [A004](especificacoes/A001.md#a004) | Menu de contexto | A C K O P | painel | objeto de origem por teclado |
| [A005](especificacoes/A001.md#a005) | Barra de menus | A C K O P | grupo | atalhos e submenus |
| [A006](especificacoes/A001.md#a006) | Navegação por categorias | C N O | grupo | destinos agrupados por seção |
| [A007](especificacoes/A001.md#a007) | Barra de destinos principais | C N | grupo | área ativa e margem segura |
| [A008](especificacoes/A001.md#a008) | Paleta de comandos | A C K S E O P | painel | busca e execução no contexto |
| [A009](especificacoes/A001.md#a009) | Ações excedentes | A C O P | grupo | uma instância por comando |
| [A010](especificacoes/A001.md#a010) | Prévia contextual | O P | painel | inspeção também por toque |
| [A011](especificacoes/A001.md#a011) | Visita guiada | A C O P | painel | alvo ausente e interrupção |
| [A012](especificacoes/A001.md#a012) | Assistente de etapas | A C F | grupo | retorno preserva dados |
| [A013](especificacoes/A001.md#a013) | Central de notificações | C O H | painel | histórico e estado de leitura |
| [A014](especificacoes/A001.md#a014) | Janela flutuante | O P G | painel | recuperar painel fora da área |
| [A015](especificacoes/A001.md#a015) | Divisor ajustável | R G | trilha | limite dos painéis sem assumir layout |
| [A016](especificacoes/A016.md#a016) | Escolha em cascata | C K S V F | coleção | invalidar só descendentes afetados |
| [A017](especificacoes/A016.md#a017) | Seleção hierárquica | C K S V F O P | campo | propagação da escolha na árvore |
| [A018](especificacoes/A016.md#a018) | Transferência entre listas | A C S | coleção | ordem nas duas listas |
| [A019](especificacoes/A016.md#a019) | Menções | C K V E F O P | campo | associação reversível no texto |
| [A020](especificacoes/A016.md#a020) | Edição no local | A V E F | campo | restaurar original |
| [A021](especificacoes/A016.md#a021) | Editor de dados estruturados | V E F | campo | rascunho com erro sintático |
| [A022](especificacoes/A016.md#a022) | Editor de texto rico | A V E F | campo | seleção rica e histórico |
| [A023](especificacoes/A016.md#a023) | Leitor de Markdown | - | texto | estrutura e marcação permitidas |
| [A024](especificacoes/A016.md#a024) | Coleta de traço | A G V F | campo | alternativa ao traçado |
| [A025](especificacoes/A016.md#a025) | Seletor angular | V F R G | trilha | continuidade angular |
| [A026](especificacoes/A016.md#a026) | Área de cor bidimensional | V F R G | trilha | dois canais independentes |
| [A027](especificacoes/A016.md#a027) | Ajuste de canal de cor | V F R G | trilha | um canal sem alterar outros |
| [A028](especificacoes/A016.md#a028) | Disco cromático | V F R G | trilha | matiz circular |
| [A029](especificacoes/A016.md#a029) | Seletor por colunas móveis | C K S V F | campo | colunas sincronizadas |
| [A030](especificacoes/A016.md#a030) | Data e hora combinadas | V E F R L | campo | instante e convenção de fuso |
| [A031](especificacoes/A016.md#a031) | Agenda | C K L | coleção | sobreposição e lista cronológica |
| [A032](especificacoes/A016.md#a032) | Operador de condições | A S V | comando | conjunção de critérios |
| [A033](especificacoes/A033.md#a033) | Grade interativa | C K S V E | coleção | coordenadas após cancelamento |
| [A034](especificacoes/A033.md#a034) | Coleção com navegação em grade | C K S | coleção | navegação interna aos itens |
| [A035](especificacoes/A033.md#a035) | Coleção virtualizada | C | coleção | posição fora da janela |
| [A036](especificacoes/A033.md#a036) | Carregamento incremental | A C D H | coleção | avançar uma vez e repetir falha |
| [A037](especificacoes/A033.md#a037) | Atualização por gesto | A G D H | bloco | atualização preserva posição |
| [A038](especificacoes/A033.md#a038) | Reordenação de itens | A C G H | coleção | ordem reversível e anúncio |
| [A039](especificacoes/A033.md#a039) | Ações por deslizamento | A O G | coleção | revelar sem disparar |
| [A040](especificacoes/A040.md#a040) | Prévia de arquivo | M D | mídia | formato e retorno à fila |
| [A041](especificacoes/A040.md#a041) | Captura de foto | A M D | mídia | recusa de câmera e escolha de arquivo |
| [A042](especificacoes/A040.md#a042) | Recorte de imagem | A M G R | mídia | recorte reversível |
| [A043](especificacoes/A040.md#a043) | Comparação de imagens | M G R | mídia | duas leituras independentes |
| [A044](especificacoes/A040.md#a044) | Imagem animada controlável | A M T | mídia | quadro estático |
| [A045](especificacoes/A040.md#a045) | Reprodutor de vídeo | A M T | mídia | legendas e transcrição |
| [A046](especificacoes/A040.md#a046) | Fila de reprodução | A C S M | mídia | troca sem reprodução implícita |
| [A047](especificacoes/A040.md#a047) | Quadro incorporado com zoom | A M G R | mídia | saída do quadro e zoom |
| [A048](especificacoes/A040.md#a048) | Paleta derivada de mídia | M | mídia | cor sugerida subordinada ao contraste |
| [A049](especificacoes/A040.md#a049) | Conversa | C H | coleção | mensagem nova sem rolagem forçada |
| [A050](especificacoes/A040.md#a050) | Conteúdo remoto incorporado | D | bloco | origem permitida e descarte |
| [A051](especificacoes/A040.md#a051) | Mural de alturas variáveis | C | coleção | ordem de cartões heterogêneos |
| [A052](especificacoes/A040.md#a052) | Marca de identificação | - | mídia | leitura e seleção desobstruídas |
| [A053](especificacoes/A053.md#a053) | Visualização de dados | C L | gráfico | séries, lacunas e tabela |
| [A054](especificacoes/A053.md#a054) | Minigráfico de tendência | C L | gráfico | período e tendência em texto |
| [A055](especificacoes/A053.md#a055) | Mapa de atividade por data | C L | gráfico | dia, intensidade e legenda |
| [A056](especificacoes/A053.md#a056) | Progresso de tarefas paralelas | C D R H | coleção | falhas parciais e total |
| [A057](especificacoes/A053.md#a057) | Espera sobre região | O D H | painel | bloqueio local e saída |
| [A058](especificacoes/A053.md#a058) | Progresso de navegação | D H | trilha | cancelamento de navegação |
| [A059](especificacoes/A053.md#a059) | Faixa de conteúdo em movimento | A T | texto | leitura estática integral |
| [A060](especificacoes/A053.md#a060) | Transição numérica | L T | texto | somente valor final anunciado |
| [A061](especificacoes/A053.md#a061) | Moldura de demonstração | - | bloco | comandos fictícios inertes |
| [A062](especificacoes/A053.md#a062) | Anúncio de mudanças | H | acesso | prioridade de anúncios |
| [A063](especificacoes/A053.md#a063) | Seleção de conteúdo alternativo | C | bloco | escolha estável durante leitura |
| [A064](especificacoes/A053.md#a064) | Insígnia de conquista | - | marca | categoria e obtenção |
| [A065](especificacoes/A053.md#a065) | Limite de foco temporário | X | acesso | pilha modal e retorno |
