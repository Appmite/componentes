# Variáveis CSS por componente

Anexo de [C1.1](RCF.md) e [Personalização](PERSONALIZACAO.md). Usar os nomes, tipos, valores de Linha e Acervo, modos, reservas e escopos do [registro transversal](https://github.com/Appmite/RCF-transversal/blob/dev/VARIAVEIS.md). A matriz vincula as propriedades às partes e aos estados da ficha indicada. É planejamento. A lista de pontos entregues depende da prova por versão e formato.

## Como obter o nome e o alcance

1. Identificar a parte na ficha vinculada e seu nível mínimo. As letras na coluna simples remetem aos conjuntos de **sufixos** abaixo. Cada palavra nas colunas avançado e pleno já é o sufixo exato. Antepor `--am1-` uma vez. Por exemplo, `control-edge` identifica `--am1-control-edge`. As letras dos conjuntos valem só nesta tabela. Não são os comportamentos de [reuso](MATRIZ-REUSO.md).
2. Considerar a união de **candidatos** por ID, inclusive variantes opcionais, sem somar indiscriminadamente as fichas filhas. Consumir apenas a interseção entre papel da chave, parte liberada e estado real. A presença de uma letra não cria propriedade nova em uma peça sem aquela função. Quando não houver parte autorizada, não emitir a leitura. A palavra da ficha que designa uma cor remete à função de cor, não ao tamanho homônimo. Exemplo, a cor da borda é `border` e sua espessura pode ser `control-edge`.
3. Todo item com T pode herdar a leitura comum `font size weight leading` onde houver texto. Um título local só acrescenta `heading-font`, `title` ou `strong` quando a linha indicar a função correspondente. Quando a ficha só autoriza peso ou tamanho, herdar os demais sem abrir ajuste local adicional. Onde houver F aplicar também `focus-width focus-offset` ao controle focável. Se o foco, o texto ou a ação pertencer exclusivamente a um filho, usar a linha desse filho. Uma camada visual auxiliar não vira ponto de foco.
4. As referências de família `control-edge` e `panel-edge` consultam `edge` na ausência de valor específico. Em A033, `grid-width` consulta `divider`. Não definir a referência intermediária em todas as instâncias. Distância entre itens usa `gap`, interna usa `pad`, entre grupos ou faixas usa `stack`, ao nível hierárquico usa `indent`, à âncora usa `offset`. Uma parte só lê as dimensões previstas. Nas duas bases, a largura útil disponível e a configuração funcional sempre restringem a preferência do tema.
5. Pleno herda avançado e simples. `region-weight` afeta só partilha interna nas áreas autorizadas. Onde houver `region-min` pode também condicionar a acomodação das regiões ao espaço disponível. A posição exata e as regras responsivas devem seguir a coluna Pleno da ficha. Não supor que qualquer grupo pode mudar de eixo. O traço na coluna mantém as permissões do nível anterior. Três traços protegem uma função sem ajuste direto.

## Papéis de cor

| Conjunto | Sufixos literais | Quando consultar |
|---|---|---|
| T | `page surface ink muted` | Plano local e fundo adjacente, primeiro e segundo planos de leitura ou tinta herdada |
| U | `subtle line hairline` | Relevo sutil, divisões essenciais e decorativas |
| A | `action on-action hover press` | Comando sólido, marca ativa ou acento. Conteúdo e variações de interação somente se aplicáveis |
| L | `link visited` | Link e visita nativa |
| S | `selected on-selected` | Seleção persistente, realce e seleção de texto |
| B | `border` | Contorno de controle, moldura ou aro |
| I | `invalid` | Erro do valor, nunca simples operação pendente |
| J | `inverse on-inverse` | Dica e texto invertido |
| D | `disabled on-disabled` | Indisponibilidade configurada |
| F | `focus` | Foco visível do elemento que o detém |
| P | `raised shadow` | Superfície elevada ou sombra |
| V | `scrim` | Fundo de proteção, inclusive recorte sem efeito nos pixels exportados |
| N | `neutral info success warning danger on-status` | Intenção do aviso, resultado ou operação. Escolher apenas as intenções admitidas |
| R | `track handle action border` | Pista, pega, trecho preenchido e limite de indicador, nunca o valor de um canal de cor |
| M | `media on-media` | Texto sobre mídia com anteparo sólido |
| G | `series-1 series-2 series-3 series-4 series-5 series-6 missing` | Séries categóricas e ausência |
| H | `low high negative zero positive missing` | Escala sequencial ou divergente e ausência conforme os dados |

### Regras de atribuição

- Aplicar a cor do símbolo sobre o fundo efetivo. Um ícone monocromático usa a tinta herdada do contexto, inclusive conteúdo sobre ação. Não criar variável de cor por ícone. A marca selecionada não substitui a indicação de foco. Para B034, B035, A026, A027 e A028 as cores só afetam a interface de edição. O valor, a escala de canais e a transparência pertencem aos dados.
- A distinção entre área externa e detalhe interno é uma decisão de uso. Aplicar `control` à altura útil do controle, `row` à linha, `cell` à célula e `addon` à reserva lateral. Dimensão visual de alça, marca, símbolo e diâmetro não reduz a caixa de interação. Em B032, `rail` controla pista, `stroke` o aro e `thumb` a pega. Em A033, usar `stroke` na guia de arraste, sem governar redimensionamento. Alterar a espessura da pista de B032 não pode atingir a guia da grade. A espessura da grade permanece independente de ambas.
- Para E028 conferir que a altura interna comporta a pega, que há curso visível e que o movimento reflete o valor confirmado. Para B067 limitar a magnitude da sobreposição ao que mantém identidade e acesso. Em A031 usar a mesma escala de hora para a vista inteira. Em A035, validar medidas da janela antes da troca. Em A052 o símbolo de marca usa caixa preferida, mantendo conteúdo, razão e impressão. Uma forma funcional ou valor explícito restringe a personalização, inclusive em modo pleno.
- A marca de escopo da chave vale nas três saídas. Para reaproveitamento em fonte conservar o nome e a semântica. Dependência de reserva, anel de foco e tipografia herdada contam na análise de custo. Não emitir automaticamente o conjunto inteiro de uma letra nem registrar um conjunto separado por ID. Não usar os códigos desta tabela como nomes CSS.

## Consulta por ID

### E001 · Ações, navegação e leitura

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [E001 · Botão de ação · ButtonX](especificacoes/E001.md#e001) | T A B F D N | `control radius control-edge pad gap` | `region-weight` |
| [E002 · Link](especificacoes/E001.md#e002) | T L F | `strong underline underline-offset gap` | — |
| [E003 · Menu de comandos · MenuX](especificacoes/E001.md#e003) | T P U S A B D F | `lift offset indent row divider` | `region-weight` |
| [E004 · Navegação de links](especificacoes/E001.md#e004) | T L U S A F | `gap indent accent` | `region-min region-weight` |
| [E005 · Caminho de navegação](especificacoes/E001.md#e005) | T L F | `icon gap strong` | `region-min region-weight` |
| [E006 · Abas](especificacoes/E001.md#e006) | T U S A F D | `control gap accent offset` | `region-weight` |
| [E007 · Paginação](especificacoes/E001.md#e007) | T A S B F D | `cell control-edge radius gap` | `region-min region-weight` |
| [E008 · Ícone](especificacoes/E001.md#e008) | T | `icon align stroke` | — |
| [E009 · Texto e título](especificacoes/E001.md#e009) | T J A | `heading-font title strong leading tracking align measure` | — |
| [E010 · Imagem responsiva](especificacoes/E001.md#e010) | T U | `media-size panel-radius panel-edge` | — |
| [E011 · Avatar](especificacoes/E001.md#e011) | T B N | `avatar radius stroke small offset` | — |
| [E012 · Separador](especificacoes/E001.md#e012) | T U | `divider indent gap align` | `region-weight` |
| [E013 · Cartão de conteúdo](especificacoes/E001.md#e013) | T U S B N P F | `panel-radius lift panel-edge pad title heading-font media-size` | `region-min region-weight` |
| [E014 · Lista](especificacoes/E001.md#e014) | T U | `indent mark gap divider` | `region-weight` |
| [E015 · Tabela de leitura](especificacoes/E001.md#e015) | T U A S B F | `row pad panel-edge divider numeric-align` | `region-weight` |

### E016 · Entrada, escolha e envio

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [E016 · Formulário](especificacoes/E016.md#e016) | T I N | `stack measure pad` | `region-min region-weight` |
| [E017 · Campo com rótulo e ajuda](especificacoes/E016.md#e017) | T I N | `label small gap message` | `region-min region-weight` |
| [E018 · Grupo de campos](especificacoes/E016.md#e018) | T U B D | `panel-edge panel-radius indent gap` | `region-min region-weight` |
| [E019 · Entrada de texto](especificacoes/E016.md#e019) | T B S I A D F | `control control-edge radius pad addon` | `region-weight` |
| [E020 · Texto multilinha](especificacoes/E016.md#e020) | T B S I F D | `leading field pad radius control-edge` | `region-min region-weight` |
| [E021 · Busca](especificacoes/E016.md#e021) | T A B N F S P | `control field control-edge gap lift` | `region-min region-weight` |
| [E022 · Senha](especificacoes/E016.md#e022) | T B I A F D | `control-edge pad control addon` | `region-min region-weight` |
| [E023 · Entrada numérica](especificacoes/E016.md#e023) | T B I A F D | `digit numeric-align control-edge icon` | `region-min region-weight` |
| [E024 · Seleção fechada](especificacoes/E016.md#e024) | T B S A F D I U | `control control-edge radius indent row` | `region-min region-weight` |
| [E025 · Seleção com busca](especificacoes/E016.md#e025) | T A B S F D I N P | `control radius gap indent lift offset` | `region-min region-weight` |
| [E026 · Caixa de seleção](especificacoes/E016.md#e026) | T B S A F D I | `mark radius control-edge stroke gap` | — |
| [E027 · Escolha exclusiva](especificacoes/E016.md#e027) | T B S A F D I | `mark control-edge gap pad` | `region-weight` |
| [E028 · Interruptor](especificacoes/E016.md#e028) | T B A D F S | `switch-height switch-length thumb control-edge gap` | `region-min region-weight` |
| [E029 · Data digitada](especificacoes/E016.md#e029) | T B S I A F D P | `digit control-edge radius offset` | `region-min region-weight` |
| [E030 · Escolha de data](especificacoes/E016.md#e030) | T U S A D F B | `cell gap accent pad` | `region-min region-weight` |
| [E031 · Anexo local](especificacoes/E016.md#e031) | T B N A F D I | `control-edge radius control gap` | `region-min region-weight` |

### E032 · Superfícies, avisos e progresso

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [E032 · Diálogo modal](especificacoes/E032.md#e032) | T P V A F U | `panel offset panel-radius lift pad` | `region-min region-weight` |
| [E033 · Seção recolhível](especificacoes/E032.md#e033) | T U B A F | `indent panel-edge icon duration` | `region-min region-weight` |
| [E034 · Dica curta](especificacoes/E032.md#e034) | T J B | `measure panel-radius pad icon offset` | — |
| [E035 · Aviso em contexto](especificacoes/E032.md#e035) | T N A F | `accent title pad gap` | `region-min region-weight` |
| [E036 · Notificação transitória](especificacoes/E032.md#e036) | T N A F R P | `panel lift offset gap` | `region-min region-weight` |
| [E037 · Selo ou contagem](especificacoes/E032.md#e037) | T N | `mark radius pad offset small` | — |
| [E038 · Espera indeterminada](especificacoes/E032.md#e038) | T R | `ring stroke gap cycle` | `region-min region-weight` |
| [E039 · Progresso de tarefa](especificacoes/E032.md#e039) | T R A | `rail radius ring gap small` | `region-min region-weight` |
| [E040 · Reserva de carregamento](especificacoes/E032.md#e040) | T U | `panel-radius skeleton-line gap cycle` | `region-min region-weight` |
| [E041 · Estado vazio](especificacoes/E032.md#e041) | T N A F | `measure media-size stack strong` | `region-min region-weight` |
| [E042 · Salto ao conteúdo](especificacoes/E032.md#e042) | T L F | `pad control-edge offset gap` | `region-min region-weight` |

### B001 · Comandos e orientação

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [B001 · Grupo de ações](especificacoes/B001.md#b001) | T B U | `gap divider radius` | `region-weight` |
| [B002 · Botão de alternância](especificacoes/B001.md#b002) | T A B D F S | `control radius control-edge icon pad` | — |
| [B003 · Grupo de alternâncias](especificacoes/B001.md#b003) | T A S U F D | `control radius divider gap` | `region-weight` |
| [B004 · Controle segmentado](especificacoes/B001.md#b004) | T R S A F D | `control pad radius offset` | `region-weight` |
| [B005 · Barra de ferramentas](especificacoes/B001.md#b005) | T U A S F | `control gap indent divider` | `region-weight` |
| [B006 · Ação flutuante](especificacoes/B001.md#b006) | T A P F | `ring radius lift offset gap` | `region-min region-weight` |
| [B007 · Cópia para área de transferência](especificacoes/B001.md#b007) | T A N F | `pad radius icon measure` | `region-min region-weight` |
| [B008 · Download](especificacoes/B001.md#b008) | T L F A B | `gap small control-edge` | `region-min region-weight` |
| [B009 · Retorno ao início](especificacoes/B001.md#b009) | T A P F | `control radius lift offset duration` | — |
| [B010 · Sumário navegável](especificacoes/B001.md#b010) | T L S F | `indent leading measure accent` | `region-min region-weight` |
| [B011 · Acordeão](especificacoes/B001.md#b011) | T U A F | `control divider panel-radius indent` | `region-min region-weight` |
| [B012 · Painel lateral](especificacoes/B001.md#b012) | T P V U | `panel lift panel-radius pad` | `region-min region-weight` |
| [B013 · Painel contextual](especificacoes/B001.md#b013) | T P B | `panel pad panel-radius lift offset icon` | `region-min region-weight` |
| [B014 · Painel suspenso](especificacoes/B001.md#b014) | T A P B F | `lift panel-radius offset panel` | `region-min region-weight` |
| [B015 · Confirmação de decisão](especificacoes/B001.md#b015) | T N P V A F | `measure lift gap strong` | `region-min region-weight` |
| [B016 · Indicador de etapas](especificacoes/B001.md#b016) | T N L A | `mark stroke gap small` | `region-min region-weight` |
| [B017 · Linha do tempo](especificacoes/B001.md#b017) | T U | `axis-width mark indent gap` | `region-min region-weight` |

### B018 · Seleção, formatos e arquivos

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [B018 · Lista de seleção](especificacoes/B018.md#b018) | T U S D F B | `row indent control-edge gap` | `region-weight` |
| [B019 · Seleção múltipla em grupo](especificacoes/B018.md#b019) | T B S A F I N D | `mark gap indent` | `region-min region-weight` |
| [B020 · Seleção múltipla compacta](especificacoes/B018.md#b020) | T B S A F D I P | `control radius gap label lift` | `region-min region-weight` |
| [B021 · Sugestões de texto](especificacoes/B018.md#b021) | T B S A F | `control control-edge row offset` | `region-weight` |
| [B022 · Entrada de etiquetas](especificacoes/B018.md#b022) | T B S I A F | `pad radius gap field` | `region-min region-weight` |
| [B023 · Etiqueta](especificacoes/B018.md#b023) | T N S A F | `radius control pad gap icon` | — |
| [B024 · Filtro por opções](especificacoes/B018.md#b024) | T U S A F B | `gap control-edge small pad` | `region-min region-weight` |
| [B025 · Telefone](especificacoes/B018.md#b025) | T U B I F | `label divider gap control-edge` | `region-min region-weight` |
| [B026 · Entrada com máscara](especificacoes/B018.md#b026) | T B S I F | `size tracking control-edge pad` | — |
| [B027 · Código de verificação](especificacoes/B018.md#b027) | T B S I F | `cell radius stroke gap stack` | `region-weight` |
| [B028 · Hora](especificacoes/B018.md#b028) | T U B I F | `digit pad control-edge gap` | `region-weight` |
| [B029 · Calendário em linha](especificacoes/B018.md#b029) | T U A S D F | `cell stroke gap pad` | `region-min region-weight` |
| [B030 · Intervalo de datas](especificacoes/B018.md#b030) | T U S A D B F | `cell control-edge gap pad` | `region-min region-weight` |
| [B031 · Controle deslizante](especificacoes/B018.md#b031) | T R F B D | `rail thumb stroke gap` | `region-min region-weight` |
| [B032 · Intervalo numérico](especificacoes/B018.md#b032) | T R F B D | `rail stroke thumb gap` | `region-min region-weight` |
| [B033 · Avaliação](especificacoes/B018.md#b033) | T A S F D | `icon stroke gap small` | `region-min region-weight` |
| [B034 · Seleção de cor](especificacoes/B018.md#b034) | T B R I F | `preview stroke thumb gap` | `region-min region-weight` |
| [B035 · Amostras de cor](especificacoes/B018.md#b035) | T B S F D | `cell radius stroke gap` | `region-min region-weight` |
| [B036 · Área de recebimento](especificacoes/B018.md#b036) | T B S N F A | `control panel-edge panel-radius pad` | `region-min region-weight` |
| [B037 · Envio de arquivos](especificacoes/B018.md#b037) | T N R U A F | `row divider rail gap` | `region-min region-weight` |

### B038 · Dados, mídia e publicação

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [B038 · Indicador de estado](especificacoes/B038.md#b038) | T N | `mark gap strong small` | `region-min region-weight` |
| [B039 · Medidor de nível](especificacoes/B038.md#b039) | T R N | `rail ring stroke gap` | `region-min region-weight` |
| [B040 · Indicador numérico](especificacoes/B038.md#b040) | T N | `number strong stack numeric-align` | `region-min region-weight` |
| [B041 · Lista de registros](especificacoes/B038.md#b041) | T U S A F | `row divider indent gap` | `region-min region-weight` |
| [B042 · Pares de termo e valor](especificacoes/B038.md#b042) | T U | `label strong leading divider` | `region-min region-weight` |
| [B043 · Árvore navegável](especificacoes/B038.md#b043) | T U S A F D N | `indent row stroke mark` | `region-weight` |
| [B044 · Região rolável](especificacoes/B038.md#b044) | T R F A | `rail indent pad` | `region-weight` |
| [B045 · Carrossel](especificacoes/B038.md#b045) | T A M F S | `gap mark offset icon` | `region-min region-weight` |
| [B046 · Visualizador de mídia](especificacoes/B038.md#b046) | T V M A F | `offset media-size pad icon` | `region-min region-weight` |
| [B047 · Galeria](especificacoes/B038.md#b047) | T U B S A F | `preview panel-radius gap stroke` | `region-min region-weight` |
| [B048 · Figura com legenda](especificacoes/B038.md#b048) | T U B L | `media-size panel-edge gap small` | `region-weight` |
| [B049 · Citação](especificacoes/B038.md#b049) | T U A L F | `indent accent size strong leading` | `region-min region-weight` |
| [B050 · Trecho de código](especificacoes/B038.md#b050) | T U S A F | `mono size leading digit pad` | `region-min region-weight` |
| [B051 · Atalho apresentado](especificacoes/B038.md#b051) | T B U | `cell radius control-edge pad gap` | `region-min region-weight` |
| [B052 · Marcação de resultados](especificacoes/B038.md#b052) | T S | `underline underline-offset` | — |
| [B053 · Expansão de texto longo](especificacoes/B038.md#b053) | T A F | `leading measure fade gap` | `region-min region-weight` |

### B054 · Valores, identidade e composição

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [B054 · Data e hora locais](especificacoes/B054.md#b054) | T | `size weight align` | — |
| [B055 · Tempo relativo](especificacoes/B054.md#b055) | T | `size weight gap` | `region-min region-weight` |
| [B056 · Número localizado](especificacoes/B054.md#b056) | T | `size weight numeric-align` | — |
| [B057 · Tamanho de arquivo](especificacoes/B054.md#b057) | T | `size weight numeric-align` | — |
| [B058 · Contagem temporal](especificacoes/B054.md#b058) | T N | `digit number gap` | `region-min region-weight` |
| [B059 · Código QR](especificacoes/B054.md#b059) | T L F | `pad media-size gap` | `region-min region-weight` |
| [B060 · Resultado de operação](especificacoes/B054.md#b060) | T N A F B | `panel-radius panel-edge title stack` | `region-min region-weight` |
| [B061 · Faixa de aviso](especificacoes/B054.md#b061) | T N L A F | `accent pad gap` | `region-min region-weight` |
| [B062 · Identidade de pessoa](especificacoes/B054.md#b062) | T N L F | `avatar strong gap` | `region-min region-weight` |
| [B063 · Entrada com ações anexas](especificacoes/B054.md#b063) | T B U A F | `control-edge divider radius addon` | `region-weight` |
| [B064 · Ajuda sob demanda](especificacoes/B054.md#b064) | T P L F A | `offset measure lift pad` | `region-min region-weight` |
| [B065 · Escolha por cartões](especificacoes/B054.md#b065) | T B S F A | `panel-radius panel-edge pad tile media-size` | `region-min region-weight` |
| [B066 · Retorno contextual](especificacoes/B054.md#b066) | T L F | `icon gap control pad` | — |
| [B067 · Participantes](especificacoes/B054.md#b067) | T B A F | `avatar stroke overlap` | `region-min region-weight` |
| [B068 · Botão com ação alternativa](especificacoes/B054.md#b068) | T A U S F | `control addon radius divider` | `region-weight` |
| [B069 · Conteúdo exclusivo para leitura assistida](especificacoes/B054.md#b069) | — | — | — |
| [B070 · Destaque editorial](especificacoes/B054.md#b070) | T M A F V | `measure title heading-font align pad media-size` | `region-min region-weight` |
| [B071 · Elemento aderente](especificacoes/B054.md#b071) | T U P B | `offset panel-edge lift` | — |
| [B072 · Alternância entre representações](especificacoes/B054.md#b072) | T A S F D | `icon align duration` | — |
| [B073 · Quadro proporcional](especificacoes/B054.md#b073) | T U B | `media-size panel-edge panel-radius` | — |

### A001 · Superfícies e fluxos especializados

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [A001 · Ações sobre seleção](especificacoes/A001.md#a001) | T U S A F B | `control pad panel-edge gap` | `region-min region-weight` |
| [A002 · Escolha de ações em folha](especificacoes/A001.md#a002) | T P N A F V | `panel-radius control divider offset` | `region-min region-weight` |
| [A003 · Folha deslizante](especificacoes/A001.md#a003) | T P V B R F | `panel-radius lift stroke pad` | `region-min region-weight` |
| [A004 · Menu de contexto](especificacoes/A001.md#a004) | T P U S A F D | `lift indent row offset` | `region-min region-weight` |
| [A005 · Barra de menus](especificacoes/A001.md#a005) | T U A S F D | `control pad stroke gap` | `region-weight` |
| [A006 · Navegação por categorias](especificacoes/A001.md#a006) | T L A S P F | `indent gap lift measure` | `region-min region-weight` |
| [A007 · Barra de destinos principais](especificacoes/A001.md#a007) | T A S L F | `control icon accent offset` | `region-min region-weight` |
| [A008 · Paleta de comandos](especificacoes/A001.md#a008) | T P U S A F N | `panel lift row gap` | `region-min region-weight` |
| [A009 · Ações excedentes](especificacoes/A001.md#a009) | T A P F | `gap addon control offset` | `region-weight` |
| [A010 · Prévia contextual](especificacoes/A001.md#a010) | T A P B F | `panel offset panel-radius lift` | `region-min region-weight` |
| [A011 · Visita guiada](especificacoes/A001.md#a011) | T V P A F | `accent offset panel` | `region-min region-weight` |
| [A012 · Assistente de etapas](especificacoes/A001.md#a012) | T N A I F | `gap measure pad` | `region-min region-weight` |
| [A013 · Central de notificações](especificacoes/A001.md#a013) | T P N S A F L | `panel lift divider gap` | `region-min region-weight` |
| [A014 · Janela flutuante](especificacoes/A001.md#a014) | T P A F B | `panel-radius lift panel-edge control` | `region-weight` |
| [A015 · Divisor ajustável](especificacoes/A001.md#a015) | T R A F | `rail thumb offset` | — |

### A016 · Edição e escolhas complexas

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [A016 · Escolha em cascata](especificacoes/A016.md#a016) | T U S N A F D | `indent panel row divider` | `region-min region-weight` |
| [A017 · Seleção hierárquica](especificacoes/A016.md#a017) | T B S F A I D | `control-edge row mark indent` | `region-min region-weight` |
| [A018 · Transferência entre listas](especificacoes/A016.md#a018) | T B S A F D | `row panel-edge pad icon` | `region-min region-weight` |
| [A019 · Menções](especificacoes/A016.md#a019) | T S P A F | `leading pad row offset` | `region-weight` |
| [A020 · Edição no local](especificacoes/A016.md#a020) | T B I A F S | `field control-edge pad gap` | `region-min region-weight` |
| [A021 · Editor de dados estruturados](especificacoes/A016.md#a021) | T B S I F | `mono size leading control-edge pad` | `region-min region-weight` |
| [A022 · Editor de texto rico](especificacoes/A016.md#a022) | T B S A F I D | `control-edge measure leading gap divider` | `region-min region-weight` |
| [A023 · Leitor de Markdown](especificacoes/A016.md#a023) | T L U B F | `size title heading-font leading measure indent stack` | `region-weight` |
| [A024 · Coleta de traço](especificacoes/A016.md#a024) | T B A F | `plane panel-radius panel-edge gap` | `region-min region-weight` |
| [A025 · Seletor angular](especificacoes/A016.md#a025) | T R F | `plane stroke thumb gap` | `region-min region-weight` |
| [A026 · Área de cor bidimensional](especificacoes/A016.md#a026) | T B F | `plane stroke thumb` | `region-min region-weight` |
| [A027 · Ajuste de canal de cor](especificacoes/A016.md#a027) | T B F | `control-edge rail thumb` | `region-min region-weight` |
| [A028 · Disco cromático](especificacoes/A016.md#a028) | T B F | `plane stroke thumb` | — |
| [A029 · Seletor por colunas móveis](especificacoes/A016.md#a029) | T U S A F D | `row field accent gap` | `region-weight` |
| [A030 · Data e hora combinadas](especificacoes/A016.md#a030) | T U B I F | `digit divider control-edge gap` | `region-min region-weight` |
| [A031 · Agenda](especificacoes/A016.md#a031) | T U S N A F | `day-unit divider pad` | `region-weight` |
| [A032 · Operador de condições](especificacoes/A016.md#a032) | T A S B F | `control radius strong pad` | — |

### A033 · Coleções e manipulação direta

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [A033 · Grade interativa](especificacoes/A033.md#a033) | T U S I N A B F D | `row pad grid-width panel-edge indent stroke` | `region-min region-weight` |
| [A034 · Coleção com navegação em grade](especificacoes/A033.md#a034) | T B S F A | `tile panel-edge panel-radius gap` | `region-min region-weight` |
| [A035 · Coleção virtualizada](especificacoes/A033.md#a035) | T U | `row pad divider` | `region-weight` |
| [A036 · Carregamento incremental](especificacoes/A033.md#a036) | T N A F | `stack message gap` | `region-min region-weight` |
| [A037 · Atualização por gesto](especificacoes/A033.md#a037) | T N A F | `ring offset pad` | `region-min region-weight` |
| [A038 · Reordenação de itens](especificacoes/A033.md#a038) | T S P N A F | `thumb lift accent gap` | `region-weight` |
| [A039 · Ações por deslizamento](especificacoes/A033.md#a039) | T U N A F | `pad gap icon divider` | `region-weight` |

### A040 · Mídia e conteúdo dinâmico

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [A040 · Prévia de arquivo](especificacoes/A040.md#a040) | T U B A F | `preview panel-edge pad small` | `region-min region-weight` |
| [A041 · Captura de foto](especificacoes/A040.md#a041) | T B N A F | `media-size stroke gap` | `region-min region-weight` |
| [A042 · Recorte de imagem](especificacoes/A040.md#a042) | T V B A F | `stroke thumb gap` | `region-min region-weight` |
| [A043 · Comparação de imagens](especificacoes/A040.md#a043) | T B A F | `rail thumb offset` | `region-min region-weight` |
| [A044 · Imagem animada controlável](especificacoes/A040.md#a044) | T U A F | `media-size panel-radius pad` | `region-min region-weight` |
| [A045 · Reprodutor de vídeo](especificacoes/A040.md#a045) | T M R S A F | `media-size rail icon size` | `region-min region-weight` |
| [A046 · Fila de reprodução](especificacoes/A040.md#a046) | T U S N A F | `panel row divider pad` | `region-min region-weight` |
| [A047 · Quadro incorporado com zoom](especificacoes/A040.md#a047) | T U B A F | `media-size panel-edge gap` | `region-min region-weight` |
| [A048 · Paleta derivada de mídia](especificacoes/A040.md#a048) | T M U B | `media-size panel-radius panel-edge` | — |
| [A049 · Conversa](especificacoes/A040.md#a049) | T U S N | `measure panel-radius pad stack` | `region-min region-weight` |
| [A050 · Conteúdo remoto incorporado](especificacoes/A040.md#a050) | T U N | `panel pad panel-edge message` | `region-min region-weight` |
| [A051 · Mural de alturas variáveis](especificacoes/A040.md#a051) | T U B | `tile gap panel-radius` | `region-min region-weight` |
| [A052 · Marca de identificação](especificacoes/A040.md#a052) | T | `stamp-size gap` | — |

### A053 · Visualização, operação e acesso

| ID e ficha | Simples | Avançado | Pleno |
|---|---|---|---|
| [A053 · Visualização de dados](especificacoes/A053.md#a053) | T U G H S F P | `axis-width plot-grid small mark` | `region-min region-weight` |
| [A054 · Minigráfico de tendência](especificacoes/A053.md#a054) | T G H | `plot-width chart-size gap` | `region-min region-weight` |
| [A055 · Mapa de atividade por data](especificacoes/A053.md#a055) | T H S F | `cell gap stroke small` | `region-min region-weight` |
| [A056 · Progresso de tarefas paralelas](especificacoes/A053.md#a056) | T N R U A F | `row rail divider gap` | `region-min region-weight` |
| [A057 · Espera sobre região](especificacoes/A053.md#a057) | T V N A F | `pad ring measure` | `region-min region-weight` |
| [A058 · Progresso de navegação](especificacoes/A053.md#a058) | T R N | `rail radius gap` | `region-min region-weight` |
| [A059 · Faixa de conteúdo em movimento](especificacoes/A053.md#a059) | T U A F | `leading measure pad divider` | `region-min region-weight` |
| [A060 · Transição numérica](especificacoes/A053.md#a060) | T | `number strong digit duration easing` | — |
| [A061 · Moldura de demonstração](especificacoes/A053.md#a061) | T U B P | `panel-edge panel-radius lift pad panel` | `region-min region-weight` |
| [A062 · Anúncio de mudanças](especificacoes/A053.md#a062) | — | — | — |
| [A063 · Seleção de conteúdo alternativo](especificacoes/A053.md#a063) | T U B | `panel panel-radius panel-edge pad` | — |
| [A064 · Insígnia de conquista](especificacoes/A053.md#a064) | T B N R | `icon stroke gap strong` | `region-min region-weight` |
| [A065 · Limite de foco temporário](especificacoes/A053.md#a065) | — | — | — |
