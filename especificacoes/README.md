# Contratos funcionais dos 180 componentes

O [localizador visual](../docs/prototipos/conjunto/INDICE.md) faz o caminho de cada ficha para a variante de conjunto e para os quatro desenhos. O [caderno de revisão](../docs/prototipos/conjunto/README.md) explica a autoria e os limites da evidência.

Ler cada ID com as [decisões de projeto e rotas de prova](../DECISOES.md). Localizar o mesmo identificador para conferir o caso representativo, a condição de limite e o resultado exigido de cada operação.

Para preparar os ensaios, cruzar a ficha com as [operações e contraprovas dos três formatos](../OPERACOES.md).

Em cada ID, ler **Personalização** após a base sem script. A [norma de personalização](../PERSONALIZACAO.md) define como somar os três níveis, interpretar partes opcionais e testar a restrição individual em Linha, Acervo e folhas externas. As cores de um tema simples são compartilhadas por função.

Consultar em conjunto o [dicionário comum](../REUTILIZACAO.md) e a [matriz por componente](../MATRIZ-REUSO.md). Toda nova capacidade deve declarar o contrato reaproveitado ou a diferença funcional que exige tratamento local.

Anexo de [C1.1](../RCF.md) válido para as três categorias. **Todos os recursos equivalentes aos comerciais integram o escopo comum**, sem restrição de pagamento ou conta. O projeto define comportamento próprio. Não redistribuir material externo. Esta é uma especificação para planejamento, sem implementação, aprovação visual ou garantia de disponibilidade.

| Fichas | Tarefa | Total |
|---|---|---:|
| [E001–E015](E001.md) | Ações, navegação e leitura | 15 |
| [E016–E031](E016.md) | Entrada, escolha e envio | 16 |
| [E032–E042](E032.md) | Superfícies, avisos e progresso | 11 |
| [B001–B017](B001.md) | Comandos e orientação | 17 |
| [B018–B037](B018.md) | Seleção, formatos e arquivos | 20 |
| [B038–B053](B038.md) | Dados, mídia e publicação | 16 |
| [B054–B073](B054.md) | Valores, identidade e composição | 20 |
| [A001–A015](A001.md) | Superfícies e fluxos especializados | 15 |
| [A016–A032](A016.md) | Edição e escolhas complexas | 17 |
| [A033–A039](A033.md) | Coleções e manipulação direta | 7 |
| [A040–A052](A040.md) | Mídia e conteúdo dinâmico | 13 |
| [A053–A065](A053.md) | Visualização, operação e acesso | 13 |

Consultar a [lista por nome e uso](../CATALOGO.md), as [capacidades comerciais incorporadas](AMPLIADO.md) e o [índice das referências técnicas](evidencias/README.md). Nas fichas, as letras finais abrem as linhas exatas da coleta de origem. Na consulta local, abrir o TSV da mesma letra e filtrar pelo ID. O conteúdo normativo é formado pelas regras comuns, a ficha, os complementos aplicáveis e os [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md). A evidência externa documenta o universo comparado.

## Como resolver diferenças de contrato

Em cada ficha, expandir a comparação para ver a união dos identificadores por família e as variações literais encontradas. Uma linha com várias siglas indica o mesmo nome ou valor nas fontes citadas. Não demonstra que o efeito ou a prioridade sejam idênticos. Campos de infraestrutura repetidos, como identidade, referências de framework e classes globais, foram suprimidos nessa apresentação. Conferir a tabela TSV para a entrada específica. O [registro de doze casos](CASOS.md) distingue problemas relatados de hipóteses de risco.

1. Preservar a finalidade de toda opção pública aplicável. Equivalentes são uma capacidade, com tradução de alias quando necessária. Uma opção que altera tarefa, valor enviado ou modelo de foco exige caso independente. Tratar propriedades herdadas e subpartes na região a que pertencem. Um campo derivado é de consulta. Um evento interno observado não vira automaticamente callback público.
2. Escolher primeiro o caminho nativo mais simples que cumpra a tarefa. Opções específicas de tecnologia ficam no adaptador. Não impor o mecanismo de um concorrente ao consumidor. Em incompatibilidade, preservar como modos explícitos as intenções legítimas. Isso inclui busca com texto livre em B021 e seleção fechada em E025. Não alternar de modo ao perder foco.
3. Incluir os comportamentos distintos indicados na ficha e nas evidências públicas confirmadas. Para cada divergência remanescente registrar ID, fonte e versão, nome, tarefa, destino, tipo, padrão, alcance, custo e ensaio de equivalência. Classificar como direto, alias, modo opcional, composição, adaptador, detalhe interno ou pendência. Exclusão funcional exige justificativa e alternativa. Sem prova, manter a lacuna aberta. Não copiar nomes ou padrões técnicos indiscriminadamente.
4. As fichas descrevem riscos de projeto. Uma dificuldade prevista não constitui defeito reproduzido no concorrente. Os vínculos de acessibilidade indicam o fundamento ou cenário mais próximo. O aceite requer demonstração no produto.

## Convenções aplicáveis às fichas

