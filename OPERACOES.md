# Operações a provar nos três formatos

Consultar as [decisões por operação](DECISOES.md) para separar a expectativa de cada verbo nos formatos H, J e F.

Complemento de [C5.5](RCF.md#c55-projeto-verificável-e-classificação-por-tarefa) na etapa 4 de [Engenharia](https://github.com/Appmite/RCF-transversal/blob/dev/ENGENHARIA.md). O vínculo de cada ID abre a ficha que define variantes, transições, riscos, **base sem script** e partes. Consultar também [capacidades ampliadas](especificacoes/AMPLIADO.md) e [comportamentos comuns](MATRIZ-REUSO.md). As colunas abaixo fixam **699 verificações de operação em 180 IDs** e uma contraprova por ID. Cada expressão entre vírgulas na segunda coluna é verificável separadamente. A mesma operação em dois controles exige duas provas. Não é contagem de funcionalidades exclusivas.

## Como preparar e ler o ensaio

| Formato | Para cada operação da segunda coluna | Separação obrigatória |
|---|---|---|
| H · HTML e CSS | Partir da base sem script da ficha. Em página limpa, tentar a operação com JS desativado e registrar efeito direto, alternativa e perda. | Diferenciar comportamento nativo, ação manual, ida a outra página e resposta dependente de destino externo. Executar a alternativa mesmo se a operação falhar. |
| J · CSS e JS nativo | Repetir H antes da carga, em falha e após retirada. Verificar em separado o efeito com coordenação ativa, atraso, repetição e descarte. | Indicar o que exige script, permissão ou serviço. Sem necessidade de script, provar a mesma operação com a base e justificar ausência de módulo adicional. |
| F · fonte SCSS/TSX | Em projeto limpo compor a entrada isolada e uma composição, compilar, verificar tipos, nomes, dependências e custo. Exercitar a operação no resultado consumido. | Distinguir compilação, integração e comportamento final. Não importar pacote completo para ocultar dependência indevida nem creditar a H um teste feito com adaptador. |

Fixar antes do ensaio a revisão da tabela, o ID e o texto da operação, versão, perfil, formato e ambiente. Expandir também cada condição com efeito próprio da ficha, contratos comuns e equivalentes comerciais. Registrar lacuna encontrada como adição rastreável, sem retirar a linha anterior. Uma entrada não aplicável exige impossibilidade justificada. As 2097 combinações iniciais de operação e formato antecedem essa expansão. Não constituem o total de testes, de casos visuais ou de resultados verificados.

Para cada entrada especificar estado inicial, ação, guarda, efeito e falha esperados, foco, anúncio, dados e retorno. Registrar meio de prova, observação, perda, alternativa, evidência e veredito separados. Cruzar com [cobertura visual](COBERTURA-CONJUNTO.md) e os [meios de G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md#escolha-e-combinação-dos-meios-de-prototipação). Um esboço localiza a operação. Um ensaio experimental mede só o comportamento reproduzido. A classificação [G3](https://github.com/Appmite/RCF-transversal/blob/dev/RCF.md#g3-apresentação-e-formatos) depende do produto real. Nesta revisão os três formatos permanecem sem resultado de homologação.

## Decisões de prova para os primeiros percursos

- **E016 com E001, E017 e E019.** Representar a correção do segundo de dois campos no quadro de conjunto. Após o primeiro aceite, ensaiar no navegador envio por Enter e botão, rejeição, vínculo do erro, retorno de foco e nova tentativa. Trocar tema durante edição. Comparar os pares efetivos de envio com o formulário nativo. Em J testar resposta tardia. Em F repetir após integrar apenas os controles necessários. Recusar segundo envio e perda de dados.
- **E003 e E004.** Anotar no fluxo a diferença entre navegar e executar comando. Em H verificar destinos e divulgação, depois testar setas, cancelamento e retorno de submenu separadamente. Em J recusar expansão externa e confirmar que o foco não entra no painel recusado. Em F retirar o layout e repetir. Links úteis não demonstram teclado de menu.
- **E026 e E028.** Mostrar os estados individualmente só na etapa 6. Verificar por teclado e toque o valor inicial, misto, desabilitado, confirmação recusada e reset conforme a ficha. Em H confrontar aparência com os pares de envio. Em J confrontar estado solicitado e aceito. Em F repetir com duas instâncias. A aparência de traço não demonstra estado misto programático.
- **A033 com A035.** No desenho identificar célula ativa e retorno. Em H separar tabela paginada e edição por formulário da edição na célula. Em J sair da janela, alterar ordem e retornar a uma linha editada. Em F repetir com e sem virtualização, conferindo a chave e o tamanho da seleção. Reprovar troca de registro mesmo com valor visual igual.

## Essenciais · 173 verificações

| Ficha | Operações a separar em H, J e F | Contraprova ou resultado de limite |
|---|---|---|
| [E001](especificacoes/E001.md#e001) · Botão de ação · ButtonX | ativar comando, enviar, restaurar, cancelar pressão, impedir repetição | Soltar fora durante espera. Nenhum segundo efeito ou envio auxiliar. |
| [E002](especificacoes/E001.md#e002) · Link | abrir destino, abrir em nova guia, copiar endereço, indicar atual | Voltar pelo histórico. Visita não marca outra página como atual. |
| [E003](especificacoes/E001.md#e003) · Menu de comandos · MenuX | abrir, navegar por setas, entrar em submenu, executar, dispensar, devolver foco, buscar por prefixo, ir ao início, ir ao fim, cancelar escolha | Fechar o submenu interno. Foco no item pai e formulário intacto. |
| [E004](especificacoes/E001.md#e004) · Navegação de links | revelar ramo, seguir destino, sinalizar atual, recolher | Recolher com foco interno. O destino focável permanece acessível. |
| [E005](especificacoes/E001.md#e005) · Caminho de navegação | ler caminho, voltar ao ancestral, localizar atual | Em caminho longo conservar ancestral omitido acessível. |
| [E006](especificacoes/E001.md#e006) · Abas | ativar aba, percorrer abas, carregar painel, trocar painel, ativar manualmente, ativar automaticamente, remover ativa | Inverter respostas de dois painéis. O antigo não reassume a ativação. |
| [E007](especificacoes/E001.md#e007) · Paginação | avançar, retroceder, ir à página, restaurar posição, preservar filtros, ajustar à redução do total | Voltar da última página. Não oferecer página fora do intervalo. |
| [E008](especificacoes/E001.md#e008) · Ícone | nomear informação, omitir decoração, substituir recurso ausente | Sem fonte de ícones a ação mantém nome único. |
| [E009](especificacoes/E001.md#e009) · Texto e título | expor nível, ampliar texto, aplicar direção local | Título longo em RTL conserva nível e leitura completa. |
| [E010](especificacoes/E001.md#e010) · Imagem responsiva | escolher fonte, reservar proporção, fornecer alternativa | Falhar a imagem maior. Não perder conteúdo nem deslocar o alvo vizinho. |
| [E011](especificacoes/E001.md#e011) · Avatar | mostrar identidade, substituir foto, resolver nome | Foto indisponível. Nome anunciado uma vez. |
| [E012](especificacoes/E001.md#e012) · Separador | marcar mudança de assunto, orientar divisão, ocultar adorno | A borda vertical decorativa não anuncia ruptura temática. |
| [E013](especificacoes/E001.md#e013) · Cartão de conteúdo | ler título, seguir destino, executar ação secundária | A ação secundária não abre o destino do cartão. |
| [E014](especificacoes/E001.md#e014) · Lista | percorrer itens, identificar ordem, seguir sublista | Quebrar a linha de um item. Quantidade e nível invariáveis. |
| [E015](especificacoes/E001.md#e015) · Tabela de leitura | relacionar cabeçalhos, ordenar, indicar ordem, ler em região estreita | Após ordenar por empate conservar identificação da linha. |
| [E016](especificacoes/E016.md#e016) · Formulário | validar, localizar primeiro erro, corrigir, enviar, restaurar | Falha de envio preserva os campos válidos e permite nova tentativa única. |
| [E017](especificacoes/E016.md#e017) · Campo com rótulo e ajuda | nomear campo, consultar ajuda, associar erro, remover erro | Dois rótulos iguais. A correção remove só o erro vinculado. |
| [E018](especificacoes/E016.md#e018) · Grupo de campos | ler legenda, desabilitar conjunto, reabilitar, conferir envio | Verificar separadamente controle na primeira legenda e campo interno. |
| [E019](especificacoes/E016.md#e019) · Entrada de texto | digitar, compor caracteres, selecionar, preencher automaticamente, enviar texto | Troca de tema durante composição não confirma texto intermediário. |
| [E020](especificacoes/E016.md#e020) · Texto multilinha | editar linhas, redimensionar, preservar seleção, enviar quebras | Reduzir largura durante seleção. Quebra visual não cria nova linha enviada. |
| [E021](especificacoes/E016.md#e021) · Busca | submeter busca, limpar, informar resultado, repetir | Limpar durante espera. Resposta antiga não restaura a consulta. |
| [E022](especificacoes/E016.md#e022) · Senha | preencher senha, revelar, ocultar, enviar | Alternar visibilidade mantém seleção e segredo fora dos avisos. |
| [E023](especificacoes/E016.md#e023) · Entrada numérica | digitar decimal, ajustar passo, limitar, serializar | Separador local inválido não transforma fração em inteiro. |
| [E024](especificacoes/E016.md#e024) · Seleção fechada | listar grupos, escolher, limpar, restaurar padrão | Distinguir opção vazia de item desabilitado ao restaurar. |
| [E025](especificacoes/E016.md#e025) · Seleção com busca | filtrar, percorrer resultados, confirmar, cancelar, descartar resposta antiga | Chegada invertida não troca a chave já confirmada. |
| [E026](especificacoes/E016.md#e026) · Caixa de seleção | marcar, desmarcar, apresentar misto, serializar | Misto visual não cria terceiro valor no envio. |
| [E027](especificacoes/E016.md#e027) · Escolha exclusiva | percorrer por setas, escolher, enviar, restaurar | Mesmo nome em formulários distintos. Só o grupo correto muda. |
| [E028](especificacoes/E016.md#e028) · Interruptor | solicitar troca, confirmar preferência, reverter recusa | Resposta negativa restaura estado e indicação acessível. |
| [E029](especificacoes/E016.md#e029) · Data digitada | digitar segmentos, validar calendário, serializar dia civil | 29 de fevereiro em ano comum não avança para março. |
| [E030](especificacoes/E016.md#e030) · Escolha de data | abrir calendário, mudar mês, respeitar limites, confirmar, cancelar | Cancelar no mês vizinho mantém o dia anterior sem deslocamento de fuso. |
| [E031](especificacoes/E016.md#e031) · Anexo local | escolher, substituir, cancelar, verificar restrição, enviar anexo | Cancelar a troca. Explicitar seleção efetiva antes de enviar. |
| [E032](especificacoes/E032.md#e032) · Diálogo modal | abrir, nomear, conter foco, dispensar, devolver foco | Com origem removida recuperar destino lógico e liberar fundo. |
| [E033](especificacoes/E032.md#e033) · Seção recolhível | expandir, acessar conteúdo, recolher | Outra seção aberta continua aberta. |
| [E034](especificacoes/E032.md#e034) · Dica curta | mostrar por foco, mostrar por ponteiro, dispensar | Dispensar sem mover foco. Informação essencial continua disponível. |
| [E035](especificacoes/E032.md#e035) · Aviso em contexto | ler condição, localizar correção, retomar | Corrigir um aviso mantém os demais e os dados válidos. |
| [E036](especificacoes/E032.md#e036) · Notificação transitória | anunciar resultado, pausar prazo, dispensar, reencontrar informação, enfileirar, retomar prazo, substituir espera | Perder a notificação não elimina a única via de recuperação. |
| [E037](especificacoes/E032.md#e037) · Selo ou contagem | associar valor, atualizar contagem, informar excedente | Excedente visual não duplica anúncio nem confunde zero com ausência. |
| [E038](especificacoes/E032.md#e038) · Espera indeterminada | indicar espera, concluir, interromper, sinalizar falha | Cancelar com resposta tardia. Não reativar espera. |
| [E039](especificacoes/E032.md#e039) · Progresso de tarefa | iniciar sem total, calcular progresso, mudar etapa, encerrar | Sem denominador válido não há percentual anunciado. |
| [E040](especificacoes/E032.md#e040) · Reserva de carregamento | reservar espaço, substituir conteúdo, apresentar falha | Durante carga nenhum espaço reservado recebe foco. |
| [E041](especificacoes/E032.md#e041) · Estado vazio | identificar primeiro uso, distinguir filtro vazio, iniciar, limpar filtros | Consulta sem retorno preserva o caminho para remover o filtro. |
| [E042](especificacoes/E032.md#e042) · Salto ao conteúdo | revelar ao foco, saltar, continuar no destino | Cabeçalho aderente não oculta destino nem devolve Tab ao começo. |

## Básicos · 263 verificações

| Ficha | Operações a separar em H, J e F | Contraprova ou resultado de limite |
|---|---|---|
| [B001](especificacoes/B001.md#b001) · Grupo de ações | agrupar, percorrer, redistribuir ações | Ao reduzir espaço preservar a ordem e os nomes dos comandos. |
| [B002](especificacoes/B001.md#b002) · Botão de alternância | pressionar, liberar, comunicar estado | Repetir o comando não envia o formulário. |
| [B003](especificacoes/B001.md#b003) · Grupo de alternâncias | escolher uma, combinar várias, limpar seleção | Limpar quando obrigatório mantém a última escolha válida. |
| [B004](especificacoes/B001.md#b004) · Controle segmentado | ler modo, escolher segmento, confirmar mudança | Não induzir navegação de abas sem painéis correspondentes. |
| [B005](especificacoes/B001.md#b005) · Barra de ferramentas | entrar na barra, percorrer ações, executar, sair | Estreitar a barra não descarta o foco ou o estado ativo. |
| [B006](especificacoes/B001.md#b006) · Ação flutuante | acionar principal, revelar alternativas, reposicionar | Com teclado virtual aberto manter a última linha operável. |
| [B007](especificacoes/B001.md#b007) · Cópia para área de transferência | selecionar texto, copiar por comando, informar resultado, recuperar recusa | Permissão negada deixa o texto selecionável sem mensagem de sucesso. |
| [B008](especificacoes/B001.md#b008) · Download | identificar arquivo, iniciar transferência, acessar alternativa | Link indisponível não indica download concluído. |
| [B009](especificacoes/B001.md#b009) · Retorno ao início | voltar ao topo, reposicionar foco, reduzir movimento | Sem animação o foco continua no início correto. |
| [B010](especificacoes/B001.md#b010) · Sumário navegável | seguir âncora, identificar seção, restaurar endereço | Retorno pelo histórico recupera a seção solicitada. |
| [B011](especificacoes/B001.md#b011) · Acordeão | expandir uma, expandir várias, recolher, comunicar estado | Sob exclusão mútua abrir outra seção não deixa foco escondido. |
| [B012](especificacoes/B001.md#b012) · Painel lateral | abrir painel, operar em modo persistente, dispensar transitório, retomar | Trocar largura não prende foco no painel persistente. |
| [B013](especificacoes/B001.md#b013) · Painel contextual | abrir junto à origem, acessar controles, fechar, retomar | Fechar durante edição não dispara a ação vizinha. |
| [B014](especificacoes/B001.md#b014) · Painel suspenso | revelar, ancorar, ajustar às bordas, recolher | Na borda inferior preservar leitura e saída sem impor papel de menu. |
| [B015](especificacoes/B001.md#b015) · Confirmação de decisão | expor consequência, desistir, confirmar uma vez | Escape não efetiva a ação irreversível. |
| [B016](especificacoes/B001.md#b016) · Indicador de etapas | ler posição, distinguir conclusão, indicar bloqueio, rever etapa disponível | Indicação de avanço não valida etapa incompleta. |
| [B017](especificacoes/B001.md#b017) · Linha do tempo | ordenar eventos, ler datas, mudar orientação | A sequência de leitura permanece cronológica em coluna. |
| [B018](especificacoes/B018.md#b018) · Lista de seleção | percorrer opções, selecionar, desfazer, enviar | Mover o foco não confirma opção no perfil de confirmação explícita. |
| [B019](especificacoes/B018.md#b019) · Seleção múltipla em grupo | marcar várias, limitar, contar, desmarcar | No limite ainda é possível remover uma escolha. |
| [B020](especificacoes/B018.md#b020) · Seleção múltipla compacta | abrir lista, selecionar vários, revisar, remover um, confirmar, filtrar, selecionar todos, localizar excedentes | Remover item intermediário não troca as chaves restantes. |
| [B021](especificacoes/B018.md#b021) · Sugestões de texto | digitar, sugerir, aceitar sugestão, manter texto livre | Sem correspondência o texto válido ainda segue no envio. |
| [B022](especificacoes/B018.md#b022) · Entrada de etiquetas | criar termo, editar, deduplicar, excluir | Colar termo duplicado não apaga seu vizinho. |
| [B023](especificacoes/B018.md#b023) · Etiqueta | ler termo, identificar vínculo, remover quando permitido | Com rótulos iguais identificar qual associação foi removida. |
| [B024](especificacoes/B018.md#b024) · Filtro por opções | aplicar filtros, listar ativos, limpar um, limpar todos | Sem resultados ainda se consegue remover o critério. |
| [B025](especificacoes/B018.md#b025) · Telefone | escolher país, editar número, validar, serializar | Troca de país não duplica prefixo nem elimina zero significativo. |
| [B026](especificacoes/B018.md#b026) · Entrada com máscara | aplicar máscara, colar, apagar segmento, enviar valor | Excluir no separador preserva dados vizinhos e posição de edição. |
| [B027](especificacoes/B018.md#b027) · Código de verificação | colar código, preencher automaticamente, corrigir dígito, confirmar | Código com zero inicial chega inteiro sem envio prematuro. |
| [B028](especificacoes/B018.md#b028) · Hora | editar hora, mudar convenção, validar intervalo, serializar | Meia-noite e meio-dia permanecem distintos sem conversão de fuso implícita. |
| [B029](especificacoes/B018.md#b029) · Calendário em linha | percorrer dias, trocar mês, identificar hoje, escolher dia permitido | Dia bloqueado nunca é confirmado por teclado. |
| [B030](especificacoes/B018.md#b030) · Intervalo de datas | escolher início, escolher fim, validar intervalo, cancelar | Cancelar após apenas um extremo mantém o par anterior. |
| [B031](especificacoes/B018.md#b031) · Controle deslizante | arrastar, ajustar por tecla, aplicar passo, informar valor | A tecla no extremo não ultrapassa o máximo. |
| [B032](especificacoes/B018.md#b032) · Intervalo numérico | mover mínimo, mover máximo, identificar alça, validar distância | Alças coincidentes conservam nomes e acesso independente. |
| [B033](especificacoes/B018.md#b033) · Avaliação | ler escala, pontuar, limpar, consultar sem editar | Ausência de nota não aparece como pior nota. |
| [B034](especificacoes/B018.md#b034) · Seleção de cor | editar código, usar painel, ajustar transparência, validar formato | Formato sem alfa não descarta transparência silenciosamente. |
| [B035](especificacoes/B018.md#b035) · Amostras de cor | comparar amostras, escolher pelo nome, conferir código | Em cores forçadas a opção continua identificável. |
| [B036](especificacoes/B018.md#b036) · Área de recebimento | receber por arraste, escolher por controle, validar, recusar | O mesmo arquivo inválido recebe a mesma justificativa pelos dois caminhos. |
| [B037](especificacoes/B018.md#b037) · Envio de arquivos | enfileirar, acompanhar arquivo, cancelar um, repetir falha, concluir | Repetir o segundo envio não reenvia o primeiro concluído. |
| [B038](especificacoes/B038.md#b038) · Indicador de estado | identificar entidade, ler estado, atualizar indicação | Sem sinal colorido permanece texto inequívoco. |
| [B039](especificacoes/B038.md#b039) · Medidor de nível | ler escala, identificar faixa desejável, comparar valor | Medição fora da faixa não vira progresso de tarefa. |
| [B040](especificacoes/B038.md#b040) · Indicador numérico | ler número, conferir unidade, comparar período | Indisponibilidade não exibe zero ou tendência fictícia. |
| [B041](especificacoes/B038.md#b041) · Lista de registros | localizar registro, ordenar, executar ação da linha | Após ordenar dois homônimos a ação segue a mesma chave. |
| [B042](especificacoes/B038.md#b042) · Pares de termo e valor | ler termo, localizar descrição, acomodar valor longo | Chaves repetidas mantêm cada descrição no grupo de origem. |
| [B043](especificacoes/B038.md#b043) · Árvore navegável | expandir ramo, navegar por nível, selecionar, recolher | Recolher ancestral com foco interno preserva destino de foco acessível. |
| [B044](especificacoes/B038.md#b044) · Região rolável | identificar continuação, entrar, rolar, sair | No último item Tab permite sair da região. |
| [B045](especificacoes/B038.md#b045) · Carrossel | avançar, recuar, escolher item, pausar rotação, retomar | Após pausa explícita a rotação não reinicia ao sair o foco. |
| [B046](especificacoes/B038.md#b046) · Visualizador de mídia | ampliar, consultar legenda, navegar, fechar, voltar à origem | Mídia indisponível não esconde a saída para a miniatura. |
| [B047](especificacoes/B038.md#b047) · Galeria | percorrer miniaturas, selecionar, identificar legenda, abrir mídia | Substituir imagem atrasada não atribui legenda de outro item. |
| [B048](especificacoes/B038.md#b048) · Figura com legenda | ler descrição, vincular legenda, consultar fonte | Imagem ausente mantém a referência e evita leitura duplicada. |
| [B049](especificacoes/B038.md#b049) · Citação | ler trecho, reconhecer idioma, identificar autoria | Quebra de coluna não incorpora a atribuição ao trecho citado. |
| [B050](especificacoes/B038.md#b050) · Trecho de código | ler código, preservar espaços, selecionar, copiar texto limpo | Realce e numeração não contaminam o texto copiado. |
| [B051](especificacoes/B038.md#b051) · Atalho apresentado | identificar teclas, distinguir sequência, adaptar plataforma | Ler duas etapas não sugere pressionar todas as teclas juntas. |
| [B052](especificacoes/B038.md#b052) · Marcação de resultados | localizar ocorrência, ler contagem, copiar texto original | Marcação repetida não multiplica o conteúdo selecionado. |
| [B053](especificacoes/B038.md#b053) · Expansão de texto longo | expandir, ler trecho final, recolher, recuperar posição | Recolher não mantém foco em trecho oculto. |
| [B054](especificacoes/B054.md#b054) · Data e hora locais | ler instante, converter fuso, recuperar original | Na virada do dia ainda se identifica o instante de origem. |
| [B055](especificacoes/B054.md#b055) · Tempo relativo | calcular tempo relativo, atualizar, consultar absoluto | Mudança de referência não oculta data e hora exatas. |
| [B056](especificacoes/B054.md#b056) · Número localizado | formatar sinal, aplicar moeda, agrupar dígitos, arredondar | Trocar localidade não muda a magnitude ou a moeda. |
| [B057](especificacoes/B054.md#b057) · Tamanho de arquivo | escolher base, dimensionar unidade, consultar bytes | Distinguir 1000 de 1024 mesmo se houver arredondamento. |
| [B058](especificacoes/B054.md#b058) · Contagem temporal | calcular intervalo, atualizar, sinalizar término | Após pausa longa retomar pelo instante real sem anunciar cada segundo. |
| [B059](especificacoes/B054.md#b059) · Código QR | mostrar código, ler destino, abrir alternativa | Sem imagem o destino textual corresponde ao mesmo recurso. |
| [B060](especificacoes/B054.md#b060) · Resultado de operação | resumir resultado, separar falhas, retomar pendências | Conclusão parcial não propõe repetir itens já efetivados. |
| [B061](especificacoes/B054.md#b061) · Faixa de aviso | exibir comunicado, acessar ação, liberar leitura | Com zoom a faixa não encobre o primeiro alvo. |
| [B062](especificacoes/B054.md#b062) · Identidade de pessoa | identificar pessoa, distinguir papel, comunicar presença | Sem avatar duas pessoas homônimas continuam distinguíveis pelo contexto. |
| [B063](especificacoes/B054.md#b063) · Entrada com ações anexas | ler unidade, editar, acionar auxiliar, enviar campo | Ação adjacente não inclui prefixo decorativo no valor. |
| [B064](especificacoes/B054.md#b064) · Ajuda sob demanda | abrir ajuda, seguir link, dispensar, retomar edição | No toque a explicação não desaparece antes de alcançar o link. |
| [B065](especificacoes/B054.md#b065) · Escolha por cartões | ler descrição, escolher cartão, alterar escolha, enviar | Clique na legenda aciona exatamente uma vez. |
| [B066](especificacoes/B054.md#b066) · Retorno contextual | voltar à origem, usar destino seguro | Abertura por link direto oferece retorno local válido. |
| [B067](especificacoes/B054.md#b067) · Participantes | contar pessoas, identificar visíveis, abrir excedentes, fechar | Com um único espaço disponível nenhum membro fica sem acesso. |
| [B068](especificacoes/B054.md#b068) · Botão com ação alternativa | acionar principal, abrir alternativas, escolher, cancelar | Abrir a lista não executa o comando principal. |
| [B069](especificacoes/B054.md#b069) · Conteúdo exclusivo para leitura assistida | adicionar contexto, vincular leitura, excluir duplicação | Sem estilos o contexto permanece compreensível e nenhum foco é invisível. |
| [B070](especificacoes/B054.md#b070) · Destaque editorial | ler chamada, acessar mídia, seguir ação | Em coluna a ação não antecede a explicação necessária. |
| [B071](especificacoes/B054.md#b071) · Elemento aderente | aderir durante rolagem, liberar espaço, voltar ao fluxo | Se o foco ficar coberto a região deve ceder espaço. |
| [B072](especificacoes/B054.md#b072) · Alternância entre representações | ler valor, alternar representação, identificar estado atual | Alternância repetida não muda o valor nem duplica anúncio. |
| [B073](especificacoes/B054.md#b073) · Quadro proporcional | reservar proporção, ajustar ao recipiente, substituir mídia ausente | Na troca de orientação não deformar nem cortar informação essencial. |

## Avançados · 263 verificações

| Ficha | Operações a separar em H, J e F | Contraprova ou resultado de limite |
|---|---|---|
| [A001](especificacoes/A001.md#a001) · Ações sobre seleção | selecionar lote, contar, paginar, executar em grupo | Mudar página conserva a seleção válida e informa o alcance da ação. |
| [A002](especificacoes/A001.md#a002) · Escolha de ações em folha | mostrar opções, escolher, cancelar, devolver foco | Cancelar na folha não age no item de fundo. |
| [A003](especificacoes/A001.md#a003) · Folha deslizante | expandir por gesto, expandir por comando, dispensar, retomar | Gesto interrompido não aprisiona a pessoa entre dois estados. |
| [A004](especificacoes/A001.md#a004) · Menu de contexto | abrir pelo teclado, abrir por ponteiro, identificar alvo, executar | Após reordenação recusar ação sobre alvo substituído. |
| [A005](especificacoes/A001.md#a005) · Barra de menus | percorrer por setas, abrir submenu, usar atalho, sair por Escape | Escape fecha um nível por vez e mantém o caminho de volta. |
| [A006](especificacoes/A001.md#a006) · Navegação por categorias | explorar categorias, revelar subnível, seguir destino, voltar | Todos os destinos continuam disponíveis sem hover. |
| [A007](especificacoes/A001.md#a007) · Barra de destinos principais | trocar destino, indicar atual, recuperar posição, respeitar área segura | Ao voltar com teclado virtual o alvo ativo permanece visível. |
| [A008](especificacoes/A001.md#a008) · Paleta de comandos | buscar, revisar contexto, executar por teclado, desistir | Consulta vazia não dispara o primeiro comando por engano. |
| [A009](especificacoes/A001.md#a009) · Ações excedentes | medir espaço, recolher excedentes, revelar, restaurar ações | Ao estreitar não duplicar ação ativa nem perder sua referência. |
| [A010](especificacoes/A001.md#a010) · Prévia contextual | abrir por foco, abrir por toque, inspecionar, dispensar | Prévia fechada não navega para o objeto. |
| [A011](especificacoes/A001.md#a011) · Visita guiada | ancorar passo, avançar, pular, encerrar, retomar | Alvo ausente não interrompe a saída ou altera dados. |
| [A012](especificacoes/A001.md#a012) · Assistente de etapas | validar etapa, avançar, voltar, retomar, concluir | Clique repetido ao final não confirma duas vezes. |
| [A013](especificacoes/A001.md#a013) · Central de notificações | ler histórico, filtrar, marcar leitura, recuperar pendentes | Marcar os visíveis não consome os avisos ocultos pelo filtro. |
| [A014](especificacoes/A001.md#a014) · Janela flutuante | mover, redimensionar, recuperar painel | Após reduzir janela ainda se alcançam título e saída. |
| [A015](especificacoes/A001.md#a015) · Divisor ajustável | ajustar por arraste, ajustar por teclas, limitar, restaurar | Ao atingir o mínimo conservar acesso aos dois lados. |
| [A016](especificacoes/A016.md#a016) · Escolha em cascata | escolher ancestral, restringir lista, rever descendentes, confirmar | Mudar o ancestral invalida apenas opções incompatíveis. |
| [A017](especificacoes/A016.md#a017) · Seleção hierárquica | expandir caminho, escolher nós, aplicar regra de descendência, revisar | Distinguir ramo parcialmente escolhido de todos os filhos selecionados. |
| [A018](especificacoes/A016.md#a018) · Transferência entre listas | selecionar subconjunto, transferir, devolver, restaurar ordem | Item bloqueado não muda de lista na transferência em lote. |
| [A019](especificacoes/A016.md#a019) · Menções | buscar referência, vincular identidade, desfazer, manter texto | Resposta antiga não associa outra pessoa ao termo editado. |
| [A020](especificacoes/A016.md#a020) · Edição no local | iniciar edição, salvar, recusar, restaurar original | Recusa preserva original e oferece recuperação do rascunho. |
| [A021](especificacoes/A016.md#a021) · Editor de dados estruturados | editar estrutura, localizar erro, corrigir, revalidar | Sintaxe incompleta permanece editável sem perda do trecho inválido. |
| [A022](especificacoes/A016.md#a022) · Editor de texto rico | selecionar, formatar, desfazer, refazer, exportar semântica | Após desfazer verificar seleção e leitura da saída. |
| [A023](especificacoes/A016.md#a023) · Leitor de Markdown | ler títulos, seguir links permitidos, ler código, restringir marcação | Trecho de código não se torna ação executável. |
| [A024](especificacoes/A016.md#a024) · Coleta de traço | traçar, corrigir, limpar, usar alternativa | Interrupção do ponteiro não confirma o traço. |
| [A025](especificacoes/A016.md#a025) · Seletor angular | ajustar ângulo, cruzar origem, informar sentido | Passar pelo fim da escala não inverte a direção escolhida. |
| [A026](especificacoes/A016.md#a026) · Área de cor bidimensional | ajustar primeiro canal, ajustar segundo canal, digitar valores, confirmar | Alterar um eixo não muda o outro. |
| [A027](especificacoes/A016.md#a027) · Ajuste de canal de cor | editar canal, limitar valor, conservar demais canais | Alterar transparência não muda a matiz. |
| [A028](especificacoes/A016.md#a028) · Disco cromático | percorrer matiz, escolher por teclado, consultar valor | Na passagem pelo zero manter equivalência do valor numérico. |
| [A029](especificacoes/A016.md#a029) · Seletor por colunas móveis | percorrer coluna, sincronizar dependências, confirmar conjunto, cancelar | Mudança em coluna anterior não confirma combinação impossível. |
| [A030](especificacoes/A016.md#a030) · Data e hora combinadas | escolher dia, editar hora, escolher fuso, resolver ambiguidade | Hora local repetida exige distinguir o instante escolhido. |
| [A031](especificacoes/A016.md#a031) · Agenda | percorrer agenda, distinguir sobreposição, mudar visão, alterar compromisso | Eventos simultâneos permanecem acessíveis na sequência cronológica. |
| [A032](especificacoes/A016.md#a032) · Operador de condições | combinar critérios, mudar conjunção, explicar efeito, remover condição | Ao trocar E por OU preservar termos e indicar o novo alcance. |
| [A033](especificacoes/A033.md#a033) · Grade interativa | navegar por célula, ordenar, filtrar, selecionar, editar, cancelar, confirmar | Cancelar após ordenar preserva a chave da linha e a coluna ativas. |
| [A034](especificacoes/A033.md#a034) · Coleção com navegação em grade | percorrer itens, entrar em ação interna, selecionar, retornar | Executar controle interno não alterna seleção incidentalmente. |
| [A035](especificacoes/A033.md#a035) · Coleção virtualizada | mudar janela, informar total, preservar identidade, recuperar posição, paginar | Item editado fora da janela não transfere seus dados ao substituto. |
| [A036](especificacoes/A033.md#a036) · Carregamento incremental | solicitar trecho, anexar uma vez, repetir falha, avançar manualmente | Dois gatilhos simultâneos não duplicam registros. |
| [A037](especificacoes/A033.md#a037) · Atualização por gesto | atualizar por gesto, atualizar por comando, preservar posição | Requisição antiga não sobrescreve o conjunto mais recente. |
| [A038](especificacoes/A033.md#a038) · Reordenação de itens | mover por gesto, mover por teclado, cancelar, anunciar posição | Cancelar reposiciona o mesmo item sem mudar ordem persistida. |
| [A039](especificacoes/A033.md#a039) · Ações por deslizamento | revelar por gesto, revelar por comando, executar, fechar | Arraste parcial não executa ação destrutiva. |
| [A040](especificacoes/A040.md#a040) · Prévia de arquivo | abrir prévia, verificar formato, acessar alternativa, voltar à fila | Arquivo sem prévia mantém nome e retorno para a mesma posição. |
| [A041](especificacoes/A040.md#a041) · Captura de foto | pedir acesso, capturar, revisar, encerrar câmera, escolher arquivo | Recusa permite escolher arquivo sem alegar captura realizada. |
| [A042](especificacoes/A040.md#a042) · Recorte de imagem | delimitar área, ajustar, rever, desfazer | Cancelar não sobrescreve a imagem original. |
| [A043](especificacoes/A040.md#a043) · Comparação de imagens | mover divisor, identificar lados, ler cada figura | Um extremo totalmente oculto ainda tem descrição acessível. |
| [A044](especificacoes/A040.md#a044) · Imagem animada controlável | reproduzir, pausar, exibir alternativa estática, retomar, reiniciar, repetir | Movimento reduzido preserva entendimento sem reprodução. |
| [A045](especificacoes/A040.md#a045) · Reprodutor de vídeo | reproduzir, pausar, buscar posição, escolher legenda, ler transcrição, retomar | Troca de legenda não reinicia o vídeo. |
| [A046](especificacoes/A040.md#a046) · Fila de reprodução | escolher item, avançar, voltar, preservar estado de reprodução | Trocar item em pausa não inicia áudio. |
| [A047](especificacoes/A040.md#a047) · Quadro incorporado com zoom | entrar na superfície, ampliar, reduzir, sair por teclado | Em ampliação máxima a saída continua alcançável. |
| [A048](especificacoes/A040.md#a048) · Paleta derivada de mídia | analisar mídia, sugerir paleta, verificar contraste, aplicar reserva | Mídia inacessível conserva paleta legível e previsível. |
| [A049](especificacoes/A040.md#a049) · Conversa | ler histórico, enviar, identificar autoria, sinalizar novas mensagens | Chegada de mensagem não retira a pessoa do trecho anterior. |
| [A050](especificacoes/A040.md#a050) · Conteúdo remoto incorporado | solicitar origem permitida, substituir, recuperar falha, descartar | Resposta após descarte não altera outra região. |
| [A051](especificacoes/A040.md#a051) · Mural de alturas variáveis | distribuir cartões, recalcular alturas, percorrer em ordem | Imagem tardia preserva a sequência editorial e o foco. |
| [A052](especificacoes/A040.md#a052) · Marca de identificação | identificar prévia, ler conteúdo, selecionar texto, operar documento | A marca não intercepta seleção ou clique. |
| [A053](especificacoes/A053.md#a053) · Visualização de dados | comparar séries, identificar unidade, distinguir ausências, consultar tabela | Repetir em cartesiano, circular e radial. Nulo não aparece como zero. |
| [A054](especificacoes/A053.md#a054) · Minigráfico de tendência | ler tendência, consultar intervalo, identificar extremos | Uma única amostra não implica crescimento. |
| [A055](especificacoes/A053.md#a055) · Mapa de atividade por data | localizar dia, comparar intensidade, consultar valor, ler tabela | Dia sem medição permanece distinto de atividade zero. |
| [A056](especificacoes/A053.md#a056) · Progresso de tarefas paralelas | acompanhar tarefa, calcular total, identificar falha parcial, retomar, cancelar uma tarefa, ponderar progresso | Uma falha não aparece como sucesso agregado. |
| [A057](especificacoes/A053.md#a057) · Espera sobre região | suspender operação, informar espera, permitir saída, devolver foco | A região vizinha continua operável durante o bloqueio. |
| [A058](especificacoes/A053.md#a058) · Progresso de navegação | iniciar navegação, indicar destino, cancelar, concluir | Cancelar o destino anterior não encerra o indicador do atual. |
| [A059](especificacoes/A053.md#a059) · Faixa de conteúdo em movimento | percorrer, pausar, revelar fluxo estático | Sem movimento o último item continua disponível. |
| [A060](especificacoes/A053.md#a060) · Transição numérica | sinalizar mudança, atualizar número, expor valor final | Duas mudanças rápidas anunciam o resultado vigente sem ler cada quadro. |
| [A061](especificacoes/A053.md#a061) · Moldura de demonstração | explicar cenário, identificar ilustração, abrir exemplo real | Comando desenhado não recebe foco como se funcionasse. |
| [A062](especificacoes/A053.md#a062) · Anúncio de mudanças | priorizar anúncio, deduplicar, comunicar atualização, manter foco | Reabrir região não relê todo o histórico. |
| [A063](especificacoes/A053.md#a063) · Seleção de conteúdo alternativo | selecionar opção válida, manter leitura, recuperar alternativa | Conteúdo tardio não substitui o trecho em leitura. |
| [A064](especificacoes/A053.md#a064) · Insígnia de conquista | identificar categoria, consultar critério, distinguir estágio, informar obtenção | Conquista ainda pendente não se apresenta como obtida. |
| [A065](especificacoes/A053.md#a065) · Limite de foco temporário | entrar em modal, limitar percurso, aninhar, sair, devolver foco | Sair da modal interna restitui a externa sem liberar o fundo. |
