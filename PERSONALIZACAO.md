# Personalização visual por componente

Para obter o nome CSS, partir dos [vínculos por ID](VARIAVEIS.md) e consultar o [registro de valores e escopos](https://github.com/Appmite/RCF-transversal/blob/dev/VARIAVEIS.md). Esses nomes são normativos para o planejamento. A comprovação em versão distribuída continua obrigatória e a ficha restringe as partes habilitadas.

Anexo obrigatório de [C1.1](RCF.md). Aplicar [G5 e a norma de temas](https://github.com/Appmite/RCF-transversal/blob/dev/TEMAS.md), a [família visual do ID](MATRIZ-REUSO.md) e o bloco **Personalização** da [ficha funcional](especificacoes/README.md). A ficha é a fonte das permissões por parte. O [catálogo](CATALOGO.md) leva diretamente a cada ID. São requisitos de projeto. Nenhum seletor, variável, parte implementada ou compatibilidade comercial está sendo anunciado.

## Alcance no catálogo

| Uso | Composição própria em pelo menos uma variante | Até métricas | Sem ajuste direto | Total |
|---|---:|---:|---:|---:|
| Essenciais | 34 | 8 | 0 | 42 |
| Básicos | 60 | 12 | 1 | 73 |
| Avançados | 56 | 7 | 2 | 65 |
| Total | 150 | 27 | 3 | 180 |

Os 177 itens com superfície ajustável recebem paleta e métricas. Destes, 150 também admitem um arranjo pleno nas condições da ficha. Os outros 27 mantêm a mesma estrutura mesmo em um tema pleno. Os três itens de acesso não oferecem nenhuma parte decorativa própria. Todos os 180 devem funcionar nos três níveis.

## Como decidir um ajuste

1. Identificar o ID, a variante, o formato e a parte efetivamente fornecida. Incluir complementos de [escopo ampliado](especificacoes/AMPLIADO.md). A lista é fechada. A ausência de uma propriedade mantém a decisão com o produtor. Uma parte opcional só participa se já existir. Não criar conteúdo, regiões, ícones ou ações para satisfazer um tema.
2. Ler a linha **Simples** como mapa de consumidores de cor. **Avançado** acrescenta somente as métricas indicadas e os ajustes comuns abaixo. **Pleno** acrescenta apenas a composição indicada. Cada nível herda os anteriores. “Sem acréscimo” mantém o limite anterior. “Sem ajuste” no primeiro nível protege o item desde a paleta. Nenhuma dessas expressões libera escolha arbitrária.
3. Aplicar a linha **Preservar** como teste de recusa específico em todos os níveis, junto aos estados, riscos, opções e provas da ficha. Uma opção funcional não vira personalização por aparecer no desenho. Em falta de parte compatível, conservar a base e registrar a necessidade no ID antes de revisar a estrutura.
4. Em composição, o pai governa os encaixes e a distância entre eles. O filho conserva sua ficha, inclusive dentro de painel, formulário ou grade. Um botão dentro de diálogo recebe a paleta compartilhada. A coluna de ações pertence ao diálogo e a distância entre ícone e legenda pertence ao botão. O nível da folha é o maior exigido por qualquer ajuste, incluindo condições responsivas e ambos os modos. Um arquivo pleno não amplia os direitos de uma parte simples.

## Duas bases e terceiros

| Contexto | Responsabilidade | Consequência para cada ficha |
|---|---|---|
| Linha, claro e escuro | Primeiro padrão de referência, sujeito a aprovação | Resolver todos os papéis, métricas e arranjo de base sem folha adicional. Validar cada restrição ao trocar de modo. |
| Acervo, claro e escuro | Segundo padrão de referência, sujeito a aprovação | Prover solução completa e visualmente distinta sob o mesmo contrato. Não exigir a presença de Linha para completar valores. |
| Identidade externa simples | Um arquivo CSS separado por identidade e versão, fora do projeto, com os dois modos | Escolher uma base compatível. Substituir apenas as cores semânticas desejadas. Conservar sua geometria integral. |
| Identidade externa avançada | Mesma entrega externa | Herdar a paleta resolvida e substituir as métricas necessárias. Manter a divisão em regiões da base. |
| Identidade externa plena | Mesma entrega externa e revisão de estrutura compatível | Redistribuir somente as partes liberadas. Prever retorno integral à composição da base quando a folha falhar ou for retirada. |

Os dois padrões precisam respeitar a mesma lista de permissões ao variar entre si. Os fundamentos privados do produto, comuns às bases, ficam fora da autoria. Nenhuma autorização depende de o item ser essencial, básico ou avançado. Omissão em cada modo resolve na base escolhida daquele modo. Proibir dependência entre extensões. A troca claro/escuro preserva geometria, tipografia, conteúdo e interação, ressalvada exceção de acessibilidade comprovada sob G5. Arquivos adicionais não entram no repositório, nos exemplos, no pacote ou no CDN da organização.

## Leitura das propriedades

**Simples.** Cada substantivo indica a cor da parte descrita, quando presente e pintável pelo produto. Usar as funções de sistema de [§4](https://github.com/Appmite/RCF-transversal/blob/dev/TEMAS.md), sem seletores locais. Para superfícies, campos, pistas e painéis ler o fundo. Para texto, marca, ícone, linha e contorno ler a tinta. Para ação, escolha, mensagem e destaque ler o par conteúdo e fundo e o contorno pertinente. A indicação de um estado abrange somente sua representação confirmada. Um mesmo papel afeta todos os seus consumidores. Não substituir dados como cor escolhida, fotografia, marca multicolorida ou cor autoral de documento.

**Avançado.** Associar cada métrica à parte nomeada. Sem qualificador vale para a superfície própria do item. Dimensões são preferências limitadas pelo conteúdo, alvo mínimo, configuração explícita e espaço disponível. O tema não altera limites funcionais, pontos de disparo, quantidade de itens, formato de valor ou política de visibilidade.

| Termo na ficha | Propriedade permitida e domínio | Limite |
|---|---|---|
| Respiro, intervalo, recuo, margem, afastamento | Espaço interno, entre partes ou externo conforme indicado, em comprimento relativo não negativo | Direções lógicas. Nunca compensar por sobreposição ou invadir a área segura. |
| Altura, largura, lado, caixa, medida, diâmetro, tamanho | Dimensão visual, mínima ou preferida conforme indicado, em unidade relativa positiva, fração disponível ou limite intrínseco | Conservar proporções funcionais. Largura visual de traço ou alça não define o alvo. |
| Borda, contorno, divisor, traço, aro, grade, raio | Espessura ou raio em comprimento relativo não negativo | Espessura externa e interna independentes, uma linha por aresta. Zero apenas se dispensável. Reservar o maior estado sem salto. |
| Escala, peso, entrelinha, família, alinhamento | Tamanho relativo, peso disponível, fator positivo de linha, família local com reserva, alinhamento lógico dentro do encaixe | Texto real, ampliável e legível. Preservar números, direção, idioma, ordem e títulos. |
| Elevação, sombra | Preset de sombra da escala de superfície, com cor por função | Sem interferir na pilha modal, rolagem, foco ou colisão. |
| Duração, ciclo visual | Tempo não negativo do efeito decorativo indicado, com alternativa estática equivalente | Nenhum relógio de negócio, reprodução, prazo de leitura ou confirmação pertence ao tema. |

**Comuns condicionais.** Onde houver foco visível, simples alcança a cor do anel e avançado sua espessura e afastamento, independentes da borda. Onde houver ação, edição ou escolha, conservar os pares correspondentes a repouso, ponteiro, pressão, leitura, indisponibilidade, espera, seleção e erro que a ficha realmente admitir. Para texto comum usar a escala de leitura herdada. Para controles nativos limitar a personalização à superfície pública suportada, preservando apresentação e operação do sistema onde for dono. Não aplicar estes ajustes a nós apenas assistivos ou privados. Uma representação visível delegada segue a ficha do controle representado.

**Pleno.** Cada disposição autorizada admite proporções, áreas, quebra, empilhamento e adaptação ao contêiner estritamente dentro daquela disposição. Preferir o fluxo de origem em largura insuficiente. Sem alteração de HTML, papel, conteúdo, ordem significativa, direção de teclas, foco, gesto, rolagem funcional ou estado. Um grupo de ações não concede licença para inverter confirmar e cancelar. Uma parte desenhada pelo navegador ou por terceiro não se torna pública.

Quando a ficha admite uma redistribuição interna de conteúdo fornecido pelo consumidor, como em B013, B014, A010, A019 e A035, exigir ao menos duas regiões públicas identificadas pelo produtor na variante. Só distribuir suas caixas externas. Uma única região indivisível mantém o limite avançado. No caso de A035 exigir também que a dimensão final continue válida para a janela medida. Nunca deduzir regiões pela posição dos descendentes.

### Decisões que podem parecer equivalentes

| Pedido | Nível mínimo e titular | Caso de recusa |
|---|---|---|
| Ajustar o contorno de E019 e E020 | Cor da borda de controle em simples. Espessura de família em avançado. | Fazer o campo crescer quando inválido ou apagar o anel de foco. |
| Mudar o espaço de E001 | Intervalo fixo da escala em avançado. Redistribuição proporcional das áreas disponíveis em pleno. | Inverter ícones ou deslocar a legenda ao aparecer a espera. |
| Reorganizar E025 com E017 | O rótulo lateral pertence a E017. A faixa com etiquetas pertence a E025. Ambos exigem pleno. | Tratar o painel deslocado como um novo tema ou ocultar a falha da busca. |
| Redesenhar uma tabela | A largura do traço interno em E015 e A033 é avançada. As faixas de filtro e paginação de A033 são plenas. | Acrescentar edição a E015, esconder colunas ou mudar a ordenação em A033. |
| Ajustar gráficos e seletores de cor | Séries em A053 admitem cores semânticas simples. Em A026 a tinta do aro é simples e sua espessura é avançada. | Aplicar a paleta do gráfico ao plano de valores de A026 ou à amostra de B035. |
| Revelar instrução ao foco | E042 admite cores e métricas próprias. A revelação de B069 é responsabilidade do produto em todos os níveis. | Tornar B069, A062 ou A065 um alvo de decoração. Alterar o anel do controle visível requer a ficha desse controle. |

## Registro e aceite

- Identificar cada decisão pela revisão do contrato, ID, variante, parte, função, estado aplicável e nível mínimo. Resolver titular, herança, tipo, unidade, limites e reserva pela ficha e por este anexo. Registrar o nome de exposição real, versão, consumidores, pares, custo e evidência antes da publicação conforme §3 global. O registro lógico não exige uma variável por ocorrência. Reusar função de sistema, depois família e só abrir exceção local com prova de necessidade independente.
- Verificar os quatro contextos internos por ID, inclusive partes omitidas e estados simultâneos. Para cada base declarada compatível com uma extensão, repetir em claro e escuro a menor alteração permitida, uma tentativa além do limite, uma omissão e a retirada. Onde não houver acréscimo, comprovar que a geometria ou a parte protegida continua igual. Recusar a combinação incompatível antes da ativação. CSS arbitrário do consumidor não é isolado por esta norma.
- Exercitar a ressalva individual antes, durante e depois da troca, com as provas G3–G5 de teclado, toque, contraste, cores forçadas, movimento reduzido, texto longo, zoom, RTL, painel deslocado, escopos aninhados e largura estreita. Comparar DOM, leitura, valores e foco. Registrar versão, parte e estado, modo, resultado observado, falha e retorno.
- Medir em [G6](https://github.com/Appmite/RCF-transversal/blob/dev/OTIMIZACAO.md) custo de item isolado, família e conjunto, separando a folha opcional escolhida. Não gerar combinações de ID, modo e estado por antecipação. Não remover uma leitura pública alcançável por faltar a folha no build. Reter o último perfil compatível se houver regressão. Nenhum desses ensaios de produto é dado como concluído pela ficha.
