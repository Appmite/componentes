# Controle isolado, integrado e em migração

Este é o destino dos requisitos de interação dos controles em [Appmite #6](https://github.com/Appmite/Appmite/issues/6). Usar o [estudo do acervo](ESTUDO.md) como linha de investigação. Os módulos TSX e SCSS preservados são material de migração. Não declarar versões de distribuição ou paridade sem a prova de consumo.

## Caracterização do legado

ButtonX exporta TBTBIcon, TButtonX e ButtonX. Preservar a equivalência de ariaLabel com aria-label, de htmlFor com associação a um identificador e dos nomes caption e label na fachada. O contrato TCaption restringe os dois nomes, mas o caminho permissivo de getCaption pode unir textos. Registrar essa divergência ao testar os dois valores simultâneos. Para a API estrita emitir diagnóstico de ambiguidade antes de renderizar. MenuX expõe IMenuX e MenuX. Rastrear checked, itens, data-menu e o vínculo com NavIcon. Substituir a dependência de painel somente após provar montagem autônoma, sem importar a árvore do layout. Os nomes recebidos pela composição ficam no [inventário de origem](https://github.com/Appmite/Appmite/blob/dev/docs/fronteiras.md).

## C1, C2, C4 e C5 globais

| Cenário e estímulo | Resultado exigido | Falha discriminante |
|---|---|---|
| Dois formulários A e B, rótulo associado a B fora dele | Ativar o controle de B uma vez e preservar o nome. | Resolver pelo vizinho A ou duplicar a ação. |
| Ação auxiliar, comando de envio e reset separados | Apenas o submissor escolhido entra com o par nome/valor aplicável. Reset restaura o padrão, inclusive seleção. | Enviar por abrir o menu, manter erro obsoleto ou iniciar dois pedidos. |
| Abrir MenuX em modo controlado, hospedeiro rejeita | Comunicar intenção uma vez e refletir apenas estado confirmado. Sem controlador, aceitar alteração local válida. | Painel e anúncio de expansão discordam. |
| Abrir submenu em RTL, desabilitar primeiro item e remover o ativo | Mover ao habilitado lógico e voltar por nível com Escape. Na remoção do acionador voltar ao contexto sobrevivente. | Roubar foco da segunda instância. |
| Seleção múltipla com entradas homônimas | Comparar lista ordenada de valores com HTML de referência, inclusive vazio e desabilitado. | Perder repetições ao converter a mapa simples. |
| Busca com entrada composta e resposta tardia | Só confirmar seleção atual, preservar edição e distinguir consulta sem resultado de falha. | Submeter texto transitório ou seleção obsoleta. |
| Grupo misto, origem desabilitada e dependente condicional | Separar estado visual indeterminado do valor enviado. Comparar validação e reset com referência nativa. | Enviar seleção fictícia ou invalidar campo indisponível. |

## C3, C6, C7 e C8 globais

Para ButtonX cruzar presença ou ausência de legenda, ícones à esquerda e direita, compacto, tipo de ação, tamanho e disponibilidade. Incluir entrada sem representação como negativo. Para MenuX cruzar painel horizontal ou suspenso, lista vazia, simples e aninhada, abertura controlada ou própria, alinhamentos, seleção e fechamento. Repetir juntos e isolados, nos quatro contextos de G5, em espaço reduzido, com zoom, toque, teclado, contraste forçado e redução de movimento. O texto deve continuar descobrível sem depender de hover.

Usar os [quadros de conjunto](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/README.md) para ocupar regiões. Após aprovação da fase de conjunto, criar as vistas individuais, ligar cada transição à linha aplicável e registrar divergências. Para ícones, Web Awesome, Zag.js e DaisyUI, remover cada opcional e verificar ativação, foco, nome e CSS. Registrar bytes e efeitos de cada entrada incluindo o painel. A [fila de capacidades avançadas](https://github.com/Appmite/RCF-transversal/blob/dev/INVENTARIO.md) permanece separada da caracterização destas duas peças.

Consultar o [inventário local de ButtonX e MenuX](inventario.md) para tipos, valores omitidos, efeitos no formulário e casos de migração.