| Grupo | Forma do dado e padrão de uso | Regra de conflito |
|---|---|---|
| Identidade | Chave estável de texto ou número por escopo. Rótulo textual ou referência válida. Conteúdo rico somente em regiões identificadas. | Chaves repetidas falham antes da montagem. Índice de lista mutável não é identidade. |
| Estado | Booleano para habilitação, opção e abertura. Valor ou conjunto de chaves conforme multiplicidade. Ausência herda quando permitido. | Sem entrada, iniciar habilitado, fechado, sem seleção nem edição, exceto obrigatoriedade estrutural como aba ativa. Controlado usa confirmação externa e inicial só atua na criação ou reset. |
| Coleção | Sequência ordenada com valor, rótulo, metadados e indisponibilidade por item. Iniciar vazia se não houver fonte. | Não inferir ordenação ou escolher automaticamente o primeiro resultado salvo contrato explícito. Distinguir vazio de espera e erro. |
| Entrada | Valor inicial e corrente, nome, vínculo externo, descrição, validação, exigência, leitura, desabilitação e restauração. Limites inclusivos, passo positivo e unidade declarada. | Ausência, cadeia vazia, zero, falso e nulo são casos separados. Rejeitar intervalos invertidos e opções conflitantes. Expor representação de envio além do texto de edição. |
| Apresentação | Tamanho e densidade normais, largura intrínseca, tema e direção do escopo. Permitir variações compacta, regular e ampla onde cabíveis. Forma, superfície, ícones, ênfase, tons e partes têm nomes por função. | Estado semântico sobrevive à personalização. Não reduzir alvo interativo ou depender de cor, animação ou ponteiro. Foco visível prevalece sobre decoração. |
| Superfície | Origem, alinhamento lógico, margem, eixo, lado preferido, limite local, ajuste de borda, foco inicial e retorno. Fechada por padrão se sobreposta. | Reposicionar ou reorganizar antes de cortar. Apenas modal contém foco. Escape atua no nível acionado mais interno e respeita cancelamento. |
| Assíncrono | Consulta identificada, chave, parâmetros, cancelamento, estado, resultado, erro e nova tentativa. Sem rede implícita. | Descartar respostas antigas inclusive após reset, troca de contexto e desmontagem. Conservar dados válidos e identificar sua defasagem. |
| Tempo e mídia | Duração, unidade e origem explícitas. Reprodução, rotação, avanço, captura e persistência automática desligados por padrão. | Preferência da pessoa e pausa explícita prevalecem. Negativa de permissão ou perda de recurso deixa alternativa utilizável. |
| Extensão | Slots de início, conteúdo, fim, ajuda, mensagens e ações conforme função. Formatação e fonte de dados opcionais. | Elemento substituído conserva nome, papel, estado, teclado e descarte. Sem provedor, manter texto ou comportamento nativo útil. |

### Protocolo observável

| Origem e intenção | Condição | Efeito e saída |
|---|---|---|
| Montagem ou restauração | Configuração coerente | Resolver padrão, valor inicial e escopo. Não emitir ação humana por hidratação. |
| Foco, edição ou exploração | Operável e destino válido | Atualizar posição ou rascunho. Sinal de entrada não equivale a confirmação. |
| Solicitação | Antes de efeito customizado cancelável | Informar origem, ID, ação, chave e estado pretendido ao consumidor local. Recusa mantém estado anterior. Nunca atrasar ação nativa sem garantir alternativa. |
| Confirmação | Validação aprovada e intenção atual | Aplicar valor, DOM, acessibilidade e estilo juntos. Notificar alteração efetiva uma vez, indicar anterior e atual quando aplicável. Sem mudança não repetir confirmação. |
| Operação externa | Aceite pendente | Exibir atividade local. Bloquear repetição incompatível. Sucesso, falha e cancelamento são saídas distintas. Cancelar não desfaz automaticamente um efeito externo já aceito. |
| Erro ou perda de opcional | Contexto ainda válido | Explicar recuperação junto à tarefa. Tentar de novo com nova identidade. Não registrar valores privados. |
| Desmontagem ou troca de dono | Qualquer estado | Desvincular observadores, ponteiros, filas, timers e recursos próprios. Liberar foco, rolagem e superfícies sem interferir na instância vizinha. |

## Plano de verificação por ID

- Registrar a configuração mínima, uma combinação de maior risco da ficha, cada limite e sua vizinhança, propriedade omitida e explícita, inválida, alteração concorrente e retorno. Cobrir todas as opções de cada ramo antes de afirmar cobertura integral. Para coleções, incluir nenhum, um, muitos e itens removidos ou desabilitados. Para campos, comparar pares de envio reais, reset e edição antes da hidratação.
- Para cada função testar HTML/CSS, aprimoramento nativo e fonte SCSS/TSX nos quatro contextos de G5. O trecho sem script é uma hipótese de percurso útil. Anotar perdas de interação e aplicar G3 sem promover equivalência pelo desenho. Testar falha de rede, JS interrompido e dependência removida. Não prometer uma operação sem alternativa real.
- Repetir o caso com teclado, toque, leitor de tela, comando por voz, sem cor, movimento reduzido, idioma longo, RTL, zoom, largura estreita e dois produtos simultâneos. Medir custo isolado e combinado, tempo até primeira interação, mudanças de layout e recursos após ciclos de abrir e fechar. Registrar falha e impedir promoção se houver regressão segundo G6.
- Planejar primeiro os contratos de identidade, formulário, foco e cancelamento. Depois validar coleções e superfícies que os reutilizam. Isolar virtualização, edição rica, mídia e visualização para medir custo incremental. Esta sequência é de prova, sem antecipar a fase individual de G5 ou instalar categorias inteiras.
