# Inventário de controles · revisão 03

Caracterização dos módulos preservados, sem declarar uma API publicada. A nomenclatura do perfil Preact permite comparar a futura migração. Propriedade sem valor mostrado na coluna de entrada não recebe padrão na desestruturação. Tipo herdado, validação, valor calculado e efeito observado precisam ser lidos separadamente.

## Método e alcance

No [grafo de origem](https://github.com/Appmite/Appmite/tree/7f70442/src/scripts/components), usar TypeScript 5.9.3 em memória para ler cada TSX, localizar declarações exportadas, o primeiro argumento da função de mesmo nome e as chaves de variants das chamadas tv. Os tipos abaixo são transcrições de referência, sem corpo de função. As opções de estilos incluem chaves internas e não ampliam o contrato público.

Usar o [ensaio DOM](https://github.com/Appmite/Appmite/blob/dev/docs/ensaio-dom.md) com os dez módulos reexportados da mesma entrada virtual. Montar cada combinação em uma div nova, registrar a sequência de tag e className de todos os elementos descendentes em ordem documental e desmontar. Assinatura é essa sequência completa, sem valores de formulário ou outros atributos. Zero exceções de montagem no recorte de 43 casos deste titular. A contagem de assinaturas distintas não mede aparência, acessibilidade, comportamento nem paridade sem JS. Referências numéricas remetem à [revisão visual 02](https://github.com/Appmite/Appmite/blob/dev/docs/prototipos/estudio/README.md).

## ButtonX

Ação ou associação a um controle. [Fonte](./src/scripts/components/ButtonX/ButtonX.tsx) · Quadros 01, 04, 05.

`export type TBTBIcon = { left?: IconProp; right?: IconProp; };`

`export type TButtonX = Omit<JSX.HTMLAttributes<HTMLLabelElement>, 'className'> & VariantProps<typeof buttonVariants> & { icon?: string | IconProp | TBTBIcon; ariaLabel?: string; htmlFor?: string; escopo?: string; className?: string | (() => string) | undefined; } & TCaption;`

**Entrada da função** — `caption`, `label`, `icon`, `ariaLabel`, `htmlFor`, `escopo`, `center = true`, `compact = false`, `size = 'md'`, `className`, `...props`.

**buttonVariants** — size (xs, sm, md, lg) · compact (true) · center (true) · hasLeftIcon (true) · hasRightIcon (true) · hasCaption (true).

16 combinações de tamanho, compact e center com caption Um, sem ícone. Oito assinaturas. Sem ícones, shouldCenter força a centralização mesmo com center falso.

Comparar nome, acionamento, alinhamento e envolvimento em formulário separadamente para comando, link e rótulo. As flags de presença de ícones e legenda são calculadas na função.

## MenuX

Abertura e navegação de opções. [Fonte](./src/scripts/components/MenuX/MenuX.tsx) · Quadros 02, 18.

`export interface IMenuX extends Omit<TButtonX, 'htmlFor'>, VariantProps<typeof variants> { itens: TItemX[]; checked?: boolean; navClass?: string | (() => string); menuAlign?: 'left' | 'center' | 'right'; variant?: 'dropdown' | 'vertical' | 'horizontal'; className?: string | (() => string); }`

**Entrada da função** — `escopo = 'global_menu'`, `itens`, `checked`, `navClass`, `menuAlign = 'left'`, `variant = 'dropdown'`, `className`, `...props`.

**variants** — variant (dropdown, vertical, horizontal) · menuAlign (left, center, right).

**menuContentVariants** — variant (dropdown, vertical, horizontal).

27 combinações de variant, menuAlign e checked verdadeiro, falso ou omitido. Um item de kind button e caption Um. Dezoito assinaturas. A marcação inicial do radio coincidiu com os dois valores explícitos. Em nove omissões também iniciou marcada.

O contrato precisa distinguir ausência de valor, estado interno e valor controlado. O estado do radio não é prova de visibilidade. Testar submenu, fechamento e envio de dados.

## Omissão de checked e escopo

Repetir o [ensaio de formulário](ENSAIO-FORMULARIO.md) com dois menus novos e omitir checked nos dois. Antes de qualquer interação os radios do mesmo escopo ficaram desmarcado e marcado, com o par global_menu = on. Usando escopos a e b, ambos ficaram marcados e o formulário incluiu a = on e b = on. Separar o escopo corrige a disputa de seleção no recorte. Permanece o efeito sobre o envio. O ensaio anterior usava a marcação serializada, que não preservou o estado corrente observado no DOM vivo. Não confundir valor de propriedade em execução com atributo presente no HTML.

A montagem ocorreu com os módulos da origem, pois o [grupo estrutural](https://github.com/Appmite/Appmite/blob/dev/docs/inventario.md) ainda pertence ao layout. A prova de autonomia continua pendente.
