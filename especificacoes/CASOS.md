# Falhas relatadas e provas de regressão

Doze relatos ou pedidos dos próprios rastreadores públicos de projeto, consultados em 27/12/2026 UTC. As condições de origem variam por navegador e versão. A situação da issue não confirma sua reprodução nas versões do acervo nem um defeito do Appmite. O que se incorpora ao projeto é o cenário de verificação. Repetir com a configuração mínima, com o componente integrado e após remoção do adaptador.

## Relato 2949

[webawesome #2949](https://github.com/shoelace-style/webawesome/issues/2949) · aberto na coleta · B023, B024

Uma etiqueta usada como filtro não podia ser operada de forma independente por teclado.

**Prova exigida** — Distinguir texto passivo, seleção e remoção. Ativar cada intenção por teclado e verificar uma única mudança, inclusive sem grupo externo.

## Relato 2409

[webawesome #2409](https://github.com/shoelace-style/webawesome/issues/2409) · aberto na coleta · B014, E003

Um toque lento com pequeno deslocamento no iOS em modo instalado podia deixar a opção sem ação.

**Prova exigida** — Comparar toque curto, longo, leve desvio e rolagem real. Executar uma vez quando houver escolha, nunca ao cancelar gesto.

## Relato 10326

[react-spectrum #10326](https://github.com/adobe/react-spectrum/issues/10326) · aberto na coleta · E025, B018, B021

O foco virtual se atualizava sem que VoiceOver anunciasse a opção.

**Prova exigida** — Testar a sequência falada ao navegar com setas. Não aprovar apenas pela alteração de aria-activedescendant.

## Relato 11097

[react-spectrum #11097](https://github.com/adobe/react-spectrum/issues/11097) · aberto na coleta · B020, E025, B022

O relato descreve ausência de anúncio de seleção, remoção e quantidade no uso múltiplo.

**Prova exigida** — Selecionar duas, retirar uma e limpar. Conferir anúncio inteligível de operação e total sem eco de etiqueta.

## Relato 2117

[shoelace #2117](https://github.com/shoelace-style/shoelace/issues/2117) · encerrado na coleta · E016, E019, E024

Preenchimento automático do Edge em um campo afetava o seletor vizinho.

**Prova exigida** — Repetir em página servida, preencher pelo navegador e restaurar. Conferir seleção, eventos e dados dos dois controles.

## Relato 3625

[zag #3625](https://github.com/chakra-ui/zag/issues/3625) · encerrado na coleta · E024, E025, B044, A035

A opção destacada ficava fora da parte visível ao envolver a lista em outra região de rolagem.

**Prova exigida** — Atravessar a janela visível usando setas. Conferir se o proprietário real da rolagem revela a opção incluindo item virtual.

## Relato 31620

[ionic-framework #31620](https://github.com/ionic-team/ionic-framework/issues/31620) · aberto na coleta · E004, B012, A065

A abertura do painel lateral podia focar o contêiner externo e o fechamento não recuperava o acionador.

**Prova exigida** — Conferir primeiro destino útil, fechamento por três modalidades e substituição do acionador durante a abertura.

## Relato 27493

[ionic-framework #27493](https://github.com/ionic-team/ionic-framework/issues/27493) · aberto na coleta · A003, E019, B012

Em uma folha modal, ajustes de rolagem do navegador e do componente podiam interferir entre si.

**Prova exigida** — Abrir teclado virtual no último campo. Verificar um único reposicionamento útil e restaurar posição ao recolher a folha.

## Relato 8270

[mantine #8270](https://github.com/mantinedev/mantine/issues/8270) · encerrado na coleta · E029, E030, B029, B030

O calendário de dezembro de 1981 foi relatado como incompleto em uma combinação específica.

**Prova exigida** — Gerar o mês completo em vários fusos e conferir cada um dos 31 dias, o deslocamento inicial e o intervalo com janeiro. Não presumir a causa do relato.

## Relato 59485

[ant-design #59485](https://github.com/ant-design/ant-design/issues/59485) · aberto na coleta · E015, A033

Pedido para tornar estilizados por contrato os contêineres criados ao fixar o cabeçalho da tabela.

**Prova exigida** — Comparar a mesma configuração com cabeçalho comum e fixo. Área rolável, contraste e foco devem continuar personalizáveis sem seletor privado.

## Relato 36315

[fluentui #36315](https://github.com/microsoft/fluentui/issues/36315) · encerrado na coleta · E003, A005, A065

Escape em menu aninhado podia também abandonar o grupo de foco externo.

**Prova exigida** — Abrir um menu em diálogo, pressionar Escape uma vez e verificar diálogo ativo e foco no acionador. Segundo Escape atua no diálogo.

## Relato 37379

[fluentui #37379](https://github.com/microsoft/fluentui/issues/37379) · aberto na coleta · B013, B005, A065

Escape com foco no próprio acionador do painel podia devolver o foco ao grupo além do necessário.

**Prova exigida** — Repetir com foco dentro do painel e no acionador. Conferir que o primeiro Escape não muda de grupo nem desfaz a seleção.

## Contraprovas já observadas no projeto

O [ensaio do formulário](../ENSAIO-FORMULARIO.md) registra efeito de menus no grupo e nos dados enviados. Repetir E001, E003, E016 e E027 com dois grupos e sem script. O [ensaio da folha histórica](../acervo/6c4449e/README.md) registra efeito sobre um vizinho. Comparar folha isolada e conjunto nas duas ordens com os mesmos valores do hospedeiro. A [contraprova dos desenhos](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/ampliacao/README.md) mostra o custo de ampliar texto em geometria fixa. Não usar sucesso visual isolado para substituir essas provas.

## Variações e regressões identificadas em notas de versão

As notas identificam dimensões que uma lista de propriedades não captura. Exigir os casos abaixo nos IDs vinculados, sem atribuir ao fornecedor atual o defeito histórico.

| Fonte e itens | Variação de ensaio | Resultado exigido |
|---|---|---|
| [Web Awesome 3.16.0](https://github.com/shoelace-style/webawesome/releases/tag/v3.16.0) · E024, B034 | Desabilitar durante a escolha de opção ou edição de cor, por teclado e ponteiro. Reabrir a lista rapidamente. | Nenhuma mudança após desabilitar. A animação anterior não pode concluir na nova abertura nem criar seleção residual. |
| Mesma versão · E008, E034, A060 | Usar símbolo de coleção SVG, desconectar e reconectar dica em transição e hidratar indicador numérico. | Área reservada de ícone continua proporcional. Dica reflete só a intenção atual. O valor final lido independe da animação. |
| [React Aria Components 1.23.0](https://github.com/adobe/react-spectrum/releases/tag/react-aria-components%401.23.0) · B031, B032, A034, A038, A065 | Permitir edição exata do valor deslizante, arraste só pela alça, notificação de foco por item e retorno configurável de foco. | Campo e alça preservam o mesmo valor. Selecionar texto do item não inicia arraste. Informar chave focada uma vez. Se o destino de retorno sumir, usar vizinho válido. |
| Mesma versão · A012, A056 | Andar entre etapas com tarefas simultâneas pendentes ou parcialmente falhas. | Estado da tarefa e permissão de avançar são independentes. A etapa não sobrescreve o histórico de progresso. |
| [Ant Design 6.7.5](https://github.com/ant-design/ant-design/releases/tag/6.7.5) · E020, E021, B004, B021, B027, A019 | Repetir configuração de tamanho, indisponibilidade, variante e estado por herança e por valor local. | A função de personalização recebe a configuração efetiva, inclusive nas subpartes. A aparência observada não contradiz disponibilidade. |
| Mesma versão · E015, B024, A033 | Manter chaves de linhas não carregadas, filtrar por zero e falso, mover coluna de índice zero e ordenar reutilizando a mesma configuração de cabeçalho. | Sem falha ao retornar à página. Manter seleção, identidade e filtro. Uma intenção de ordenar resulta numa única notificação efetiva, sem alterar a entrada. |
