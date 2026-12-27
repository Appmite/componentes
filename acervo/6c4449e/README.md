# Dependências históricas de ButtonX

A primeira versão de [ButtonX.scss](../../src/scripts/components/ButtonX/ButtonX.scss) tem o mesmo blob da folha transferida. Reconstrução da cadeia de [6c4449e](https://github.com/Appmite/Appmite/tree/6c4449eebc0e096111ee8986b5cdd2c4836a101d/src/scss) fora da resolução de módulos e da distribuição. A exclusão de variables em c7b5a62 não deve ser revertida automaticamente.

| Parcial | Objeto Git original | Destino e efeito |
|---|---|---|
| [common](../../src/scss/_common.scss) | 0a222204a77c9e07c1fa139f592594d1a2837c6b | Dependência direta ainda presente em Appmite 31f1ea8. Define o mixin btb. Zero bytes CSS isoladamente. |
| [variables](scss/_variables.scss) | fe97379b6f908be629288adf7ba6433f8a621310 | Inclui themes. Mistura dimensões de cabeçalho e rodapé com espaçamento. |
| [themes](scss/_themes.scss) | d391a81a8986f5efef56301c485c69817ce42415 | Inclui cores. Emite :root, .theme-light e .theme-dark. |
| [cores](scss/_cores.scss) | 5438890368b96d2b5abadacc570ab67b24a1595f | Dependência de themes. Não é uma nova paleta oficial. |

## Experimento de isolamento

1. Com Dart Sass 1.93.2 e compressão, compilar a entrada ButtonX.scss em ambas as árvores. Ambas param no primeiro uso de variables. Manter a falha visível no inventário.
2. Em pasta temporária isolada, preservar o caminho relativo da entrada e reunir os quatro parciais em src/scss. Comparar a saída da entrada com a compilação isolada de themes. Igualdade byte a byte, 986 bytes em cada caso. Nenhum estilo exclusivo de botão. A regra de label está vazia. A [semântica de @use](https://sass-lang.com/documentation/at-rules/use/) inclui o CSS carregado mesmo sem uso explícito de uma variável.
3. Em página vazia offline no Chrome 159, declarar --color-text como #753201 na raiz e usá-la na cor de um aside alheio. Incluir depois o resultado da reconstrução. A cor computada passou de rgb(117, 50, 1) para rgb(17, 24, 39). Nenhum controle foi montado.

**Decisão** — conservar a cadeia histórica inteira para reprodução, sem acrescentar o arquivo removido ao caminho ativo nem exportar o acervo. O mixin desativa o contorno no foco. Qualquer uso futuro exige prova de indicador substituto inclusive em cores forçadas. Para o corte, exigir compilação independente com dependências declaradas e estilos externos invariantes nas duas ordens de carga. A recuperação de fontes não resolve a dependência circular do painel.
