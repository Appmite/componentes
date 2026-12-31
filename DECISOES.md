# Decisões de projeto dos 180 componentes

Revisão 11 • Etapa 4 • [C5.5](RCF.md#c55-projeto-verificável-e-classificação-por-tarefa). Este anexo completa cada ficha com a decisão de limite, o caso que deve aparecer no conjunto e a separação das operações por formato. As diferenças de configuração, risco, entrada, estado e [base sem script](especificacoes/README.md) continuam nas fichas. Aplicar conjuntamente os [18 contratos por ID](MATRIZ-REUSO.md), as [partes e escopos de tema](VARIAVEIS.md), as [capacidades ampliadas](especificacoes/AMPLIADO.md) e as [contraprovas](OPERACOES.md). Valores ilustrativos dos percursos não viram padrões da API.

## Como decidir e verificar

Cada operação abaixo tem uma rota de prova. A primeira letra descreve a hipótese no formato H. Para a mesma operação, aplicar também as colunas J e F da linha correspondente. São 699 decisões em três formatos antes das variações. Uma operação pode exigir mais de um ensaio. O ensaio sem script é obrigatório em todas as linhas, inclusive quando se prevê perda. Nenhum símbolo representa classe de compatibilidade ou resultado medido.

| Rota | H · HTML e CSS | J · CSS e JS nativo | F · fonte SCSS/TSX |
|---|---|---|---|
| N | Tentar o efeito pela semântica, conteúdo fornecido ou apresentação nativa. Conferir DOM, teclado e valor resultante. | Preservar a ação do navegador sem interceptação ou segundo efeito. | Compilar a entrada isolada, comparar estrutura e comportamento com H. Recusar dependência de execução desnecessária. |
| P | Verificar no navegador, dispositivo e modalidade declarados. Na ausência de suporte manter a alternativa da ficha. | Detectar a capacidade pertinente antes de complementar. Repetir com recusa, falha e indisponibilidade. | Compor com e sem capacidade disponível, sem exigir provedor ao importar. Comparar a alternativa produzida com H. |
| D | Depende de conteúdo preparado, destino ou confirmação do hospedeiro. Provar qual parte o HTML entrega e qual ocorre no destinatário. | Separar pedido, resposta atual, rejeição e descarte. Não criar serviço obrigatório. | Tipar limite e retorno. Testar consumidor mínimo, resultado rejeitado e ausência de integração sem trocar dados de instância. |
| X | A base da ficha preserva outra ação útil. Há risco de perda da operação específica. Tentar a operação nativa e registrar eventual equivalência. | Isolar a coordenação adicional e sua justificativa G3. Provar efeito, cancelamento e retirada, sem prometer simulação como efeito real. | Comparar com e sem o módulo pertinente. Não incluir a extensão no custo mínimo dos demais controles. |

**Exemplo.** B007 exige seleção, escrita, retorno e recuperação. Conseguir selecionar o endereço em H não comprova escrita automática. Em J, recusar a permissão durante a operação deve manter a seleção disponível e impedir sucesso falso. Em F, retirar o módulo e confirmar que o texto continua disponível. Repetir no navegador real antes de classificar o suporte.

## Parâmetros e resultados obrigatórios

1. **Entrada.** Combinar as opções da ficha com o tipo e padrão do [contrato comum](REUTILIZACAO.md). Sem valor confirmado, iniciar sem seleção, efeito externo, confirmação ou erro artificial. Texto editável vazio, coleção vazia, binário desligado e superfície transitória fechada salvo indicação da ficha ou padrão nativo distinto. Um valor externo válido prevalece sobre o inicial. Um estado externo sem confirmação preserva o anterior. Não escolher automaticamente o primeiro registro. Distinguir omissão, zero, falso, nulo, vazio e tipo inválido. Se o domínio exigir uma escolha, exigir configuração válida ou seguir a regra nativa documentada. Nunca produzir alvo fictício.
2. **Estímulo e guarda.** Para cada verbo partir da variante indicada e também do mínimo válido. Executar com alvo existente, habilitado, valor válido e permissão, depois invalidar cada condição pertinente separadamente. Bloqueio não produz efeito. Leitura ou seleção de texto continua disponível quando aplicável. Tratar foco, alteração provisória, seleção, envio e confirmação como acontecimentos diferentes. Em composição a operação pertence ao ID que a executa, inclusive dentro de um cartão ou formulário.
3. **Saída.** A ação aceita produz o efeito descrito uma vez. Verificar identidade, estado percebido, nome, valor, destino do foco, anúncio e dados submetidos. Não mover o foco por atualização passiva. Erro acionável associa problema e recuperação ao alvo. Em recusa preservar o confirmado e a edição recuperável. Em cancelamento voltar ao estado anterior sem duplicação. Descartar resposta antiga mesmo após desmontagem. Fechar primeiro a superfície interna. Se o alvo saiu, usar o próximo válido, depois o anterior, depois a origem lógica da tarefa.
4. **Formulário.** Entradas bem-sucedidas seguem o nome, valor e vínculo da ficha. Controle auxiliar sem intenção explícita de envio não contribui par. Testar ausência de nome, externo associado, duas instâncias, desabilitado, inicialização e reset. Para composição passiva, provar a invariância dos pares dos filhos. Para leitura pura registrar ausência de entrada própria. Não transportar segredo para diagnóstico, exemplo ou histórico.
5. **Domínio.** Cruzar cada opção discreta válida e cada estado permitido da ficha. Para intervalo, provar mínimo, máximo, valor interno e vizinhos dentro e fora, na unidade e passo declarados. Para coleções, vazio, único, muitos, duplicata de chave, remoção do ativo e indisponibilidade. Para tempos e recursos, atraso, inversão, falha e repetição. Incompatibilidades exigem motivo por regra. A escolha representativa abaixo expõe o limite citado e não reduz a matriz de aceite individual.
6. **Integração.** Repetir em Linha claro e escuro e Acervo claro e escuro, escopo aninhado, instância vizinha, página e incorporação. Em pt-BR conferir acentos, valores e rótulos. Repetir com texto longo, RTL, toque, teclado, voz, ampliação, contraste e movimento reduzido. Aplicar [G5](https://github.com/Appmite/RCF-transversal/blob/dev/PROTOTIPACAO.md) e [G6](https://github.com/Appmite/RCF-transversal/blob/dev/OTIMIZACAO.md). Sem orçamento fundamentado do alvo, bloquear produção. Não usar tamanho do SVG como orçamento de CSS.

Cada título de percurso corresponde a uma tarefa na [pauta de conjunto](COBERTURA-CONJUNTO.md). As três colunas de desenho representam momentos ou alternativas da tarefa. Uma sequência de amostras não implica que todas as superfícies estejam abertas ao mesmo tempo. Verificar cada momento com o caminho de saída e a contraprova do ID em OPERACOES. Registrar versão, ambiente, evidência, perda e retorno por operação. Não transferir o resultado de uma rota ou tema para outro.

## 01 · Ler um guia extenso

Localize a instalação, consulte o segundo capítulo e retome a leitura sem perder a seção.

### Encontrar o guia

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E042 · Salto ao conteúdo](especificacoes/E032.md#e042)<br>Salto em foco | N · revelar ao foco<br>N · saltar<br>P · continuar no destino | Na entrada, revelar o salto antes da navegação. Se faltar a âncora, reprovar a composição. |
| [A007 · Barra de destinos principais](especificacoes/A001.md#a007)<br>Destino Guias ativo | N · trocar destino<br>N · indicar atual<br>P · recuperar posição<br>N · respeitar área segura | Conservar a posição por destino ao voltar. Respeitar a área segura inferior. |
| [A006 · Navegação por categorias](especificacoes/A001.md#a006)<br>Categoria expandida | N · explorar categorias<br>N · revelar subnível<br>N · seguir destino<br>N · voltar | Abrir por toque sem apontador. A categoria com filhos mantém acesso à própria página. |
| [E004 · Navegação de links](especificacoes/E001.md#e004)<br>Ramo de instalação | N · revelar ramo<br>N · seguir destino<br>N · sinalizar atual<br>N · recolher | Escolher um destino real. Indicar a página atual apenas no seu conjunto. |
| [E005 · Caminho de navegação](especificacoes/E001.md#e005)<br>Caminho de três níveis | N · ler caminho<br>N · voltar ao ancestral<br>N · localizar atual | Preservar o ancestral intermediário ao condensar. O último termo identifica a página. |
| [E008 · Ícone](especificacoes/E001.md#e008)<br>Símbolo de referência | N · nomear informação<br>N · omitir decoração<br>N · substituir recurso ausente | Texto adjacente já nomeia o livro. Sem o desenho, manter a mesma informação. |

### Consultar o capítulo

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B071 · Elemento aderente](especificacoes/B054.md#b071)<br>Título aderente | N · aderir durante rolagem<br>P · liberar espaço<br>P · voltar ao fluxo | Soltar a faixa se o salto ficar encoberto, inclusive após ampliar a fonte. |
| [E009 · Texto e título](especificacoes/E001.md#e009)<br>Título de capítulo | N · expor nível<br>N · ampliar texto<br>N · aplicar direção local | Manter o nível dentro de uma página aninhada. Permitir duas linhas sem truncar. |
| [B010 · Sumário navegável](especificacoes/B001.md#b010)<br>Índice de âncoras | N · seguir âncora<br>N · identificar seção<br>P · restaurar endereço | Identificar instalação pelo fragmento. Ao voltar restaurar a seção, sem trocar o documento. |
| [E006 · Abas](especificacoes/E001.md#e006)<br>Aba manual ativa | X · ativar aba<br>X · percorrer abas<br>D · carregar painel<br>X · trocar painel<br>X · ativar manualmente<br>X · ativar automaticamente<br>X · remover ativa | Na ativação manual, mover foco não troca conteúdo. Ao remover a ativa preferir a próxima habilitada. |
| [E012 · Separador](especificacoes/E001.md#e012)<br>Divisão horizontal | N · marcar mudança de assunto<br>N · orientar divisão<br>N · ocultar adorno | Marcar ruptura de assunto. Se for só alinhamento não anunciar separador. |
| [E014 · Lista](especificacoes/E001.md#e014)<br>Instruções ordenadas | N · percorrer itens<br>N · identificar ordem<br>N · seguir sublista | Inserir um passo preserva sequência, numeração e nível dos subitens. |
| [B069 · Conteúdo exclusivo para leitura assistida](especificacoes/B054.md#b069)<br>Contexto do link | N · adicionar contexto<br>N · vincular leitura<br>N · excluir duplicação | Acrescentar “do guia de instalação” ao destino Ler mais uma vez, sem criar alvo ou tabulação. |

### Retomar a leitura

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B011 · Acordeão](especificacoes/B001.md#b011)<br>Acordeão com duas seções | P · expandir uma<br>N · expandir várias<br>N · recolher<br>N · comunicar estado | Selecionar múltipla por padrão neste percurso. Fechar uma preserva a outra. |
| [B044 · Região rolável](especificacoes/B038.md#b044)<br>Exemplo rolável | P · identificar continuação<br>P · entrar<br>N · rolar<br>N · sair | Conter apenas o trecho extenso. No limite final Tab sai para a próxima ação. |
| [E002 · Link](especificacoes/E001.md#e002)<br>Link com destino | N · abrir destino<br>P · abrir em nova guia<br>P · copiar endereço<br>N · indicar atual | Menu nativo e cópia do endereço continuam possíveis. Visita não indica página atual. |
| [E007 · Paginação](especificacoes/E001.md#e007)<br>Página 2 de 8 | N · avançar<br>N · retroceder<br>N · ir à página<br>P · restaurar posição<br>N · preservar filtros<br>D · ajustar à redução do total | A URL retém o filtro. Se o total cair abaixo da página atual solicitar a última válida uma vez. |
| [B009 · Retorno ao início](especificacoes/B001.md#b009)<br>Volta ao topo | N · voltar ao topo<br>P · reposicionar foco<br>N · reduzir movimento | Levar o próximo Tab ao início lógico mesmo com movimento reduzido. |
| [B066 · Retorno contextual](especificacoes/B054.md#b066)<br>Volta ao índice | P · voltar à origem<br>N · usar destino seguro | Sem origem local confiável usar o índice explícito. Nunca depender de voltar uma entrada às cegas. |


## 02 · Organizar arquivos

Selecione duas notas, escolha uma ação e recupere o conteúdo se a cópia for recusada.

### Preparar a seleção

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A005 · Barra de menus](especificacoes/A001.md#a005)<br>Menu de aplicação | X · percorrer por setas<br>X · abrir submenu<br>X · usar atalho<br>X · sair por Escape | Com Arquivo ativo, abrir submenu por seta. Escape volta ao item pai sem executar. |
| [B005 · Barra de ferramentas](especificacoes/B001.md#b005)<br>Barra de edição | N · entrar na barra<br>X · percorrer ações<br>D · executar<br>N · sair | Um ponto de entrada no perfil composto. Ao condensar reencontrar a ferramenta focada. |
| [B002 · Botão de alternância](especificacoes/B001.md#b002)<br>Destaque pressionado | X · pressionar<br>X · liberar<br>X · comunicar estado | Conservar o nome “Fixar” ao alternar. O estado pressionado não participa do envio. |
| [B003 · Grupo de alternâncias](especificacoes/B001.md#b003)<br>Ferramentas combináveis | N · escolher uma<br>N · combinar várias<br>X · limpar seleção | Permitir mais de uma neste perfil. Limpar restaura nenhuma, salvo exigência explícita. |
| [B004 · Controle segmentado](especificacoes/B001.md#b004)<br>Modo de lista | N · ler modo<br>N · escolher segmento<br>D · confirmar mudança | Escolher a grade muda o modo após confirmação, sem produzir navegação por abas. |
| [B072 · Alternância entre representações](especificacoes/B054.md#b072)<br>Duas representações | N · ler valor<br>N · alternar representação<br>N · identificar estado atual | Alternar tamanho exato e abreviado do mesmo arquivo. Preservar a quantidade original. |
| [A001 · Ações sobre seleção](especificacoes/A001.md#a001)<br>Duas notas selecionadas | N · selecionar lote<br>X · contar<br>D · paginar<br>D · executar em grupo | Contar chaves válidas através das páginas. Recusar lote vazio e excluir registros removidos. |

### Escolher o comando

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A008 · Paleta de comandos](especificacoes/A001.md#a008)<br>Paleta com consulta | D · buscar<br>D · revisar contexto<br>N · executar por teclado<br>P · desistir | Buscar “mover” no escopo das duas notas. Sem alvo elegível não há comando padrão. |
| [E003 · Menu de comandos · MenuX](especificacoes/E001.md#e003)<br>Menu com submenu | X · abrir<br>X · navegar por setas<br>X · entrar em submenu<br>D · executar<br>X · dispensar<br>X · devolver foco<br>X · buscar por prefixo<br>X · ir ao início<br>X · ir ao fim<br>X · cancelar escolha | Abrir destinos por seta e buscar por prefixo. Cancelar volta ao acionador sem executar. |
| [A004 · Menu de contexto](especificacoes/A001.md#a004)<br>Menu da segunda nota | X · abrir pelo teclado<br>X · abrir por ponteiro<br>X · identificar alvo<br>D · executar | A ação contextual usa a chave apontada. Se a linha sumir fechar o menu sem transferir a ação. |
| [B051 · Atalho apresentado](especificacoes/B038.md#b051)<br>Sequência em duas partes | N · identificar teclas<br>N · distinguir sequência<br>D · adaptar plataforma | Ler a combinação e depois a tecla final. Adaptar símbolo à plataforma sem instalar atalho. |
| [A009 · Ações excedentes](especificacoes/A001.md#a009)<br>Excedente aberto | X · medir espaço<br>P · recolher excedentes<br>N · revelar<br>P · restaurar ações | Manter uma ocorrência operável de cada comando ao condensar. Restaurar a ordem ao expandir. |
| [B068 · Botão com ação alternativa](especificacoes/B054.md#b068)<br>Ação dividida | D · acionar principal<br>N · abrir alternativas<br>N · escolher<br>P · cancelar | A seta revela opções. Só o alvo principal repete a ação padrão. |

### Aplicar ou desfazer

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A002 · Escolha de ações em folha](especificacoes/A001.md#a002)<br>Folha de ações | N · mostrar opções<br>D · escolher<br>N · cancelar<br>X · devolver foco | Cancelar na superfície móvel retorna à seleção intacta e sem efeito de fundo. |
| [B001 · Grupo de ações](especificacoes/B001.md#b001)<br>Par de decisões | N · agrupar<br>N · percorrer<br>N · redistribuir ações | Agrupar desfazer e refazer na ordem lógica. Permitir quebra antes de ocultar. |
| [E001 · Botão de ação · ButtonX](especificacoes/E001.md#e001)<br>Ação de confirmação | D · ativar comando<br>N · enviar<br>N · restaurar<br>P · cancelar pressão<br>X · impedir repetição | Comando sem envio por padrão. Ativação por teclado durante espera não repete a solicitação. |
| [B007 · Cópia para área de transferência](especificacoes/B001.md#b007)<br>Cópia recusada | N · selecionar texto<br>X · copiar por comando<br>X · informar resultado<br>X · recuperar recusa | Em recusa manter nome e texto selecionável. Só comunicar êxito após a escrita confirmada. |
| [B008 · Download](especificacoes/B001.md#b008)<br>Arquivo identificado | N · identificar arquivo<br>P · iniciar transferência<br>N · acessar alternativa | Preservar link de acesso alternativo. Início de transferência não implica conclusão. |
| [B006 · Ação flutuante](especificacoes/B001.md#b006)<br>Nova nota flutuante | D · acionar principal<br>N · revelar alternativas<br>P · reposicionar | Ao abrir teclado virtual devolver a ação ao fluxo se ela atingir o último campo. |


## 03 · Resolver uma dúvida

Consulte as regras de acesso e cancele uma decisão dentro do painel, um nível de cada vez.

### Consultar a regra

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E033 · Seção recolhível](especificacoes/E032.md#e033)<br>Detalhe aberto | N · expandir<br>N · acessar conteúdo<br>N · recolher | Recolher pelo resumo sem fechar detalhes vizinhos. Manter a instrução principal visível. |
| [E034 · Dica curta](especificacoes/E032.md#e034)<br>Dica por foco | N · mostrar por foco<br>N · mostrar por ponteiro<br>X · dispensar | Mostrar a mesma explicação no ponteiro e no foco. Escape dispensa sem navegar. |
| [B064 · Ajuda sob demanda](especificacoes/B054.md#b064)<br>Ajuda com link | N · abrir ajuda<br>N · seguir link<br>N · dispensar<br>P · retomar edição | Seguir a orientação e voltar ao campo preservando rascunho. Não pôr links na dica curta. |
| [A010 · Prévia contextual](especificacoes/A001.md#a010)<br>Prévia de pessoa | P · abrir por foco<br>N · abrir por toque<br>P · inspecionar<br>P · dispensar | No toque separar inspecionar e abrir perfil. Fechar a prévia não navega. |
| [A011 · Visita guiada](especificacoes/A001.md#a011)<br>Segundo passo do guia | X · ancorar passo<br>D · avançar<br>D · pular<br>D · encerrar<br>P · retomar | Se o alvo faltar oferecer pular ou sair e devolver a posição anterior. |

### Ajustar o painel

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B012 · Painel lateral](especificacoes/B001.md#b012)<br>Lateral persistente | N · abrir painel<br>N · operar em modo persistente<br>X · dispensar transitório<br>X · retomar | Ao estreitar passar para transitório somente com saída e retorno definidos. Persistente não prende foco. |
| [A015 · Divisor ajustável](especificacoes/A001.md#a015)<br>Divisor com limite | X · ajustar por arraste<br>X · ajustar por teclas<br>P · limitar<br>X · restaurar | Limitar o arraste e as teclas ao espaço que conserva ambos os lados. Restaurar proporção anterior. |
| [A014 · Janela flutuante](especificacoes/A001.md#a014)<br>Janela recuperável | X · mover<br>P · redimensionar<br>X · recuperar painel | Ao reduzir a tela recuperar cabeçalho e saída sem descartar o tamanho preferido. |
| [B013 · Painel contextual](especificacoes/B001.md#b013)<br>Painel da origem | N · abrir junto à origem<br>N · acessar controles<br>N · fechar<br>P · retomar | Tab alcança as opções. Fechar devolve contexto sem confirmar a opção em foco. |
| [B014 · Painel suspenso](especificacoes/B001.md#b014)<br>Lista ancorada | N · revelar<br>P · ancorar<br>P · ajustar às bordas<br>N · recolher | Preferir o lado com espaço. Perto da borda ajustar posição sem mudar o papel para menu. |

### Confirmar ou sair

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A003 · Folha deslizante](especificacoes/A001.md#a003)<br>Folha com alça | X · expandir por gesto<br>N · expandir por comando<br>N · dispensar<br>P · retomar | Permitir expansão também pelo botão. Soltar a meio caminho mantém a última posição estável. |
| [E032 · Diálogo modal](especificacoes/E032.md#e032)<br>Diálogo de remoção | P · abrir<br>N · nomear<br>P · conter foco<br>P · dispensar<br>P · devolver foco | Entrada em Cancelar. Ao sair recuperar o acionador ou o próximo alvo lógico se ele desaparecer. |
| [B015 · Confirmação de decisão](especificacoes/B001.md#b015)<br>Decisão destrutiva | N · expor consequência<br>N · desistir<br>D · confirmar uma vez | Explicitar o objeto e o efeito. Duas confirmações rápidas nunca excluem o item seguinte. |
| [A065 · Limite de foco temporário](especificacoes/A053.md#a065)<br>Limite de foco interno | P · entrar em modal<br>P · limitar percurso<br>X · aninhar<br>P · sair<br>P · devolver foco | Do botão Remover entrar em Cancelar. Tab circula na modal. Escape volta à folha, depois à origem. |


## 04 · Corrigir o cadastro

Aplicar a [composição de editor, unidade e ajuda](CAMPOS-COMPOSTOS.md). O destino da ajuda de cálculo também aparece no percurso 03.

Preencha o cadastro, recupere o telefone inválido e preserve o texto ao tentar novamente.

### Identificar o contato

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E021 · Busca](especificacoes/E016.md#e021)<br>Busca com resultado | D · submeter busca<br>P · limpar<br>D · informar resultado<br>N · repetir | Consulta vazia limpa a lista quando solicitado. O último pedido prevalece sem retirar foco. |
| [A020 · Edição no local](especificacoes/A016.md#a020)<br>Nome em edição | D · iniciar edição<br>D · salvar<br>D · recusar<br>N · restaurar original | Separar o rascunho do nome aceito. Recusa mantém a edição recuperável e o original intacto. |
| [E018 · Grupo de campos](especificacoes/E016.md#e018)<br>Grupo de contato | N · ler legenda<br>N · desabilitar conjunto<br>X · reabilitar<br>N · conferir envio | A primeira legenda nomeia o grupo. Desabilitar preserva a exceção nativa da legenda e exclui os demais campos. |
| [E019 · Entrada de texto](especificacoes/E016.md#e019)<br>Nome preenchido | N · digitar<br>N · compor caracteres<br>N · selecionar<br>P · preencher automaticamente<br>N · enviar texto | Concluir a composição antes da validação. Preservar acentos, seleção e valor preenchido pelo navegador. |
| [E020 · Texto multilinha](especificacoes/E016.md#e020)<br>Notas em duas linhas | N · editar linhas<br>P · redimensionar<br>P · preservar seleção<br>N · enviar quebras | Guardar apenas quebras digitadas. Alterar largura não muda o conteúdo submetido. |

### Corrigir o segundo campo

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B025 · Telefone](especificacoes/B018.md#b025)<br>País e número local | N · escolher país<br>N · editar número<br>D · validar<br>D · serializar | A troca de país exige reconferência do prefixo. Não descartar zero significativo. |
| [E017 · Campo com rótulo e ajuda](especificacoes/E016.md#e017)<br>Erro junto ao telefone | N · nomear campo<br>N · consultar ajuda<br>D · associar erro<br>D · remover erro | Associar a instrução e o erro à segunda entrada. Ao corrigir retirar só o erro dessa instância. |
| [B026 · Entrada com máscara](especificacoes/B018.md#b026)<br>Máscara incompleta | X · aplicar máscara<br>N · colar<br>N · apagar segmento<br>X · enviar valor | Aceitar colagem e exclusão interna. Remover pontuação do envio apenas no perfil que declara o formato bruto. |
| [E023 · Entrada numérica](especificacoes/E016.md#e023)<br>Quantidade decimal | P · digitar decimal<br>N · ajustar passo<br>N · limitar<br>N · serializar | Passo de meia unidade a partir de zero. Fora da escala manter rascunho sem arredondamento tácito. |
| [B063 · Entrada com ações anexas](especificacoes/B054.md#b063)<br>Unidade e auxiliar | N · ler unidade<br>N · editar<br>D · acionar auxiliar<br>N · enviar campo | Ajuda sem envio. O sufixo em horas permanece fora do valor numérico. |

### Verificar e enviar

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E022 · Senha](especificacoes/E016.md#e022)<br>Senha encoberta | P · preencher senha<br>P · revelar<br>P · ocultar<br>N · enviar | Iniciar oculta. Encerrar revelação preserva valor e seleção sem anunciar o segredo. |
| [B027 · Código de verificação](especificacoes/B018.md#b027)<br>Código de seis dígitos | N · colar código<br>P · preencher automaticamente<br>N · corrigir dígito<br>D · confirmar | Colar inteiro preservando zero inicial. Corrigir um dígito sem confirmar automaticamente. |
| [E016 · Formulário](especificacoes/E016.md#e016)<br>Formulário em retomada | N · validar<br>P · localizar primeiro erro<br>N · corrigir<br>D · enviar<br>N · restaurar | Na recusa de rede preservar os dados recuperáveis, não reter segredos além da sessão e permitir novo envio único. |


## 05 · Filtrar participantes

Conferir a [seleção com ícones e qualificador](CAMPOS-COMPOSTOS.md). A escolha de lista fixa, a busca vinculada e a sugestão livre permanecem operações distintas.

Encontre participantes, ajuste os critérios e transfira só as escolhas confirmadas.

### Buscar e restringir

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E024 · Seleção fechada](especificacoes/E016.md#e024)<br>Grupo de opções | N · listar grupos<br>N · escolher<br>N · limpar<br>N · restaurar padrão | No reset recuperar a opção inicial. Distinguir item vazio permitido de opção desabilitada. |
| [E025 · Seleção com busca](especificacoes/E016.md#e025)<br>Busca vinculada | D · filtrar<br>P · percorrer resultados<br>N · confirmar<br>P · cancelar<br>X · descartar resposta antiga | “Ana” admite só chaves da coleção. Descartar chegada de “An” após confirmar Ana Lima. |
| [B021 · Sugestões de texto](especificacoes/B018.md#b021)<br>Sugestão livre | N · digitar<br>P · sugerir<br>P · aceitar sugestão<br>N · manter texto livre | Aceitar também texto sem correspondência. Nunca substituir o que foi digitado ao sair. |
| [B022 · Entrada de etiquetas](especificacoes/B018.md#b022)<br>Etiquetas editáveis | N · criar termo<br>N · editar<br>X · deduplicar<br>X · excluir | Recusar duplicata após normalização declarada mantendo a edição e os termos anteriores. |
| [B024 · Filtro por opções](especificacoes/B018.md#b024)<br>Dois filtros ativos | D · aplicar filtros<br>D · listar ativos<br>D · limpar um<br>N · limpar todos | Remover um critério preserva o outro. Limpar todos restaura a consulta de origem. |
| [A032 · Operador de condições](especificacoes/A016.md#a032)<br>Conjunção editável | D · combinar critérios<br>D · mudar conjunção<br>D · explicar efeito<br>D · remover condição | Trocar todas por qualquer altera a inclusão dos registros, sem apagar condições ou inverter operadores. |

### Escolher o grupo

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E026 · Caixa de seleção](especificacoes/E016.md#e026)<br>Agregado misto | N · marcar<br>N · desmarcar<br>X · apresentar misto<br>N · serializar | Exibir parcial quando apenas parte dos filhos elegíveis estiver marcada. O traço não envia valor autônomo. |
| [E027 · Escolha exclusiva](especificacoes/E016.md#e027)<br>Escolha exclusiva | N · percorrer por setas<br>N · escolher<br>N · enviar<br>N · restaurar | Setas mudam uma opção no grupo local. Mesmo nome em outro formulário não interfere. |
| [E028 · Interruptor](especificacoes/E016.md#e028)<br>Preferência ativa | N · solicitar troca<br>D · confirmar preferência<br>X · reverter recusa | Solicitar efeito imediato uma vez. Se recusado restaurar a marca anterior e informar a recusa. |
| [B019 · Seleção múltipla em grupo](especificacoes/B018.md#b019)<br>Limite de três | N · marcar várias<br>X · limitar<br>X · contar<br>N · desmarcar | Ao atingir três, impedir apenas a quarta inclusão. Remoção continua acessível. |
| [B065 · Escolha por cartões](especificacoes/B054.md#b065)<br>Cartão selecionado | N · ler descrição<br>N · escolher cartão<br>N · alterar escolha<br>N · enviar | A descrição complementa o rótulo. Tocar no cartão não duplica a alteração da caixa. |
| [A017 · Seleção hierárquica](especificacoes/A016.md#a017)<br>Ramo parcialmente escolhido | N · expandir caminho<br>N · escolher nós<br>X · aplicar regra de descendência<br>D · revisar | Propagar só aos descendentes elegíveis no perfil em cascata. Distinguir nó não carregado. |

### Revisar e transferir

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A016 · Escolha em cascata](especificacoes/A016.md#a016)<br>Dois níveis dependentes | N · escolher ancestral<br>D · restringir lista<br>D · rever descendentes<br>D · confirmar | Ao mudar região invalidar somente a cidade incompatível. Manter outras escolhas. |
| [A029 · Seletor por colunas móveis](especificacoes/A016.md#a029)<br>Colunas sincronizadas | N · percorrer coluna<br>D · sincronizar dependências<br>D · confirmar conjunto<br>N · cancelar | Confirmar o par somente quando ambas as colunas pararem em valores compatíveis. |
| [B018 · Lista de seleção](especificacoes/B018.md#b018)<br>Lista visível | N · percorrer opções<br>N · selecionar<br>N · desfazer<br>N · enviar | Permitir explorar por foco sem alterar confirmação no perfil manual. Voltar à escolha anterior ao cancelar. |
| [B020 · Seleção múltipla compacta](especificacoes/B018.md#b020)<br>Seleção resumida | N · abrir lista<br>N · selecionar vários<br>N · revisar<br>N · remover um<br>D · confirmar<br>D · filtrar<br>X · selecionar todos<br>D · localizar excedentes | Exibir excedente e permitir revisão completa. Filtrar não desmarca os ausentes. |
| [B023 · Etiqueta](especificacoes/B018.md#b023)<br>Termo removível | N · ler termo<br>N · identificar vínculo<br>D · remover quando permitido | Nomear a remoção pelo termo e pelo grupo, inclusive com duas etiquetas iguais. |
| [A018 · Transferência entre listas](especificacoes/A016.md#a018)<br>Duas listas | N · selecionar subconjunto<br>D · transferir<br>D · devolver<br>D · restaurar ordem | Transferir chaves autorizadas em ordem de origem. Devolver restaura posição relativa e mantém bloqueados. |


## 06 · Agendar uma sessão

Atravesse a virada do ano, resolva a sobreposição e volte ao rascunho sem perder o dia civil.

### Escolher as datas

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B016 · Indicador de etapas](especificacoes/B001.md#b016)<br>Segunda etapa | N · ler posição<br>N · distinguir conclusão<br>N · indicar bloqueio<br>D · rever etapa disponível | Separar concluída, atual e bloqueada. Voltar à anterior não declara validação. |
| [E029 · Data digitada](especificacoes/E016.md#e029)<br>Data segmentada | P · digitar segmentos<br>N · validar calendário<br>N · serializar dia civil | O dia 31 deve ser válido no mês indicado. Enviar data civil sem conversão para UTC. |
| [E030 · Escolha de data](especificacoes/E016.md#e030)<br>Calendário aberto | P · abrir calendário<br>P · mudar mês<br>N · respeitar limites<br>P · confirmar<br>P · cancelar | No limite do ano mudar mês explicitamente. Cancelar a prévia deixa o dia confirmado intacto. |
| [B029 · Calendário em linha](especificacoes/B018.md#b029)<br>Semana na virada | N · percorrer dias<br>D · trocar mês<br>N · identificar hoje<br>N · escolher dia permitido | Percorrer a mudança de mês por teclado. Distinguir hoje de selecionado e impedir dia bloqueado. |
| [B030 · Intervalo de datas](especificacoes/B018.md#b030)<br>Intervalo entre anos | N · escolher início<br>N · escolher fim<br>D · validar intervalo<br>N · cancelar | Início em dezembro e fim em janeiro. Fim anterior é erro, sem troca silenciosa dos extremos. |

### Conferir a hora

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B028 · Hora](especificacoes/B018.md#b028)<br>Hora local | N · editar hora<br>P · mudar convenção<br>N · validar intervalo<br>N · serializar | Distinguir 00 e 12. A mudança de convenção não introduz conversão de fuso. |
| [A030 · Data e hora combinadas](especificacoes/A016.md#a030)<br>Hora com fuso | N · escolher dia<br>N · editar hora<br>N · escolher fuso<br>D · resolver ambiguidade | Em zona com hora repetida pedir o deslocamento explícito. Rejeitar instante inexistente. |
| [A031 · Agenda](especificacoes/A016.md#a031)<br>Sessões simultâneas | N · percorrer agenda<br>N · distinguir sobreposição<br>D · mudar visão<br>D · alterar compromisso | Exibir os dois títulos mesmo na interseção. Visão cronológica oferece a mesma edição. |
| [A012 · Assistente de etapas](especificacoes/A001.md#a012)<br>Retorno ao rascunho | D · validar etapa<br>D · avançar<br>D · voltar<br>D · retomar<br>D · concluir | Bloquear avanço enquanto houver conflito. Voltar conserva dados válidos e não confirma. |

### Rever o convite

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B017 · Linha do tempo](especificacoes/B001.md#b017)<br>Histórico cronológico | D · ordenar eventos<br>N · ler datas<br>N · mudar orientação | Ordenar pelo instante declarado. Em empate conservar a ordem de origem em ambas as orientações. |
| [B054 · Data e hora locais](especificacoes/B054.md#b054)<br>Instante absoluto | N · ler instante<br>D · converter fuso<br>N · recuperar original | Mostrar a zona junto ao horário. Recuperar o mesmo instante ainda que mude a data local. |
| [B055 · Tempo relativo](especificacoes/B054.md#b055)<br>Tempo relativo | D · calcular tempo relativo<br>X · atualizar<br>N · consultar absoluto | Definir o instante de comparação e manter o absoluto disponível se o relógio parar. |
| [B058 · Contagem temporal](especificacoes/B054.md#b058)<br>Contagem regressiva | D · calcular intervalo<br>X · atualizar<br>X · sinalizar término | Anunciar o encerramento uma vez. Após suspensão recalcular a diferença pela referência. |


## 07 · Ajustar uma ilustração

Defina os limites, escolha o tom e reveja o traço sem depender de arraste ou da percepção de cor.

### Definir limites

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B031 · Controle deslizante](especificacoes/B018.md#b031)<br>Escala discreta | N · arrastar<br>N · ajustar por tecla<br>N · aplicar passo<br>P · informar valor | Usar passo de cinco pontos de 0 a 100. Uma tecla no limite não ultrapassa o máximo. |
| [B032 · Intervalo numérico](especificacoes/B018.md#b032)<br>Alças próximas | N · mover mínimo<br>N · mover máximo<br>N · identificar alça<br>D · validar distância | Identificar mínimo e máximo individualmente. Aproximar sem trocar identidade ou juntar os dois focos. |
| [B033 · Avaliação](especificacoes/B018.md#b033)<br>Quatro de cinco | N · ler escala<br>N · pontuar<br>N · limpar<br>N · consultar sem editar | Uma opção vazia explícita limpa a avaliação. Distinguir ausência de nota zero. |

### Escolher a cor

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B034 · Seleção de cor](especificacoes/B018.md#b034)<br>Código e amostra | N · editar código<br>P · usar painel<br>P · ajustar transparência<br>D · validar formato | Validar o formato antes de aplicar. Se o formato não admitir alfa, oferecer outro em vez de descartá-lo. |
| [B035 · Amostras de cor](especificacoes/B018.md#b035)<br>Paleta discreta | N · comparar amostras<br>N · escolher pelo nome<br>N · conferir código | Identificar valor por nome além da amostra. Conservar escolha em cores forçadas. |
| [A026 · Área de cor bidimensional](especificacoes/A016.md#a026)<br>Mapa de dois canais | X · ajustar primeiro canal<br>X · ajustar segundo canal<br>N · digitar valores<br>D · confirmar | Nos campos equivalentes editar um eixo sem recalcular o outro. Cancelar restaura os dois valores. |
| [A027 · Ajuste de canal de cor](especificacoes/A016.md#a027)<br>Canal independente | N · editar canal<br>N · limitar valor<br>N · conservar demais canais | Ajustar azul entre 0 e 255. Manter vermelho, verde e alfa anteriores. |

### Rever o desenho

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A028 · Disco cromático](especificacoes/A016.md#a028)<br>Disco de matiz | X · percorrer matiz<br>N · escolher por teclado<br>N · consultar valor | Aceitar entrada angular sem ponteiro. Cruzar a origem não altera saturação. |
| [A025 · Seletor angular](especificacoes/A016.md#a025)<br>Direção a 45 graus | N · ajustar ângulo<br>P · cruzar origem<br>N · informar sentido | Definir zero no topo e sentido horário para o estudo. Anunciar a unidade inclusive na passagem por zero. |
| [A024 · Coleta de traço](especificacoes/A016.md#a024)<br>Traço com alternativa | X · traçar<br>X · corrigir<br>X · limpar<br>D · usar alternativa | Interrupção não confirma. Desfazer só o último gesto e oferecer alternativa textual quando aceita pelo titular. |


## 08 · Anexar uma fotografia

Recuse a câmera, selecione um arquivo local e repita apenas o envio que falhou.

### Escolher a origem

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A041 · Captura de foto](especificacoes/A040.md#a041)<br>Câmera recusada | P · pedir acesso<br>P · capturar<br>X · revisar<br>P · encerrar câmera<br>N · escolher arquivo | Encerrar qualquer fluxo aberto. Oferecer arquivo local e não confirmar foto sem revisão. |
| [B036 · Área de recebimento](especificacoes/B018.md#b036)<br>Área de recebimento | P · receber por arraste<br>N · escolher por controle<br>D · validar<br>N · recusar | Seleção por botão e arraste compartilham restrições. Listar o motivo de cada rejeição. |
| [E031 · Anexo local](especificacoes/E016.md#e031)<br>Arquivo local | N · escolher<br>N · substituir<br>P · cancelar<br>D · verificar restrição<br>D · enviar anexo | Após cancelar substituição indicar a seleção efetiva. Envio depende de confirmação explícita. |
| [B057 · Tamanho de arquivo](especificacoes/B054.md#b057)<br>Tamanho exato | D · escolher base<br>D · dimensionar unidade<br>N · consultar bytes | Informar base binária e bytes. A restrição usa bytes inteiros antes do arredondamento. |

### Preservar o original

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A040 · Prévia de arquivo](especificacoes/A040.md#a040)<br>Prévia da imagem | P · abrir prévia<br>D · verificar formato<br>N · acessar alternativa<br>N · voltar à fila | Aceitar apenas mídia permitida. Se a prévia falhar voltar ao mesmo arquivo da fila. |
| [A042 · Recorte de imagem](especificacoes/A040.md#a042)<br>Recorte quadrado | X · delimitar área<br>D · ajustar<br>D · rever<br>N · desfazer | Limitar o recorte à área original. Ao cancelar abandonar só a transformação pendente. |
| [A043 · Comparação de imagens](especificacoes/A040.md#a043)<br>Comparação lado a lado | X · mover divisor<br>N · identificar lados<br>N · ler cada figura | Em um extremo preservar acesso independente à imagem coberta e aos seus dados. |

### Repetir a falha

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A052 · Marca de identificação](especificacoes/A040.md#a052)<br>Marca de prévia | N · identificar prévia<br>N · ler conteúdo<br>N · selecionar texto<br>N · operar documento | Identificação não intercepta ponteiro ou cópia. O original não recebe marca permanente. |
| [B037 · Envio de arquivos](especificacoes/B018.md#b037)<br>Fila com falha parcial | D · enfileirar<br>X · acompanhar arquivo<br>X · cancelar um<br>D · repetir falha<br>D · concluir | Repetir só o item que falhou, sem reenviar o já confirmado. Separar rejeição local de falha de rede. |
| [B059 · Código QR](especificacoes/B054.md#b059)<br>Destino alternativo | N · mostrar código<br>N · ler destino<br>N · abrir alternativa | Vincular o mesmo endereço visível ao símbolo. Sem imagem manter o destino por texto. |


## 09 · Revisar registros

Abra a linha 42, altere a ordem e restaure a posição mesmo quando o registro sair da janela.

### Localizar a linha

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B043 · Árvore navegável](especificacoes/B038.md#b043)<br>Ramo de projetos | N · expandir ramo<br>P · navegar por nível<br>N · selecionar<br>P · recolher | Ao fechar o pai transferir foco do filho ao pai e preservar seleção identificada pela chave. |
| [E015 · Tabela de leitura](especificacoes/E001.md#e015)<br>Tabela de leitura | N · relacionar cabeçalhos<br>D · ordenar<br>N · indicar ordem<br>P · ler em região estreita | Ordenar pela coluna mantendo cabeçalho e linha associados. Edição requer entrada separada. |
| [B041 · Lista de registros](especificacoes/B038.md#b041)<br>Registro com ação | N · localizar registro<br>D · ordenar<br>D · executar ação da linha | Dois nomes iguais mantêm chaves diferentes. Abrir o detalhe pela chave 42. |
| [B042 · Pares de termo e valor](especificacoes/B038.md#b042)<br>Termos do registro | N · ler termo<br>N · localizar descrição<br>N · acomodar valor longo | Conservar nome e valor no mesmo grupo ao quebrar uma descrição longa. |

### Editar e voltar

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A033 · Grade interativa](especificacoes/A033.md#a033)<br>Célula em edição | X · navegar por célula<br>D · ordenar<br>D · filtrar<br>N · selecionar<br>X · editar<br>X · cancelar<br>D · confirmar | Ordenar e cancelar sem aplicar ao vizinho. Retornar à mesma chave e coluna, inclusive após filtro. |
| [A035 · Coleção virtualizada](especificacoes/A033.md#a035)<br>Janela de 20 linhas | X · mudar janela<br>N · informar total<br>X · preservar identidade<br>X · recuperar posição<br>N · paginar | Manter âncora pela chave e deslocamento. Se o total for desconhecido não inventar a última posição. |
| [A034 · Coleção com navegação em grade](especificacoes/A033.md#a034)<br>Grade de itens | P · percorrer itens<br>P · entrar em ação interna<br>N · selecionar<br>N · retornar | Distinguir abrir ação interna de escolher cartão. Retornar ao item ativo ao sair da ação. |

### Atualizar a coleção

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A036 · Carregamento incremental](especificacoes/A033.md#a036)<br>Continuação manual | D · solicitar trecho<br>D · anexar uma vez<br>D · repetir falha<br>N · avançar manualmente | Duas solicitações do mesmo trecho não duplicam linhas. Em falha manter o cursor de retomada. |
| [A037 · Atualização por gesto](especificacoes/A033.md#a037)<br>Atualização explícita | X · atualizar por gesto<br>D · atualizar por comando<br>P · preservar posição | Comando disponível sem gesto. Descartar retorno antigo e ancorar a posição pelo registro válido. |
| [A038 · Reordenação de itens](especificacoes/A033.md#a038)<br>Reordenação com destino | D · mover por gesto<br>X · mover por teclado<br>D · cancelar<br>D · anunciar posição | Oferecer botões além do gesto e do teclado composto. Cancelar restaura ordem e foco. |
| [A039 · Ações por deslizamento](especificacoes/A033.md#a039)<br>Ação de linha revelada | X · revelar por gesto<br>N · revelar por comando<br>D · executar<br>N · fechar | Deslizar apenas revela o comando. Executar exige nova intenção sobre o registro identificado. |


## 10 · Preparar uma publicação

Revise a matéria, corrija os dados e confira a leitura quando a mídia remota não responder.

### Editar a matéria

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A022 · Editor de texto rico](especificacoes/A016.md#a022)<br>Editor com seleção | N · selecionar<br>P · formatar<br>P · desfazer<br>P · refazer<br>D · exportar semântica | Aplicar estilo à seleção. Após desfazer e refazer conservar estrutura de título, texto e histórico. |
| [B052 · Marcação de resultados](especificacoes/B038.md#b052)<br>Termo destacado | N · localizar ocorrência<br>N · ler contagem<br>N · copiar texto original | Preservar o texto original na cópia. A contagem refere-se ao termo, sem repetir anúncio por realce. |
| [A021 · Editor de dados estruturados](especificacoes/A016.md#a021)<br>Estrutura inválida | N · editar estrutura<br>D · localizar erro<br>N · corrigir<br>D · revalidar | Marcar linha e coluna da falha. Não apagar o rascunho nem publicar enquanto o erro persistir. |
| [B050 · Trecho de código](especificacoes/B038.md#b050)<br>Código selecionável | N · ler código<br>N · preservar espaços<br>N · selecionar<br>P · copiar texto limpo | Conservar recuos e quebras. Não enviar números de linha para a área de transferência. |
| [A023 · Leitor de Markdown](especificacoes/A016.md#a023)<br>Prévia de marcação | N · ler títulos<br>N · seguir links permitidos<br>N · ler código<br>D · restringir marcação | Em documento já convertido expor títulos e links válidos. Marcação rejeitada permanece texto inerte. |

### Compor a página

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B070 · Destaque editorial](especificacoes/B054.md#b070)<br>Chamada com destino | N · ler chamada<br>N · acessar mídia<br>N · seguir ação | Em coluna estreita conservar o título e a chamada antes do destino. |
| [E010 · Imagem responsiva](especificacoes/E001.md#e010)<br>Capa proporcional | N · escolher fonte<br>N · reservar proporção<br>N · fornecer alternativa | Na falha manter o espaço e a alternativa. Seleção da fonte não muda a descrição. |
| [B048 · Figura com legenda](especificacoes/B038.md#b048)<br>Legenda e crédito | N · ler descrição<br>N · vincular legenda<br>N · consultar fonte | Crédito acompanha a figura e não duplica sua descrição quando a imagem falha. |
| [B049 · Citação](especificacoes/B038.md#b049)<br>Trecho atribuído | N · ler trecho<br>N · reconhecer idioma<br>N · identificar autoria | Identificar a fonte fora do texto citado e conservar o idioma original. |
| [B053 · Expansão de texto longo](especificacoes/B038.md#b053)<br>Texto expandido | N · expandir<br>N · ler trecho final<br>N · recolher<br>P · recuperar posição | Ao recolher transferir foco oculto ao resumo e manter referência do ponto de leitura. |

### Revisar a entrega

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E013 · Cartão de conteúdo](especificacoes/E001.md#e013)<br>Cartão de matéria | N · ler título<br>N · seguir destino<br>D · executar ação secundária | A ação Salvar é irmã do destino e não abre a matéria. |
| [A051 · Mural de alturas variáveis](especificacoes/A040.md#a051)<br>Mural em duas colunas | P · distribuir cartões<br>P · recalcular alturas<br>N · percorrer em ordem | Respeitar ordem de origem mesmo quando outra ordem preencheria melhor a coluna. |
| [A050 · Conteúdo remoto incorporado](especificacoes/A040.md#a050)<br>Conteúdo remoto ausente | D · solicitar origem permitida<br>X · substituir<br>X · recuperar falha<br>X · descartar | Preservar referência autorizada. Resposta após saída não substitui a página seguinte. |
| [A059 · Faixa de conteúdo em movimento](especificacoes/A053.md#a059)<br>Faixa parada | N · percorrer<br>P · pausar<br>N · revelar fluxo estático | Sem movimento exibir toda a faixa na ordem. Pausa manual prevalece na retomada. |
| [A061 · Moldura de demonstração](especificacoes/A053.md#a061)<br>Exemplo identificado | N · explicar cenário<br>N · identificar ilustração<br>N · abrir exemplo real | Separar a figura do único destino real. Ilustração não apresenta foco simulando comando disponível. |
| [A063 · Seleção de conteúdo alternativo](especificacoes/A053.md#a063)<br>Alternativa local | D · selecionar opção válida<br>N · manter leitura<br>N · recuperar alternativa | Fixar a escolha inicial durante leitura. Se o remoto voltar não trocar o texto já em uso. |


## 11 · Reproduzir uma sessão

Abra a segunda imagem, consulte a legenda e volte à mesma miniatura depois da reprodução.

### Escolher a cena

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B045 · Carrossel](especificacoes/B038.md#b045)<br>Segundo slide | N · avançar<br>N · recuar<br>N · escolher item<br>P · pausar rotação<br>X · retomar | Sem gesto, avançar pelas âncoras. Pausa explícita impede retomada automática ao sair. |
| [B047 · Galeria](especificacoes/B038.md#b047)<br>Miniatura selecionada | N · percorrer miniaturas<br>N · selecionar<br>N · identificar legenda<br>N · abrir mídia | Manter identidade por chave. Troca de conteúdo atrasada não muda a legenda de outra imagem. |
| [B073 · Quadro proporcional](especificacoes/B054.md#b073)<br>Quadro de vídeo | N · reservar proporção<br>N · ajustar ao recipiente<br>N · substituir mídia ausente | Reservar proporção 16 por 9 antes de carregar. Ao reduzir largura conservar o quadro inteiro. |

### Inspecionar a mídia

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B046 · Visualizador de mídia](especificacoes/B038.md#b046)<br>Ampliação com legenda | N · ampliar<br>N · consultar legenda<br>N · navegar<br>P · fechar<br>P · voltar à origem | Ao fechar voltar à miniatura correspondente. Se removida escolher a próxima válida. |
| [A047 · Quadro incorporado com zoom](especificacoes/A040.md#a047)<br>Superfície ampliada | N · entrar na superfície<br>P · ampliar<br>P · reduzir<br>P · sair por teclado | Oferecer saída de teclado e destino direto. Se a origem não permitir interação, manter o acesso externo. |
| [A048 · Paleta derivada de mídia](especificacoes/A040.md#a048)<br>Paleta de reserva | X · analisar mídia<br>X · sugerir paleta<br>X · verificar contraste<br>N · aplicar reserva | Imagem ausente não altera o tema. Cor sugerida só entra após conferir contraste dos pares. |

### Controlar a sessão

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A045 · Reprodutor de vídeo](especificacoes/A040.md#a045)<br>Vídeo pausado | N · reproduzir<br>N · pausar<br>P · buscar posição<br>P · escolher legenda<br>N · ler transcrição<br>P · retomar | Troca de legenda preserva a posição. Na perda da fonte manter transcrição e indicação de tempo. |
| [A046 · Fila de reprodução](especificacoes/A040.md#a046)<br>Fila de sessões | N · escolher item<br>N · avançar<br>N · voltar<br>X · preservar estado de reprodução | Mudar item com o anterior pausado não inicia reprodução sem intenção. |
| [A044 · Imagem animada controlável](especificacoes/A040.md#a044)<br>Imagem em pausa | P · reproduzir<br>P · pausar<br>N · exibir alternativa estática<br>P · retomar<br>P · reiniciar<br>P · repetir | Movimento reduzido começa no quadro estático. Distinguir retomar de reiniciar. |


## 12 · Conversar com a equipe

Localize um participante fora da lista curta e preserve a leitura ao receber uma mensagem.

### Localizar alguém

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E011 · Avatar](especificacoes/E001.md#e011)<br>Iniciais em reserva | N · mostrar identidade<br>P · substituir foto<br>N · resolver nome | Sem fotografia manter o nome. Iniciais não formam um segundo nome acessível. |
| [B062 · Identidade de pessoa](especificacoes/B054.md#b062)<br>Pessoa e função | N · identificar pessoa<br>N · distinguir papel<br>N · comunicar presença | Diferenciar homônimos por função e nome completo, incluindo no seletor. |
| [B067 · Participantes](especificacoes/B054.md#b067)<br>Lista com excedentes | D · contar pessoas<br>N · identificar visíveis<br>N · abrir excedentes<br>N · fechar | A contagem inclui os ocultos. A lista completa preserva a mesma sequência e permite retorno. |

### Preparar a mensagem

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B038 · Indicador de estado](especificacoes/B038.md#b038)<br>Presença textual | N · identificar entidade<br>N · ler estado<br>D · atualizar indicação | Exibir a palavra junto ao sinal. Sem confirmação recente distinguir desconhecido de ausente. |
| [A019 · Menções](especificacoes/A016.md#a019)<br>Menção vinculada | D · buscar referência<br>X · vincular identidade<br>X · desfazer<br>N · manter texto | Associar pela chave e manter o texto original ao desfazer a menção. |
| [A049 · Conversa](especificacoes/A040.md#a049)<br>Histórico em leitura | N · ler histórico<br>D · enviar<br>N · identificar autoria<br>D · sinalizar novas mensagens | Chegada de nova mensagem não desloca o leitor. Oferecer destino para as novas. |

### Consultar o histórico

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E037 · Selo ou contagem](especificacoes/E032.md#e037)<br>Quantidade pendente | N · associar valor<br>D · atualizar contagem<br>D · informar excedente | O limite visual do selo não muda o total lido. Zero e quantidade desconhecida são distintos. |
| [A013 · Central de notificações](especificacoes/A001.md#a013)<br>Central com filtro | N · ler histórico<br>D · filtrar<br>D · marcar leitura<br>D · recuperar pendentes | Marcar lidas apenas as visíveis no filtro. Preservar as demais ao recarregar. |
| [A064 · Insígnia de conquista](especificacoes/A053.md#a064)<br>Etapa em progresso | N · identificar categoria<br>N · consultar critério<br>N · distinguir estágio<br>N · informar obtenção | Exibir critério, estágio e quanto falta. Sem confirmação não anunciar conquista obtida. |


## 13 · Comparar resultados

Confira a tendência, diferencie zero de ausência e consulte os números exatos de cada série.

### Ler o indicador

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B040 · Indicador numérico](especificacoes/B038.md#b040)<br>Volume semanal | N · ler número<br>N · conferir unidade<br>N · comparar período | Nomear a unidade e o período comparável. Sinal negativo indica queda, sem juízo de qualidade. |
| [B056 · Número localizado](especificacoes/B054.md#b056)<br>Saldo negativo | D · formatar sinal<br>D · aplicar moeda<br>D · agrupar dígitos<br>D · arredondar | Usar moeda BRL e convenção pt-BR. Arredondar só na apresentação e manter o sinal. |
| [A060 · Transição numérica](especificacoes/A053.md#a060)<br>Mudança concluída | X · sinalizar mudança<br>X · atualizar número<br>N · expor valor final | Na atualização rápida anunciar o último valor. Com movimento reduzido apresentar diretamente o final. |

### Examinar a variação

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B039 · Medidor de nível](especificacoes/B038.md#b039)<br>Medição com meta | N · ler escala<br>N · identificar faixa desejável<br>N · comparar valor | Declarar faixa desejável e valor presente. Não anunciar medição como tempo restante. |
| [A054 · Minigráfico de tendência](especificacoes/A053.md#a054)<br>Tendência semanal | N · ler tendência<br>N · consultar intervalo<br>N · identificar extremos | Oferecer direção e extremos também por escrito. Uma amostra isolada não define tendência. |

### Consultar os dados

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A053 · Visualização de dados](especificacoes/A053.md#a053)<br>Barras e tabela | N · comparar séries<br>N · identificar unidade<br>N · distinguir ausências<br>N · consultar tabela | Indicar unidade, séries, lacunas e zero no mesmo conjunto. A tabela contém os valores sem depender da cor. |
| [A055 · Mapa de atividade por data](especificacoes/A053.md#a055)<br>Mapa semanal | N · localizar dia<br>N · comparar intensidade<br>N · consultar valor<br>N · ler tabela | Separar dia sem medição de zero e oferecer valor exato para cada data. |


## 14 · Recuperar uma operação

Acompanhe três tarefas, cancele uma e retome só a falha sem perder o que já foi salvo.

### Aguardar o conteúdo

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [A058 · Progresso de navegação](especificacoes/A053.md#a058)<br>Mudança de destino | N · iniciar navegação<br>N · indicar destino<br>P · cancelar<br>X · concluir | Uma navegação substituída não conclui a atual. Indicar o título do destino ativo. |
| [E038 · Espera indeterminada](especificacoes/E032.md#e038)<br>Espera sem total | N · indicar espera<br>D · concluir<br>N · interromper<br>D · sinalizar falha | Não calcular percentual. Parar indicador ao receber sucesso, erro ou cancelamento. |
| [E040 · Reserva de carregamento](especificacoes/E032.md#e040)<br>Reserva de lista | N · reservar espaço<br>D · substituir conteúdo<br>D · apresentar falha | Após falha substituir o espaço pela saída de recuperação. Não tabular nos blocos ilustrativos. |
| [B061 · Faixa de aviso](especificacoes/B054.md#b061)<br>Aviso de conexão | N · exibir comunicado<br>N · acessar ação<br>P · liberar leitura | Enquanto persistir a condição manter a explicação acessível sem cobrir o foco. |

### Isolar a falha

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [E039 · Progresso de tarefa](especificacoes/E032.md#e039)<br>Progresso determinado | N · iniciar sem total<br>D · calcular progresso<br>X · mudar etapa<br>D · encerrar | Contar resultados confirmados sobre o total lógico. Repetição não aumenta o total. |
| [A056 · Progresso de tarefas paralelas](especificacoes/A053.md#a056)<br>Fila com três estados | D · acompanhar tarefa<br>D · calcular total<br>D · identificar falha parcial<br>D · retomar<br>D · cancelar uma tarefa<br>D · ponderar progresso | Separar conclusão, cancelamento e recusa. Usar pesos somente se definidos antes do início. |
| [A057 · Espera sobre região](especificacoes/A053.md#a057)<br>Região indisponível | D · suspender operação<br>N · informar espera<br>N · permitir saída<br>X · devolver foco | Restringir só o item em processamento. Cancelar continua acessível e devolve o foco à origem. |
| [E035 · Aviso em contexto](especificacoes/E032.md#e035)<br>Falha recuperável | N · ler condição<br>N · localizar correção<br>D · retomar | Associar a saída ao item recusado. Ao repetir não limpar os avisos de outros itens. |

### Retomar sem duplicar

| Ficha e variante representativa | Operação e rota | Decisão e razão para exercitar esta variante |
|---|---|---|
| [B060 · Resultado de operação](especificacoes/B054.md#b060)<br>Resultado parcial | N · resumir resultado<br>N · separar falhas<br>D · retomar pendências | Não apresentar conclusão global com tarefa cancelada. Oferecer retomada apenas do item recusado. |
| [E036 · Notificação transitória](especificacoes/E032.md#e036)<br>Notificação com ação | X · anunciar resultado<br>X · pausar prazo<br>X · dispensar<br>N · reencontrar informação<br>X · enfileirar<br>X · retomar prazo<br>X · substituir espera | Manter histórico consultável e suspender prazo na interação. Resultado substitui a espera uma única vez. |
| [A062 · Anúncio de mudanças](especificacoes/A053.md#a062)<br>Anúncio de retomada | X · priorizar anúncio<br>X · deduplicar<br>X · comunicar atualização<br>N · manter foco | Do resultado do segundo item anunciar “Imagem salva” uma vez. Foco continua no comando de retomada. |
| [E041 · Estado vazio](especificacoes/E032.md#e041)<br>Filtro sem resultados | N · identificar primeiro uso<br>N · distinguir filtro vazio<br>D · iniciar<br>N · limpar filtros | Após recuperar a conexão, lista filtrada vazia permite limpar filtro. Nunca usar vazio para encobrir falha. |
