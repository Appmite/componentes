# Componentes do AppmiteUI

**Revisão visual do conjunto** · [Caderno navegável em PDF](docs/prototipos/conjunto/Conjunto.pdf) · [60 pranchas editáveis](docs/prototipos/conjunto/README.md) · [Localizar um ID](docs/prototipos/conjunto/INDICE.md) · [Decisões por operação](DECISOES.md) · [Campos com ajuda e seleção com ícones](CAMPOS-COMPOSTOS.md).

Para planejar uma tarefa, escolha o nome no [catálogo](CATALOGO.md) e abra a ficha. As [especificações de cada ID](especificacoes/README.md) descrevem opções, estados, risco técnico, problema de uso e alternativa sem script. A comparação expandida identifica as fontes das opções. Consulte os [relatos de problemas](especificacoes/CASOS.md) e as [capacidades incluídas sem edição Pro](especificacoes/AMPLIADO.md).

O [catálogo de implementação futura](CATALOGO.md) reúne **180 componentes**, dos quais 42 são essenciais, 73 básicos e 65 avançados. Consulte [nomes equivalentes e diferenças por fornecedor](ORIGENS.md) ou filtre o [índice tabulado](correspondencias.tsv) por fonte ou ID. Nenhum item foi homologado para distribuição por esta revisão.

## Migração dos controles

O [acervo Sass e a prova de isolamento](acervo/6c4449e/README.md) complementam os quatro módulos abaixo. O [estudo de formulário em 320 px](docs/prototipos/ampliacao/README.md) pertence a este repositório. O Appmite conserva a avaliação da composição inteira.

Os arquivos SCSS e TSX de [ButtonX](src/scripts/components/ButtonX) e [MenuX](src/scripts/components/MenuX) foram recebidos integralmente da [revisão de origem](https://github.com/Appmite/Appmite/tree/833d3ede165c257dd565c5d20f7b0f0db75409dd/src/scripts/components). O histórico anterior permanece consultável nos commits 6c4449e e 9b5e633 do Appmite. Este repositório passa a ser o titular dos dois controles.

| Arquivo | Blob Git de origem |
|---|---|
| ButtonX.scss | cafc81cf696666dd60f58d95f128991caeb9e35f |
| ButtonX.tsx | 0a7d09f6c785129ab0f222f77adf299776b050c1 |
| MenuX.scss | 3341b53ce697bc941f61f7bdec81ffcdcd9727f7 |
| MenuX.tsx | ee3e435eb8201a4c56dd0cb24b72feabd27e65b1 |

**Estado de consumo** — acervo migrado, ainda sem pacote autônomo. A origem preserva os caminhos usados pelo perfil atual. MenuX importa NavIcon, que importa os dois controles. O acervo também depende de Preact, aliases de jcemTS, auxiliares de classes e Font Awesome. Copiar NavIcon para cá duplicaria a autoridade do layout. Antes do corte, separar o contrato do painel, resolver dependências opcionais e provar instalação isolada, integração, aliases, temas, acessibilidade e ausência de regressão. Em caso de divergência, manter o consumidor na revisão de origem. Não editar as duas cópias em paralelo.

O [estudo das folhas SCSS](ESTUDO.md) apresenta os tamanhos reais de MenuX e o bloqueio de compilação de ButtonX já presente na origem.

Consultar o [RCF especializado](RCF.md) e a [matriz das issues e frentes de trabalho](https://github.com/Appmite/RCF-transversal/blob/dev/IMPACTO.md).

## Autoria

JeanCarloEM

## Repositório

[Appmite/componentes](https://github.com/Appmite/componentes)

## Planejamento comum

[Reutilização de atributos, comportamento e estilo](REUTILIZACAO.md) · [Matriz dos 180 componentes](MATRIZ-REUSO.md)

## Licença

[Mozilla Public License 2.0](LICENSE)
