# Dos catálogos de referência aos componentes do AppmiteUI

A [lista de destino](CATALOGO.md) consolida 1185 registros de 17 recortes. Destes, 1005 remetem a 180 componentes e 180 ficaram classificados fora da contagem. Um registro é um nome observado em uma fonte, inclusive subpartes. Os recortes W e P distinguem edições de Web Awesome. Adobe Spectrum e React Aria compartilham ecossistema. A quantidade de fontes não mede participação de mercado.

Consultar [versões, integridade e condições de uso](https://github.com/Appmite/RCF-transversal/blob/dev/ACERVO.md), [índice de origem e escopo comercial](https://github.com/Appmite/RCF-transversal/blob/dev/INVENTARIO.md) e [correspondências por linha](correspondencias.tsv). O TSV tem quatro colunas em UTF-8 separadas por tabulação. A chave é fonte e entrada. Um destino alfanumérico remete ao catálogo. Cada outra linha tem uma justificativa de fronteira.

| Fonte e versão | Registros | Vinculados | IDs distintos | Só nesta fonte | Critério de inspeção |
|---|---:|---:|---:|---:|---|
| W · [Web Awesome](https://webawesome.com/docs/components/) 3.16.0 | 81 | 76 | 61 | 4 | Módulos dist/components/N/N.js |
| P · [Web Awesome Pro](https://webawesome.com/pro) diretório | 18 | 18 | 10 | 4 | Itens com selo Pro registrados no inventário. Sem código privado |
| S · [Adobe React Spectrum](https://react-spectrum.adobe.com/v3/index.html) 3.47.8 | 127 | 70 | 60 | 1 | Entradas dist/exports/N.cjs. Entradas privadas segregadas |
| R · [React Aria Components](https://react-aria.adobe.com/) 1.23.0 | 85 | 66 | 58 | 3 | Declarações dist/types/exports |
| M · [Material Web](https://material-web.dev/components/button/) 2.5.0 | 47 | 40 | 18 | 0 | JavaScript no primeiro nível de cada pasta |
| T · [Tailwind Plus Elements](https://tailwindcss.com/plus) 1.0.22 | 24 | 22 | 10 | 0 | Identificadores el- em dist/index.cjs, sem o prefixo. Biblioteca de blocos restrita |
| D · [DaisyUI](https://daisyui.com/components/) 5.8.3 | 61 | 56 | 52 | 5 | components/N.css |
| Z · [Zag.js](https://zagjs.com/components/react/menu) diretório | 54 | 53 | 51 | 2 | Navegação pública de Accordion a Tree View. Pacote local de menu 1.49.5 |
| H · [Shoelace](https://shoelace.style/components/dropdown) 2.20.1 | 58 | 55 | 43 | 0 | Módulos dist/components/N/N.js |
| K · [42 UI Kit](https://www.npmjs.com/package/@42-central/ui-react/v/0.33.2) 0.33.2 | 108 | 101 | 83 | 8 | Pastas dist/components, sem copiar fontes de uso restrito |
| I · [Ionic Core](https://ionicframework.com/docs/components) 9.1.2 | 97 | 81 | 45 | 8 | Pastas dist/collection/components |
| N · [Mantine Core](https://mantine.dev/core/button/) 9.9.2 | 128 | 113 | 92 | 6 | Pastas lib/components |
| F · [PatternFly React Core](https://www.patternfly.org/components/all-components/) 6.7.0 | 81 | 74 | 62 | 4 | Pastas dist/esm/components |
| A · [Ant Design](https://ant.design/components/table/) 6.7.5 | 84 | 71 | 68 | 3 | es/N/index.d.ts mais quatro subcontroles de Input e o caso Table.EditableCells do manual |
| U · [Timeless UI](https://www.npmjs.com/package/@timelessui/components/v/0.2.0) 0.2.0 | 43 | 41 | 39 | 0 | Folhas dist/css/core. Conferência de range-field.d.ts |
| X · [Snice](https://www.npmjs.com/package/snice/v/7.11.0) 7.11.0 | 12 | 0 | 0 | 0 | Modelos layout-* sem repetir adaptadores |
| L · [Fluent UI React Components](https://fluent2.microsoft.design/components/web/react/core/menu/usage) 9.75.3 | 77 | 68 | 55 | 3 | Famílias @fluentui/react-* em dist/index.d.ts e vinte símbolos selecionados da mesma declaração |

## Método e alcance

Partir de nomes de módulos, declarações, diretórios, seletores ou índice público conforme a coluna de inspeção. Comparar finalidade, entidade operada, gesto, foco, valor, efeito e recuperação. Usar uma referência principal por entrada para não duplicar a contagem. Um vínculo indica uma função a estudar, inclusive uma parte da família, sem certificar paridade. Para nomes semelhantes, validar o significado no contexto. Por exemplo, o [Menu do Ionic](https://ionicframework.com/docs/api/menu) apresenta navegação lateral. Seu [Nav](https://ionicframework.com/docs/api/nav) governa uma pilha de páginas. A entrada de menu do Zag.js descreve comandos. O [LogicButton](https://react-spectrum.adobe.com/v3/LogicButton.html) altera operador booleano e não se resume ao estilo do botão.

No material inspecionado, a declaração de RangeField de Timeless associa dois extremos numéricos. O índice de Input em Ant oferece pesquisa, senha, código e texto longo. O índice do Fluent expõe DataGrid dentro da família de tabelas. Esses recortes exemplificam por que contar diretórios isoladamente perde capacidades. O [grid do W3C](https://www.w3.org/WAI/ARIA/apg/patterns/grid/) orienta a prova de navegação. A [data conhecida](https://webawesome.com/docs/components/known-date/), a [paleta derivada](https://webawesome.com/docs/components/ambiance/) e o [quadro ampliável](https://webawesome.com/docs/components/zoomable-frame/) mostram tarefas bem diferentes sob o mesmo fornecedor.

**Só nesta fonte** significa presença isolada no índice examinado. Há 51 casos assim. Outras edições ou composições podem oferecer a mesma função. O levantamento cobre os recortes indicados, sem presumir acesso a códigos comerciais, todos os submódulos, comportamento executado ou exclusividade de mercado. Todos os 18 nomes Pro têm destino, inclusive as oito variantes de A053. A meta de paridade continua aberta.

- **estrutura** cobre páginas, shells, contêineres, regiões e navegação entre páginas. As composições pertencem ao Appmite ou ao hospedeiro. O mesmo vale para o shell Vaadin, as áreas de Dockview e Lumino, e o posicionamento de GridStack. A015 delimita somente o divisor operável. A014 trata da janela flutuante.
- **aparência** cobre estilos, movimento e temas aplicáveis a outros itens. Bibliotecas de ícones e design tokens são insumos. Não contar cada ícone ou combinação visual.
- **suporte** abrange mecanismos, contexto, provedores, observadores, configuração e auxiliares internos. Adaptadores de framework, bundlers, Storybook e Sandpack permanecem ferramentas e integrações.
- **privado** identifica entrada não pública no caminho observado em Spectrum. Não a promover como API suportada. Não distribuir código, ativos nem blocos comerciais.

## W · Web Awesome

Contadores, datas conhecidas, mídia e quadros ampliáveis.

**Só nesta fonte na amostra** — A023 · Leitor de Markdown, A047 · Quadro incorporado com zoom, A048 · Paleta derivada de mídia, A063 · Seleção de conteúdo alternativo.

**Vínculos** — E001 (button) · E005 (breadcrumb, breadcrumb-item) · E006 (tab, tab-group, tab-panel) · E007 (pagination) · E008 (icon) · E011 (avatar) · E012 (divider) · E013 (card) · E019 (input) · E020 (textarea) · E023 (number-input) · E024 (option, select) · E026 (checkbox) · E027 (radio, radio-group) · E028 (switch) · E029 (known-date) · E032 (dialog) · E033 (details) · E034 (tooltip) · E035 (callout) · E036 (toast, toast-item) · E037 (badge) · E038 (spinner) · E039 (progress-bar, progress-ring) · E040 (skeleton) · B001 (button-group) · B007 (copy-button) · B011 (accordion, accordion-item) · B012 (drawer) · B013 (popover, popup) · B014 (dropdown, dropdown-item) · B016 (step, stepper) · B017 (timeline, timeline-item) · B019 (checkbox-group) · B022 (tag-input) · B023 (tag) · B027 (otp-input) · B028 (time-input) · B031 (slider) · B033 (rating) · B034 (color-picker) · B043 (tree, tree-item) · B044 (scroller) · B045 (carousel, carousel-item) · B046 (lightbox, lightbox-item) · B050 (code-highlighter) · B054 (format-date) · B055 (relative-time) · B056 (format-number) · B057 (format-bytes) · B058 (counter) · B059 (qr-code) · A015 (split-panel) · A023 (markdown) · A043 (comparison) · A044 (animated-image) · A047 (zoomable-frame) · A048 (ambiance) · A050 (include) · A060 (number-ticker) · A063 (random-content).

- aparência — animation.

- suporte — intersection-observer, mutation-observer, resize-observer.

- estrutura — page.

## P · Web Awesome Pro

Editor, vídeo, lista de reprodução e visualização de dados.

**Só nesta fonte na amostra** — A022 · Editor de texto rico, A045 · Reprodutor de vídeo, A046 · Fila de reprodução, A054 · Minigráfico de tendência.

**Vínculos** — E025 (combobox) · E029 (date-input) · E030 (date-picker) · E031 (file-input) · A022 (rich-text-editor) · A033 (data-grid) · A045 (video) · A046 (video-playlist) · A053 (bar-chart, bubble-chart, chart, doughnut-chart, line-chart, pie-chart, polar-area-chart, radar-chart, scatter-chart) · A054 (sparkline).

## S · Adobe React Spectrum

Seleção temporal, canais de cor e lógica booleana.

**Só nesta fonte na amostra** — A032 · Operador de condições.

**Vínculos** — E001 (ActionButton, Button) · E002 (Link) · E003 (ActionMenu, Menu, MenuTrigger) · E005 (Breadcrumbs) · E006 (Tabs) · E008 (Icon) · E009 (Heading, Text) · E010 (Image) · E011 (Avatar) · E012 (Divider) · E015 (TableView) · E016 (Form) · E019 (TextField) · E020 (TextArea) · E021 (SearchField) · E023 (NumberField) · E024 (Picker) · E025 (ComboBox) · E026 (Checkbox) · E027 (RadioGroup) · E028 (Switch) · E029 (DateField) · E030 (DatePicker) · E031 (FileTrigger) · E032 (Dialog, DialogContainer, DialogTrigger) · E034 (Tooltip) · E035 (InlineAlert) · E036 (Toast) · E037 (Badge) · E039 (ProgressBar, ProgressCircle) · E041 (IllustratedMessage) · B001 (ButtonGroup) · B002 (ToggleButton) · B003 (ActionGroup) · B011 (Accordion) · B015 (AlertDialog) · B018 (ListBox) · B019 (CheckboxGroup) · B023 (TagGroup) · B028 (TimeField) · B029 (Calendar) · B030 (DateRangePicker, RangeCalendar) · B031 (Slider) · B032 (RangeSlider) · B034 (ColorField, ColorPicker) · B035 (ColorSwatch, ColorSwatchPicker) · B036 (DropZone) · B038 (StatusLight) · B039 (Meter) · B041 (ListView) · B042 (LabeledValue) · B043 (TreeView) · B051 (Keyboard) · B064 (ContextualHelp) · B069 (VisuallyHidden) · A001 (ActionBar) · A026 (ColorArea) · A027 (ColorSlider) · A028 (ColorWheel) · A032 (LogicButton).

- estrutura — Content, Flex, Footer, Grid, Header, View, Well.

- suporte — Provider, index, useAsyncList, useCollator, useDateFormatter, useDragAndDrop, useListData, useLocalizedStringFormatter, useNumberFormatter, useTreeData.

- aparência — darkTheme, defaultTheme, lightTheme.

- privado — private/autocomplete/SearchAutocomplete, private/button/ClearButton, private/button/FieldButton, private/card/Card, private/card/CardView, private/card/GalleryLayout, private/card/GridLayout, private/card/WaterfallLayout, private/card/types, private/form/Form, private/icon/Icon, private/icon/Illustration, private/icon/UIIcon, private/label/Field, private/label/HelpText, private/label/Label, private/listbox/ListBoxBase, private/overlays/Modal, private/overlays/OpenTransition, private/overlays/Overlay, private/overlays/Popover, private/overlays/Tray, private/progress/ProgressBarBase, private/provider/Provider, private/slider/SliderBase, private/steplist/StepList, private/textfield/TextFieldBase, private/theme-express/expressTheme, private/utils/BreakpointProvider, private/utils/Slots, private/utils/classNames, private/utils/getWrappedElement, private/utils/styleProps, private/utils/useDOMRef, private/utils/useHasChild, private/utils/useIsMobileDevice, private/utils/useMediaQuery.

## R · React Aria Components

Coleções, foco, virtualização e progresso por tarefa.

**Só nesta fonte na amostra** — A034 · Coleção com navegação em grade, A035 · Coleção virtualizada, A056 · Progresso de tarefas paralelas.

**Vínculos** — E001 (Button) · E002 (Link) · E003 (Menu) · E004 (NavigationTree) · E005 (Breadcrumbs) · E006 (Tabs) · E009 (Heading, Text) · E012 (Separator) · E015 (Table) · E016 (Form) · E017 (FieldError, Label) · E019 (Input, TextField) · E020 (TextArea) · E021 (SearchField) · E023 (NumberField) · E024 (Select) · E025 (ComboBox) · E026 (Checkbox) · E027 (RadioGroup) · E028 (Switch) · E029 (DateField) · E030 (DatePicker) · E031 (FileTrigger) · E032 (Dialog, Modal) · E033 (Disclosure) · E034 (Tooltip) · E036 (Toast) · E039 (ProgressBar) · B002 (ToggleButton) · B003 (ToggleButtonGroup) · B005 (Toolbar) · B011 (DisclosureGroup) · B013 (Popover) · B018 (ListBox) · B019 (CheckboxGroup) · B021 (Autocomplete) · B022 (TokenField) · B023 (TagGroup) · B028 (TimeField) · B029 (Calendar) · B030 (DateRangePicker, RangeCalendar) · B031 (Slider) · B034 (ColorField, ColorPicker) · B035 (ColorSwatch, ColorSwatchPicker) · B036 (DropZone) · B039 (Meter) · B043 (Tree) · B051 (Keyboard) · B069 (VisuallyHidden) · A003 (Sheet) · A010 (PreviewTrigger) · A012 (Wizard) · A026 (ColorArea) · A027 (ColorSlider, ColorThumb) · A028 (ColorWheel) · A034 (GridList) · A035 (Virtualizer) · A056 (ProgressList).

- suporte — Collection, CollectionBuilder, Focusable, I18nProvider, Pressable, SelectionIndicator, composeRenderProps, index, slots, useAsyncList, useDrag, useDragAndDrop, useDrop, useListData, useRenderProps, useTreeData.

- estrutura — Group, Header.

- aparência — SharedElementTransition.

## M · Material Web

Variantes de ênfase, grupos de opções e ação flutuante.

**Só nesta fonte na amostra** — nenhuma família isolada.

**Vínculos** — E001 (elevated-button, filled-button, filled-icon-button, filled-tonal-button, filled-tonal-icon-button, icon-button, outlined-button, outlined-icon-button, text-button) · E003 (menu, menu-item, sub-menu) · E006 (primary-tab, secondary-tab, tabs) · E008 (icon) · E012 (divider) · E014 (list, list-item) · E017 (filled-field, outlined-field) · E019 (filled-text-field, outlined-text-field) · E024 (filled-select, outlined-select, select-option) · E026 (checkbox) · E027 (radio) · E028 (switch) · E032 (dialog) · E039 (circular-progress, linear-progress) · B006 (branded-fab, fab) · B023 (assist-chip, chip-set, input-chip, suggestion-chip) · B024 (filter-chip) · B031 (slider).

- aparência — elevation, md-focus-ring, md-typescale-styles, md-typescale-styles.cssresult, ripple.

- suporte — harness, transform-pseudo-classes.

## T · Tailwind Plus Elements

Comando, prévia, busca e composição declarativa.

**Só nesta fonte na amostra** — nenhuma família isolada.

**Vínculos** — E003 (menu) · E006 (tab-group, tab-list, tab-panels) · E024 (option, options, select, selectedcontent) · E032 (dialog, dialog-backdrop, dialog-panel) · E033 (disclosure) · B007 (copyable) · B013 (popover, popover-group) · B014 (dropdown) · B021 (autocomplete) · A008 (command-group, command-list, command-palette, command-preview, no-results).

- suporte — defaults, top-layer-scrollbar-offset.

## D · DaisyUI

Conversa, molduras de apresentação e troca visual.

**Só nesta fonte na amostra** — B072 · Alternância entre representações, A006 · Navegação por categorias, A007 · Barra de destinos principais, A049 · Conversa, A061 · Moldura de demonstração.

**Vínculos** — E001 (button) · E002 (link) · E004 (menu, navbar) · E005 (breadcrumbs) · E006 (tab) · E011 (avatar) · E012 (divider) · E013 (card) · E014 (list) · E015 (table) · E017 (label, validator) · E018 (fieldset) · E019 (input) · E020 (textarea) · E024 (select) · E026 (checkbox) · E027 (radio) · E028 (toggle) · E031 (fileinput) · E032 (modal) · E033 (collapse) · E034 (tooltip) · E035 (alert) · E036 (toast) · E037 (badge, indicator) · E038 (loading) · E039 (progress, radialprogress) · E040 (skeleton) · B006 (fab) · B012 (drawer) · B014 (dropdown) · B016 (steps) · B017 (timeline) · B024 (filter) · B027 (otp) · B029 (calendar) · B031 (range) · B033 (rating) · B038 (status) · B040 (stat) · B045 (carousel) · B047 (hovergallery) · B051 (kbd) · B058 (countdown) · B070 (hero) · B072 (swap) · A006 (megamenu) · A007 (dock) · A043 (diff) · A049 (chat) · A059 (textrotate) · A061 (mockup).

- aparência — aura, hover3d, mask.

- estrutura — footer, stack.

## Z · Zag.js

Estados de edição, assinatura e menus aninhados.

**Só nesta fonte na amostra** — A020 · Edição no local, A024 · Coleta de traço.

**Vínculos** — E003 (Menu, Menu (Nested)) · E004 (Navigation Menu) · E006 (Tabs) · E007 (Pagination) · E011 (Avatar) · E022 (Password Input) · E023 (Number Input) · E024 (Select) · E025 (Combobox) · E026 (Checkbox) · E027 (Radio Group) · E028 (Switch) · E029 (Date Input Beta) · E030 (Date Picker) · E032 (Dialog) · E033 (Collapsible) · E034 (Tooltip) · E036 (Toast) · E039 (Progress (Linear), Progress (Circular)) · B002 (Toggle) · B003 (Toggle Group) · B004 (Segmented Control) · B007 (Clipboard) · B011 (Accordion) · B012 (Drawer Beta) · B013 (Popover) · B016 (Steps) · B018 (Listbox) · B022 (Tags Input) · B027 (Pin Input) · B031 (Slider) · B032 (Slider (Range)) · B033 (Rating Group) · B034 (ColorPicker) · B037 (File Upload) · B043 (Tree View) · B044 (Scroll Area) · B045 (Carousel) · B058 (Timer) · B059 (QR Code) · A004 (Context Menu) · A010 (Hover Card) · A011 (Tour) · A014 (Floating Panel) · A015 (Splitter) · A016 (Cascade Select Beta) · A020 (Editable) · A024 (Signature Pad) · A025 (Angle Slider) · A042 (Image Cropper) · A059 (Marquee).

- suporte — Presence.

## H · Shoelace

Comparação de mídia e separação entre painel e menu.

**Só nesta fonte na amostra** — nenhuma família isolada.

**Vínculos** — E001 (button, icon-button) · E003 (menu, menu-item, menu-label) · E005 (breadcrumb, breadcrumb-item) · E006 (tab, tab-group, tab-panel) · E008 (icon) · E011 (avatar) · E012 (divider) · E013 (card) · E019 (input) · E020 (textarea) · E024 (option, select) · E026 (checkbox) · E027 (radio, radio-button, radio-group) · E028 (switch) · E032 (dialog) · E033 (details) · E034 (tooltip) · E035 (alert) · E037 (badge) · E038 (spinner) · E039 (progress-bar, progress-ring) · E040 (skeleton) · B001 (button-group) · B007 (copy-button) · B012 (drawer) · B013 (popup) · B014 (dropdown) · B023 (tag) · B031 (range) · B033 (rating) · B034 (color-picker) · B043 (tree, tree-item) · B045 (carousel, carousel-item) · B054 (format-date) · B055 (relative-time) · B056 (format-number) · B057 (format-bytes) · B059 (qr-code) · B069 (visually-hidden) · A015 (split-panel) · A043 (image-comparer) · A044 (animated-image) · A050 (include).

- aparência — animation.

- suporte — mutation-observer, resize-observer.

## K · 42 UI Kit

Captura, prévia de arquivo, agenda, insígnias e calendário de atividade.

**Só nesta fonte na amostra** — B048 · Figura com legenda, B065 · Escolha por cartões, A031 · Agenda, A040 · Prévia de arquivo, A041 · Captura de foto, A055 · Mapa de atividade por data, A058 · Progresso de navegação, A064 · Insígnia de conquista.

**Vínculos** — E001 (action-icon, button) · E002 (anchor, nav-link) · E003 (menu) · E005 (breadcrumb) · E006 (tabs) · E007 (pagination) · E008 (theme-icon) · E009 (prose, text, title) · E010 (image) · E011 (avatar) · E012 (divider) · E013 (card) · E015 (data-table, table) · E017 (field) · E018 (fieldset) · E019 (input, text-input) · E020 (textarea) · E022 (password-input) · E023 (number-input) · E024 (select) · E025 (combobox, combobox-list) · E026 (checkbox) · E027 (radio-group) · E028 (switch) · E030 (date-picker) · E031 (file-trigger) · E032 (modal) · E033 (collapse) · E034 (tooltip) · E035 (alert) · E036 (notification) · E037 (badge, indicator) · E038 (spinner) · E039 (circular-progress, progress) · E040 (skeleton) · E041 (empty-state) · B001 (button-group) · B004 (button-select, segment-group) · B007 (clipboard) · B008 (download-button) · B010 (table-of-contents) · B011 (accordion) · B012 (drawer) · B013 (popover) · B016 (steps) · B017 (timeline) · B020 (button-multi-select, multi-combobox-list, multi-select) · B021 (autocomplete) · B022 (pills-input, tags-input) · B023 (pill) · B025 (phone-input) · B027 (pin-input) · B028 (time-input) · B029 (calendar) · B031 (slider) · B033 (rating) · B037 (file-item, file-queue-summary, file-upload) · B041 (data-list) · B043 (tree) · B044 (scroll-area) · B045 (carousel) · B046 (lightbox) · B047 (gallery) · B048 (figure) · B050 (code, code-block) · B051 (kbd) · B052 (mark) · B065 (choice-card-group) · B073 (aspect-ratio) · A008 (spotlight) · A010 (hover-card) · A011 (tour) · A015 (splitter) · A017 (tree-multi-select, tree-select) · A031 (schedule) · A040 (file-preview) · A041 (camera, photo-capture) · A042 (image-cropper) · A043 (compare) · A053 (chart) · A055 (calendar-heatmap) · A058 (navigation-progress) · A064 (geodesic).

- aparência — ambient-background, theme-script.

- estrutura — app-shell, container, flex, grid.

- suporte — overlays.

## I · Ionic Core

Para B045, slides é uma referência histórica. A [migração oficial](https://ionicframework.com/docs/react/slides) registra a remoção de IonSlides na versão 7. O diretório da coleta não confirma disponibilidade de API.

Seleção por colunas e manipulação de listas por gesto.

**Só nesta fonte na amostra** — B066 · Retorno contextual, A002 · Escolha de ações em folha, A029 · Seletor por colunas móveis, A030 · Data e hora combinadas, A036 · Carregamento incremental, A037 · Atualização por gesto, A038 · Reordenação de itens, A039 · Ações por deslizamento.

**Vínculos** — E001 (button) · E002 (router-link) · E004 (menu, menu-button, menu-toggle) · E005 (breadcrumb, breadcrumbs) · E006 (tab, tab-bar, tab-button, tabs) · E008 (icon) · E009 (note, text, title) · E010 (img, thumbnail) · E011 (avatar) · E013 (card, card-content, card-header, card-subtitle, card-title) · E014 (item, item-divider, item-group, list, list-header) · E017 (label) · E019 (input) · E020 (textarea) · E021 (searchbar) · E022 (input-password-toggle) · E024 (select, select-modal, select-option, select-popover) · E026 (checkbox) · E027 (radio, radio-group) · E028 (toggle) · E032 (modal) · E036 (toast) · E037 (badge) · E038 (loading, spinner) · E039 (progress-bar) · E040 (skeleton-text) · B001 (buttons) · B004 (segment, segment-button, segment-content, segment-view) · B005 (toolbar) · B006 (fab, fab-button, fab-list) · B011 (accordion, accordion-group) · B013 (popover) · B015 (alert) · B023 (chip) · B027 (input-otp) · B031 (range) · B045 (slides) · B066 (back-button) · A002 (action-sheet) · A029 (picker, picker-column, picker-column-option) · A030 (datetime, datetime-button) · A036 (infinite-scroll, infinite-scroll-content) · A037 (refresher, refresher-content) · A038 (reorder, reorder-group) · A039 (item-option, item-options, item-sliding).

- estrutura — app, backdrop, col, content, footer, grid, header, nav, nav-link, route, route-redirect, router, router-outlet, row, split-pane.

- aparência — ripple-effect.

## N · Mantine Core

Edição de dados, máscara e controle de foco.

**Só nesta fonte na amostra** — B026 · Entrada com máscara, B049 · Citação, A005 · Barra de menus, A021 · Editor de dados estruturados, A057 · Espera sobre região, A065 · Limite de foco temporário.

**Vínculos** — E001 (ActionIcon, Button, CloseButton, UnstyledButton) · E002 (Anchor, NavLink) · E003 (Menu) · E004 (Burger) · E005 (Breadcrumbs) · E006 (Tabs) · E007 (Pagination) · E008 (ThemeIcon) · E009 (Text, Title, Typography) · E010 (BackgroundImage, Image) · E011 (Avatar) · E012 (Divider) · E013 (Card) · E014 (List) · E015 (Table) · E017 (InputBase) · E018 (Fieldset) · E019 (Input, TextInput) · E020 (Textarea) · E022 (PasswordInput) · E023 (NumberInput) · E024 (NativeSelect, Select) · E025 (Combobox, ComboboxPopover) · E026 (Checkbox) · E027 (Radio) · E028 (Switch) · E031 (FileButton, FileInput) · E032 (Dialog, Modal, ModalBase) · E033 (Collapse) · E034 (Tooltip) · E035 (Alert) · E036 (Notification) · E037 (Badge, Indicator) · E038 (Loader) · E039 (Progress, RingProgress, SemiCircleProgress) · E040 (Skeleton) · E041 (EmptyState) · B002 (Toggle) · B004 (SegmentedControl) · B005 (Toolbar) · B007 (CopyButton) · B008 (DownloadTrigger) · B010 (TableOfContents) · B011 (Accordion) · B012 (Drawer) · B013 (Popover) · B016 (Stepper) · B017 (Timeline) · B020 (MultiSelect) · B021 (Autocomplete) · B022 (PillsInput, TagsInput) · B023 (Chip, Pill) · B025 (PhoneInput) · B026 (MaskInput) · B027 (PinInput) · B031 (Slider) · B033 (Rating) · B034 (ColorInput, ColorPicker) · B035 (ColorSwatch) · B040 (Stat) · B041 (DataList) · B043 (Tree) · B044 (ScrollArea, Scroller) · B049 (Blockquote) · B050 (Code) · B051 (Kbd) · B052 (Highlight, Mark) · B053 (Spoiler) · B056 (NumberFormatter) · B059 (QRCode) · B062 (Persona) · B069 (VisuallyHidden) · B071 (Affix) · B073 (AspectRatio) · A001 (ActionBar) · A005 (Menubar) · A009 (OverflowList) · A010 (HoverCard) · A011 (Tour) · A014 (FloatingWindow) · A015 (Splitter) · A016 (Cascader) · A017 (TreeSelect) · A019 (Mentions) · A021 (JsonInput) · A025 (AngleSlider) · A028 (ColorWheel) · A043 (CompareSlider) · A057 (LoadingOverlay) · A059 (Marquee) · A060 (RollingNumber) · A065 (FocusTrap).

- estrutura — AppShell, Center, Container, Flex, Grid, Group, Paper, SimpleGrid, Space, Stack.

- aparência — FloatingIndicator, Tilt, Transition.

- suporte — Overlay, Portal.

## F · PatternFly React Core

Administração, avisos, navegação e ações agrupadas.

**Só nesta fonte na amostra** — E042 · Salto ao conteúdo, B061 · Faixa de aviso, B063 · Entrada com ações anexas, A013 · Central de notificações.

**Vínculos** — E001 (Button) · E003 (Menu, MenuToggle) · E004 (Nav) · E005 (Breadcrumb) · E006 (Tabs) · E007 (Pagination) · E008 (Icon) · E009 (Content, Title) · E010 (BackgroundImage, Brand) · E011 (Avatar) · E012 (Divider) · E013 (Card) · E014 (List, SimpleList) · E016 (Form) · E017 (FormControl, HelperText, Label) · E019 (TextInput) · E020 (TextArea) · E021 (SearchInput) · E023 (NumberInput) · E024 (FormSelect, Select) · E026 (Checkbox) · E027 (Radio) · E028 (Switch) · E030 (DatePicker) · E032 (AboutModal, Modal) · E033 (ExpandableSection) · E034 (Tooltip) · E035 (Alert, Hint) · E037 (Badge, NotificationBadge) · E038 (Spinner) · E039 (Progress) · E040 (Skeleton) · E041 (EmptyState) · E042 (SkipToContent) · B001 (ActionList) · B003 (ToggleGroup) · B005 (Toolbar) · B007 (ClipboardCopy) · B009 (BackToTop) · B010 (JumpLinks) · B011 (Accordion) · B012 (Drawer) · B013 (Popover) · B014 (Dropdown) · B016 (ProgressStepper) · B028 (TimePicker) · B029 (CalendarMonth) · B031 (Slider) · B037 (FileUpload, MultipleFileUpload) · B041 (DataList) · B042 (DescriptionList) · B043 (TreeView) · B050 (CodeBlock) · B053 (Truncate) · B054 (Timestamp) · B061 (Banner) · B063 (InputGroup, TextInputGroup) · B070 (Hero) · A009 (OverflowMenu) · A012 (Wizard) · A013 (NotificationDrawer) · A018 (DualListSelector).

- estrutura — Backdrop, Compass, LoginPage, Masthead, Page, Panel, Sidebar.

## A · Ant Design

Grade editável, escolha em cascata e transferência entre listas.

**Só nesta fonte na amostra** — B060 · Resultado de operação, A051 · Mural de alturas variáveis, A052 · Marca de identificação.

**Vínculos** — E001 (button) · E003 (menu) · E005 (breadcrumb) · E006 (tabs) · E007 (pagination) · E009 (typography) · E010 (image) · E011 (avatar) · E012 (divider) · E013 (card) · E014 (list, listy) · E015 (table) · E016 (form) · E019 (input) · E020 (Input.TextArea) · E021 (Input.Search) · E022 (Input.Password) · E023 (input-number) · E024 (select) · E026 (checkbox) · E027 (radio) · E028 (switch) · E030 (date-picker) · E032 (modal) · E033 (collapse) · E034 (tooltip) · E035 (alert) · E036 (message, notification) · E037 (badge) · E038 (spin) · E039 (progress) · E040 (skeleton) · E041 (empty) · B004 (segmented) · B006 (float-button) · B009 (back-top) · B010 (anchor) · B012 (drawer) · B013 (popover) · B014 (dropdown) · B015 (popconfirm) · B016 (steps) · B017 (timeline) · B021 (auto-complete) · B023 (tag) · B027 (Input.OTP) · B028 (time-picker) · B029 (calendar) · B031 (slider) · B033 (rate) · B034 (color-picker) · B037 (upload) · B040 (statistic) · B042 (descriptions) · B043 (tree) · B045 (carousel) · B059 (qr-code, qrcode) · B060 (result) · B071 (affix) · A011 (tour) · A015 (splitter) · A016 (cascader) · A017 (tree-select) · A018 (transfer) · A019 (mentions) · A033 (Table.EditableCells) · A051 (masonry) · A052 (watermark).

- estrutura — app, col, flex, grid, layout, row, space.

- aparência — border-beam, style, theme.

- suporte — config-provider, locale, version.

## U · Timeless UI

Intervalo numérico com duas pontas e grupos de escolha.

**Só nesta fonte na amostra** — nenhuma família isolada.

**Vínculos** — E001 (button) · E003 (menu) · E005 (breadcrumb) · E006 (tabs) · E007 (pagination) · E011 (avatar) · E012 (separator) · E013 (card) · E014 (list) · E015 (table) · E016 (form, forms) · E023 (number-stepper) · E024 (options, select) · E025 (combobox) · E032 (dialog) · E033 (collapsible) · E035 (alert) · E036 (toast) · E037 (badge) · E038 (spinner) · E039 (progress) · E040 (skeleton) · E041 (empty) · B002 (toggle) · B005 (toolbar) · B007 (copy-button) · B013 (popover) · B018 (listbox) · B019 (choice-groups) · B027 (otp-field) · B031 (range) · B032 (range-field) · B034 (color-picker) · B035 (color-swatch) · B039 (meter) · B050 (code) · B051 (kbd) · A003 (sheet) · A004 (context-menu).

- suporte — floating.

- estrutura — group.

## X · Snice

Cenários do layout para montar controles sem criar componentes de página.

**Só nesta fonte na amostra** — nenhuma família isolada.

**Vínculos** — nenhum controle isolado.

- estrutura — layout-auth-split, layout-blog, layout-card, layout-centered, layout-dashboard, layout-docs, layout-fullscreen, layout-landing, layout-master-detail, layout-minimal, layout-sidebar, layout-split.

## L · Fluent UI React Components

Ação dividida, grupos de pessoas, anúncios e grade de dados.

**Só nesta fonte na amostra** — B067 · Participantes, B068 · Botão com ação alternativa, A062 · Anúncio de mudanças.

**Vínculos** — E001 (button, CompoundButton) · E002 (link) · E003 (menu, MenuButton) · E004 (nav, NavDrawer) · E005 (breadcrumb) · E006 (tabs) · E009 (text) · E010 (image) · E011 (avatar) · E012 (divider) · E013 (card) · E014 (list) · E015 (table) · E017 (field, label) · E019 (input) · E020 (textarea) · E021 (search, SearchBox) · E023 (spinbutton) · E024 (select) · E025 (combobox) · E026 (checkbox) · E027 (radio, RadioGroup) · E028 (switch) · E032 (dialog) · E034 (tooltip) · E035 (message-bar) · E036 (toast) · E037 (badge, CounterBadge) · E038 (spinner) · E039 (progress) · E040 (skeleton) · B002 (ToolbarToggleButton) · B005 (toolbar) · B011 (accordion) · B012 (drawer) · B013 (popover) · B022 (tag-picker) · B023 (tags, InteractionTag) · B031 (slider) · B033 (rating, RatingDisplay) · B034 (color-picker) · B035 (swatch-picker, ColorSwatch) · B038 (PresenceBadge) · B043 (tree) · B045 (carousel) · B062 (persona) · B064 (infolabel, InfoButton) · B067 (AvatarGroup) · B068 (SplitButton) · A009 (overflow) · A011 (teaching-popover, TeachingPopoverCarousel) · A026 (ColorArea) · A027 (AlphaSlider, ColorSlider) · A033 (DataGrid) · A062 (AriaLiveAnnouncer).

- suporte — aria, portal, positioning, provider, shared-contexts, tabster, utilities.

- aparência — motion, theme.
