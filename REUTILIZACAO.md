# Reutilização de contratos, comportamento e estilo

Norma de planejamento de [C1.1 e C5](RCF.md). Ler com a [matriz por ID](MATRIZ-REUSO.md), as [fichas](especificacoes/README.md), os [contratos globais](https://github.com/Appmite/RCF-transversal/blob/dev/CONTRATOS.md) e a [norma de temas](https://github.com/Appmite/RCF-transversal/blob/dev/TEMAS.md). A matriz define aonde aplicar cada decisão comum. Preservar as particularidades e todos os complementos da ficha. Nenhuma unidade aqui exige criação de pacote, superclasse, folha ou serviço.

## Evidência e critério de unificação

Sobre as [25.019 observações](especificacoes/evidencias/README.md), agrupar pela terceira e quarta colunas sem mudar a grafia. Contar uma vez cada ID distinto por grupo, independentemente do número de fontes. De 4.584 nomes de campo, 1.413 ocorrem em pelo menos dois IDs e 181 em dez ou mais.

| Nomes de origem como campos | IDs por grafia | Interseção | União | Decisão |
|---|---:|---:|---:|---|
| disabled e isDisabled | 77 e 51 | 37 | 91 | uma decisão de disponibilidade com adaptação por papel |
| readOnly e isReadOnly | 31 e 14 | 11 | 34 | uma decisão de edição independente da disponibilidade |
| required e isRequired | 32 e 14 | 13 | 33 | uma restrição por valor ou grupo, validada no titular |
| open e isOpen | 34 e 14 | 11 | 37 | uma decisão de visibilidade, distinta de seleção e modalidade |

Também há 95 IDs com size, 78 com value, 77 com label, 73 com variant, 71 com color e 58 com o evento onChange. A união mede vocabulário observado. O mapeamento funcional foi feito pela tarefa e pelas variantes, por isso os totais da matriz podem diferir. Compor por responsabilidade direta. Um cartão com botão não absorve a API do botão. Uma tabela estática não herda o teclado da grade editável.

Unificar quando significado, domínio, autoridade, tempo de aplicação, efeitos observáveis e alternativa sem script coincidirem. Em divergência de representação, traduzir na borda do adaptador com ida e volta testada. Em divergência de semântica, manter contratos separados, mesmo quando as assinaturas forem idênticas. Dois clientes independentes justificam avaliar uma extração. Uma obrigação transversal de acessibilidade vale desde o primeiro cliente. Não extrair por contagem de linhas.

## Dicionário compartilhável

Os termos abaixo são nomes lógicos para projeto. Conservar atributos HTML aplicáveis e contratos legados. Publicar grafia de adaptador e tipos definitivos com o contrato de cada versão. Nenhuma lista vira um conjunto indiscriminado de atributos aceitos por todos.

| Contrato | Tipo e configuração | Omissão, reflexão e fronteira |
|---|---|---|
| Identidade e escopo | identificador textual único na árvore pertinente, chave estável no conjunto, referências ordenadas a outros IDs | manter relações em SSR, duplicação de instâncias e reordenação. Não serializar a chave privada como ID. Gerar identidade só onde necessária |
| Nome e descrição | conteúdo visível, nome textual, IDs de rótulo, instrução e erro | preferir associação nativa. Ícone decorativo excluído da leitura. Nome acessível obrigatório para ação. Preservar caption, label e ariaLabel de E001 conforme C2 |
| Idioma, direção e formato | língua, direção lógica, localidade, calendário, fuso e unidade quando pertinentes | herdar contexto salvo escolha local. Fuso só para valor que o admite. Painel deslocado conserva origem |
| Disponibilidade | booleanos independentes para desabilitado, somente leitura e obrigatório | ausência local segue contexto e semântica nativa. Presença de booleano HTML não codifica falso textual. Não aplicar readonly a papel incompatível. ARIA isolada não bloqueia ação |
| Conteúdo e partes | partes nomeadas por finalidade, cardinalidade, conteúdo alternativo, filhos permitidos | omissão de parte opcional não cria espaço ou alvo. Texto simples por padrão. Não exportar classes internas nem envolver um alvo em outro |
| Valor e restauração | tipo do domínio, valor inicial, valor confirmado, rascunho quando aplicável, política de vazio | inicial usado na criação ou reset definido. Sem coerção de zero, vazio, falso ou nulo em ausência. Não refletir objetos, arquivos ou segredos como atributos textuais |
| Campo e envio | nome, formulário, restrições, política de validação, descrição de erro e serialização | observar sucesso de controles nativos, valores repetidos, omissão e reset. Não confundir nome submetido com nome acessível. Validade e falha de rede podem coexistir |
| Coleção e escolha | chaves, ordem, chave ativa, uma chave ou conjunto ordenado, mínimo e máximo | família especifica se permite vazio, seleção automática, cascata e repetição. Preservar chaves válidas. Não inferir seleção da posição ou da classe CSS |
| Sinais persistentes | marcado binário ou misto quando cabível, pressionado persistente, selecionado, atual, expandido, aberto | refletir somente o sinal próprio do papel. Não oferecer um único checked para todos. Preservar a tradução legada de MenuX pelo perfil C3/C5 |
| Orientação e posição | eixo, início/fim lógico, lado preferido, alinhamento, margem e estratégia de colisão | ficha define padrão e teclas. Aparência deslocada não muda a relação com o acionador nem inverte ordem de foco |
| Limites | mínimo e máximo tipados, passo positivo quando discreto, precisão e unidade | validar domínio antes de ajustar. Não converter dias em durações fixas nem impor dois extremos a um valor simples |
| Operação | identidade, ocupação, progresso determinado ou indeterminado, resultado, motivo e possibilidade de repetir | sem operação não há sucesso presumido. Não ocultar dado válido em atualização. Espera só bloqueia o que conflita com ela |
| Aparência | intenção semântica, variante de desenho, densidade, escala visual, forma e largura disponível | herdar os eixos permitidos. Separar capacidade HTML, tamanho visual e área de toque. Cor de série e valor de seletor de cor pertencem a domínios distintos |
| Eventos e ações | intenção, origem, cancelabilidade, motivo, valores permitidos e confirmação | registrar em cada fronteira se propaga e atravessa escopo. Atributo textual não transporta função. Adaptador reutiliza evento nativo quando equivalente e evita nova emissão |

Para qualquer chave declarar domínio, padrão, nulabilidade, origem de verdade, correspondência HTML, leitura e escrita, persistência no reset, evento, efeito visual e teste de remoção. Resolver nomes alternativos só no adaptador que tem obrigação de aceitá-los. Preservar precedência histórica comprovada. Se dois valores divergirem sem regra estabelecida, diagnosticar antes do efeito. Não importar sinônimos de concorrentes para a superfície pública.

## Estado e transição

1. Ler a configuração válida, identificar instância, operação e fonte do estado. Configuração explícita aplicável vence a herdada permitida e depois vale a reserva do item. Restrições nativas, do grupo e de acessibilidade continuam vigentes.
2. Receber intenção uma vez, verificar disponibilidade, limites, composição de texto e cancelamento possível antes do efeito. Preservar a semântica de eventos nativos que já tenham ocorrido.
3. No modo autônomo confirmar localmente. No controlado aguardar a decisão do dono. Em recusa ou cancelamento preservar o último compromisso, manter o rascunho recuperável quando aplicável e descartar resultado obsoleto.
4. Sincronizar valor, vínculos, foco, estado acessível e aparência. Notificar uma mudança efetiva uma vez. Trocar tema, modo ou densidade não gera ação nem reinicializa valor. Um render repetido não equivale a nova intenção.
5. Ao remover, cancelar apenas recursos próprios e ignorar retornos antigos. Reconexão revalida grupo, posição, escopo e identidade. Restaurar foco somente se o contrato o exigir e o destino continuar utilizável.

| Combinação a testar | Regra comum | Escolha restrita ao item |
|---|---|---|
| foco + erro + passagem do ponteiro | erro perceptível e foco visível simultaneamente, passagem não os apaga | posição de mensagem e área focada |
| leitura + seleção + formulário | leitura não impede consulta, validar envio real | seleção de texto ou de opções conforme papel |
| operação pendente + nova tentativa + desmontagem | uma resposta antiga não altera a nova nem anuncia sucesso | substituição, fila por chave ou rejeição |
| seleção + expansão + foco | três eixos separados, fechar não limpa escolha por acidente | E006 ativa painel, B018 não o exige, B043 expande ramo |
| abertura + modalidade + Escape | fechar apenas o nível elegível e devolver foco conforme origem | E034 não aceita interação interna, B064 aceita, E032 contém foco se modal |
| valor + faixa + gesto | validar limites e oferecer controle sem arraste | B032 tem duas alças, A025 admite ciclo, B039 informa sem editar |
| indisponível + espera + erro | impedir somente operação incompatível, manter explicação acessível | preservar saída em A057 e repetição por arquivo em B037 |

## Unidades candidatas por formato

| Fronteira | O que compartilhar | O que não acoplar |
|---|---|---|
| Contrato e casos | dicionário, tipos, vetores de teste de transições e relações entre partes | dependência de execução só para transportar tipos ou testes |
| HTML e CSS | elemento e interação nativos, semântica, leitura de estado e funções visuais por escopo | controle universal em JS, classes internas como API ou duplicação de estado já refletido |
| Fonte SCSS | escalas privadas, conversão de unidade, regras lógicas, cálculo estático e seleção de famílias | copiar um bloco por expansão ou emitir tabela completa na raiz |
| Fonte TSX e JS nativo | algoritmos puros de chaves, limites, posição, seleção e formatação quando equivalentes | exigir adaptador de framework, cache global sem descarte ou conversão de domínio implícita |
| Ciclo por instância | coordenação mínima de foco, escuta, cancelamento e restauração pertencente à superfície ativa | registro global ao importar, observadores permanentes ou contenção fora da modalidade |
| Especialidades | carregar só conforme contrato escolhido, com alternativa de G3 | editor rico, gráficos, mídia, virtualização e localização extensa no caminho de um botão |

Um comportamento pode ser atendido integralmente pelo navegador. Marcação de uma letra na matriz não implica importação. A dependência vai do item para a menor unidade requerida. Um núcleo não importa itens, catálogo, tema adicional, layout nem adaptadores. Um perfil não paga pelas opções dos demais. Reutilizar o mesmo caso de prova nas três saídas e declarar limitações por tarefa.

## Decisões de estilo e custo

- **Na fonte** manter uma definição para cada função e seus usos. Resolver constantes privadas antecipadamente. Só promover a propriedade pública de escopo o que precisa variar após a entrega. O mesmo valor atual não justifica unir destinos independentes.
- **No alvo** agrupar apenas declarações equivalentes em camada, contexto, condição, especificidade e herança. Separar comportamento protegido, aparência de família e exceções. Preferir estado nativo ou acessível correto para leitura. Expor sinal visual derivado apenas se faltar representação apropriada. Nunca permitir que CSS confirme uma ação.
- **Na parte** usar funções de sistema diretamente quando bastarem. A família campo compartilha ritmo de borda com controles. E015 e A033 podem compartilhar separador interno sem impor contorno a cada célula. Preservar espessura de grade específica de A033 somente com caso independente. B032 pode exigir alça distinta de pista. Foco tem função e contraste próprios.
- **Na entrega** as funções acessíveis continuam estáveis para folhas externas ausentes no build. Apenas os dois padrões pertencem ao projeto. Os três níveis de tema são independentes dos três grupos de uso. Um item avançado deve funcionar com uma paleta simples. A família acesso não abre pontos que permitam desativar acessibilidade.

Aplicar [G6](https://github.com/Appmite/RCF-transversal/blob/dev/OTIMIZACAO.md) e os [ensaios de temas](https://github.com/Appmite/RCF-transversal/blob/dev/MEDICOES-TEMAS.md). Antes de promover uma extração comparar implementação local equivalente, reuso só na fonte e unidade emitida em comum. Comparar E001 sozinho e com E003, E019 com E020, E015 com A033, B031 com B032, seleção intercalada e catálogo completo. Provar ausência de painel em entrada sem painel e de editor na tabela simples. Medir variação de bytes por etapa, requisições, interpretação, recálculo, layout, primeira interação e retenção após descarte. Somar ao cenário de consumo apenas a folha externa escolhida e manter sua medição separada.

Sem equivalência ou havendo regressão em qualquer perfil, conservar a norma, os testes e o reuso em autoria que não prejudiquem o alvo. Reter a emissão independente naquele perfil e registrar o motivo. Não aprovar um núcleo universal a partir de economia agregada. Registrar novas exceções na linha do ID, com justificativa e caso de prova, sem manter segundo dicionário em outro repositório.
