# Welcome to the Bootstrap Essentials Extension wiki!
**This fork was intended to be an expansion of Bootstrap's most useful and commonly used properties.**<br />
**For supplementary background information, please refer to their [official documentation](https://getbootstrap.com/docs/5.0/).**

***

### Features

>***

> * #### [Containers](https://github.com/g-silveri/bEssEx/wiki/Documentation#container-fluidbreakpoint)
> * #### [Row](https://github.com/g-silveri/bEssEx/wiki/Documentation#row-1)
> * #### [Columns](https://github.com/g-silveri/bEssEx/wiki/Documentation#col-breakpoint-value)
> * #### [Typography](https://github.com/g-silveri/bEssEx/wiki/Documentation#_fluid-typographyscss)
> * #### [Images (and SVGs)](https://github.com/g-silveri/bEssEx/wiki/Documentation#imgimg-fluidthumbnail--svg)
> * #### [Tables](https://github.com/g-silveri/bEssEx/wiki/Documentation#table-table-)
> * #### [Figures](https://github.com/g-silveri/bEssEx/wiki/Documentation#figurefigure--figure-imgimg-fluid--figure-caption)
> * #### [Floating labels](https://github.com/g-silveri/bEssEx/wiki/Documentation#form-floating--form-controlselect--label)
> * #### [Accordion](https://github.com/g-silveri/bEssEx/wiki/Documentation#accordionaccordion-flush--accordion-item--accordion-header--accordion-buttoncollapsed--accordion-collapsecollapseshow--accordion-body)
> * #### [Cards](https://github.com/g-silveri/bEssEx/wiki/Documentation#cards--card-img--card-img-overlay--card-img-topcard-header--card-header-tabspills--card-body--card-title--card-subtitle--card-text--card-link--card-footercard-img-bottom)
> * #### [Close button](https://github.com/g-silveri/bEssEx/wiki/Documentation#btn-closebtn-close-white)
> * #### [Collapse](https://github.com/g-silveri/bEssEx/wiki/Documentation#collapsecollapsingcollapseshow)
> * #### [Dropdowns](https://github.com/g-silveri/bEssEx/wiki/Documentation#dropdown--dropdown-toggledropdown-toggle-split--dropdown-menu--dropdown-item--dropdown-divider)
> * #### [Modal](https://github.com/g-silveri/bEssEx/wiki/Documentation#modal--modal-dialogmodal-dialog-centeredscrollable--modal-content--modal-header--modal-title--data-bs-dismissmodal--modal-body--modal-footer)
> * #### [Navs and tabs](https://github.com/g-silveri/bEssEx/wiki/Documentation#navnav-pillsfilljustifiedtabs--nav-item--nav-linkactive)
> * #### [Navbar](https://github.com/g-silveri/bEssEx/wiki/Documentation#navbarnavbar-expand-breakpointnavbar-color--navbar-brand--navbar-toggler--navbar-toggler-icon--collapsenavbar-collapse--navbar-navnavbar-nav-scroll-style--bs-scroll-height-value--nav-item--nav-linkactive--navbar-text)
> * #### [Pagination](https://github.com/g-silveri/bEssEx/wiki/Documentation#pagination--page-item--page-link)
> * #### [Toasts](https://github.com/g-silveri/bEssEx/wiki/Documentation#toast--toast-header--data-bs-dismisstoast--toast-body)
> * #### [Clearfix](https://github.com/g-silveri/bEssEx/wiki/Documentation#clearfix--float-breakpoint-value)
> * #### [Ratios](https://github.com/g-silveri/bEssEx/wiki/Documentation#ratiostyle--bs-aspect-ratio-valueratio-value)
> * #### [Position](https://github.com/g-silveri/bEssEx/wiki/Documentation#position-valuetopstartbottomstart-valuetranslate-middle-xy)
> * #### [Visually hidden](https://github.com/g-silveri/bEssEx/wiki/Documentation#visually-hidden-focusable)
> * #### [Stretched link](https://github.com/g-silveri/bEssEx/wiki/Documentation#stretched-link-1)
> * #### [Text truncation](https://github.com/g-silveri/bEssEx/wiki/Documentation#text-truncate)
> * #### [Importance](https://github.com/g-silveri/bEssEx/wiki/Documentation#enable-important-utilities)
> * #### [Background](https://github.com/g-silveri/bEssEx/wiki/Documentation#bg-colorbg-gradient)
> * #### [Borders](https://github.com/g-silveri/bEssEx/wiki/Documentation#border-position-breakpointborder-colorvalue--rounded-breakpoint-value)
> * #### [Display property](https://github.com/g-silveri/bEssEx/wiki/Documentation#d-breakpoint-value)
> * #### [Flex](https://github.com/g-silveri/bEssEx/wiki/Documentation#flex-justify-content-breakpoint-positionalign-items-breakpoint-positionalign-self-breakpoint-positionmposition-breakpoint-autoorder-breakpoint-position)
> * #### [Float](https://github.com/g-silveri/bEssEx/wiki/Documentation#float-breakpoint-value)
> * #### [Overflow](https://github.com/g-silveri/bEssEx/wiki/Documentation#overflow-value)
> * #### [Sizing](https://github.com/g-silveri/bEssEx/wiki/Documentation#w-breakpoint-valueh-breakpoint-valuemwmh-100min-vwvh-100vwvh-100)
> * #### [Spacing utilities](https://github.com/g-silveri/bEssEx/wiki/Documentation#mposition-breakpoint-value--pposition-breakpoint-value)
> * #### [Text](https://github.com/g-silveri/bEssEx/wiki/Documentation#text-fsfwfstlh-font-monospacetext-resettext-decoration-)
> * #### [Vertical alignment](https://github.com/g-silveri/bEssEx/wiki/Documentation#align-position)
> * #### [Visibility](https://github.com/g-silveri/bEssEx/wiki/Documentation#visibleinvisible)
> * #### [Animations](https://github.com/g-silveri/bEssEx/wiki/Documentation#viewportviewport---fx-matrix-doc-readyfx-matrix-doc-ready-)

> > >***

> > > <pre>
> > > <h2>Keys</h2>
> > > <b>(</b>deeper level complementary structure<b>)</b>
> > > <b>[</b>optional complementary structure<b>]</b>
> > > <b>{</b>group values designation<b>}</b>
> > > possible<b>/</b>generic values
> > >
> > >
> > >
> > > </pre>

> >***

> > ### [`.container[-fluid/{breakpoint}]`](https://github.com/g-silveri/bEssEx/wiki/Documentation#containers)
> Standard padding removed so as to give precedence to the extended [Spacing utilities](https://github.com/g-silveri/bEssEx/wiki/Documentation#mposition-breakpoint-value--pposition-breakpoint-value).
> >ㅤ

> >***

> > ### [`.row`](https://github.com/g-silveri/bEssEx/wiki/Documentation#row)
> Negative margin removed as it tends to complicate overall control by pinpointing the individual elements' spacing origin when one does not follow the officially suggested tree structure while developing a bulkier project. Thus, also prioritizing our newly extended [Spacing utilities](https://github.com/g-silveri/bEssEx/wiki/Documentation#mposition-breakpoint-value--pposition-breakpoint-value).
>
> It's convenient to use `.row` rather than `.d-flex` for preciseness if you're not trying to create flexible-widthed descendants.
>
> >ㅤ`.row-cols-*` removed for redundancy and flexibility.

> >***

> > ### [`.col[-{breakpoint}-{value}]`](https://github.com/g-silveri/bEssEx/wiki/Documentation#columns)
> Padding removed for versatility purposes as well.
>
> _"Whenever column classes are used as non direct children of a row, the paddings are omitted."_
> >ㅤ

> >***

> > ### [`_fluid-typography.scss`](https://github.com/g-silveri/bEssEx/wiki/Documentation#typography)
> Replaced Bootstrap's side project RFS (Responsive Font Sizes) with custom mixin containing four parameters for higher responsivity control:
> ```
> body {
> 	font-size: calc([minimum size] + ([maximum size] - [minimum size]) * ((100vw - [minimum viewport width]) / ([maximum viewport width] - [minimum viewport width])));
> }
> ```
> >ㅤSee https://css-tricks.com/snippets/css/fluid-typography

> >***

> > ### [`img`/`.img-{fluid/thumbnail}` & `svg`](https://github.com/g-silveri/bEssEx/wiki/Documentation#images-and-svgs)
> All standard features and their original variations kept.
> >ㅤ`vertical-align: center;`

> >***

> > ### [`.table[-*][.table-*]`](https://github.com/g-silveri/bEssEx/wiki/Documentation#tables)
> All standard features and their original variations kept.
>
> Kept for stylisation purposes only.
> >ㅤ

> >***

> > ### [`figure`/`.figure` (> `.figure-img.img-fluid` + `.figure-caption`)](https://github.com/g-silveri/bEssEx/wiki/Documentation#figures)
> Removed `margin-bottom` from `figure`.
>
> All remaining standard features and their original variations were kept.
> >ㅤ

> >***

> > ### [`.form-floating` > `.form-{control/select}` + `label`](https://github.com/g-silveri/bEssEx/wiki/Documentation#floating-labels)
> Bootstrap's recently incorporated Material-Design-like animated labels with **our custom tweeks**.
> >ㅤ

> >***

> > ### [`.accordion[.accordion-flush]` > `accordion-item` > `accordion-header` (> `.accordion-button[.collapsed]`) + `.accordion-collapse[.{collapse/show}]` > `.accordion-body`](https://github.com/g-silveri/bEssEx/wiki/Documentation#accordion)
> All standard features kept.
>
> >ㅤ_"Omit the data-bs-parent attribute on each .accordion-collapse to make accordion items stay open when another item is opened."_

> >***

> > ### [`.cards` (> `.card-img` + `.card-img-overlay`) > `.card-img-top`/`.card-header` (> `.card-header-{tabs/pills}`) + `.card-body` (> `.card-title` + `.card-subtitle` + `.card-text` + `card-link`) + `.card-footer`/`.card-img-bottom`](https://github.com/g-silveri/bEssEx/wiki/Documentation#cards)
> Added container level only as the inner elements are mostly decorative.
>
> Removed most of the stylization standard features.
> >ㅤ

> >***

> > ### [`.btn-close[.btn-close-white]`](https://github.com/g-silveri/bEssEx/wiki/Documentation#close-button)
> All standard features kept.
> >ㅤ

> >***

> > ### [`.collapse/.collapsing/.collapse.show`](https://github.com/g-silveri/bEssEx/wiki/Documentation#collapse)
> Added a sliding effect to the transition between states.
> >ㅤ

> >***

> > ### [`.dropdown` > `.dropdown-toggle[.dropdown-toggle-split]` + `.dropdown-menu` > `.dropdown-item` + `.dropdown-divider`](https://github.com/g-silveri/bEssEx/wiki/Documentation#dropdowns)
> All standard features and their original variations kept.
> >ㅤ

> >***

> > ### [`.modal` > `.modal-dialog[.modal-dialog-{centered/scrollable}]` > `.modal-content` > `.modal-header` (> `.modal-title` + `data-bs-dismiss="modal"`) + `.modal-body` + `.modal-footer`](https://github.com/g-silveri/bEssEx/wiki/Documentation#modal)
> All standard features kept.
> >ㅤ

> >***

> > ### [`.nav[.nav-{pills/fill/justified/tabs}]` [> `.nav-item`] > `.nav-link[.active]`](https://github.com/g-silveri/bEssEx/wiki/Documentation#navs-and-tabs)
> All standard features kept.
> >ㅤ

> >***

> > ### [`.navbar[.navbar-expand-{breakpoint}.navbar-{color}]` > `.navbar-brand` + `.navbar-toggler` (> `.navbar-toggler-icon`) + `.collapse.navbar-collapse` > `.navbar-nav[.navbar-nav-scroll style="--bs-scroll-height: {value};"**]` ([> `.nav-item` >] `.nav-link[.active]`) + `.navbar-text`](https://github.com/g-silveri/bEssEx/wiki/Documentation#navbar)
> All standard features and its variations kept.<br />
>
> Toggler variable can be found on `_variables.scss`.<br />
>
> ****can be applied to other elements**
> > See https://stackoverflow.com/questions/38857162/bootstrap-collapse-has-a-jumpy-transition<br />
> > See https://stackoverflow.com/questions/51428949/css-only-solution-for-collapsible-navbar-with-animation-sliding-open-closed

> >***

> > ### [`.pagination` > `.page-item` > `.page-link`](https://github.com/g-silveri/bEssEx/wiki/Documentation#pagination)
> All standard features and their original variations kept.
> >ㅤ

> >***

> > ### [`.toast` > `.toast-header` (> `data-bs-dismiss="toast"**`) + `.toast-body`](https://github.com/g-silveri/bEssEx/wiki/Documentation#toasts)
> All standard features and their original variations kept.
>
> ****can be applied to other elements**
> >ㅤ

> >***

> > ### [`.clearfix` > `.float[-{breakpoint}]-{value}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#clearfix)
> Kept the `.clearfix` hack as a failsafe for situations when handling floats is deemed necessary.
>
> Float classes were made responsive.
> >ㅤSee https://css-tricks.com/is-css-float-deprecated/

> >***

> > ### [`.ratio[style="--bs-aspect-ratio: {value}"].ratio-{value}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#ratios)
> Feature kept as it renders this technique much simpler and therefore quicker to apply.
> >ㅤ

> >***

> > ### [`.position-{value`}(`.{top/start/bottom/start}-{value}/.translate-middle[-{x/y}]`)](https://github.com/g-silveri/bEssEx/wiki/Documentation#position)
> All [position values](https://getbootstrap.com/docs/5.0/utilities/position/#position-values) made responsive (including properties `unset` classes) with media queries through Bootstrap's [utility API](https://getbootstrap.com/docs/5.0/utilities/api/) while keeping the remaining features.
>
> >ㅤ[`.progress` (> `.progress-bar`) + `.position-*`](https://getbootstrap.com/docs/5.0/utilities/position/#examples)

> >***

> > ### [`.visually-hidden[-focusable]`](https://github.com/g-silveri/bEssEx/wiki/Documentation#visually-hidden)
> Kept for convenience of those who wish to hide an element while keeping it accessible for _assistive technologies_ **(frequently overlooked currently relevant subject)**.
> >ㅤ

> >***

> > ### [`.stretched-link`](https://github.com/g-silveri/bEssEx/wiki/Documentation#stretched-link)
> Standard feature kept.
> >ㅤ

> >***

> > ### [`.text-truncate`](https://github.com/g-silveri/bEssEx/wiki/Documentation#text-truncation)
> Standard feature kept.
>
> (+:target?)
> > Requires `display: inline-block;` or `display: block;` to work.

> >***

> > ### [`$enable-important-utilities`](https://github.com/g-silveri/bEssEx/wiki/Documentation#importance)
> Set `$enable-important-utilities: true;` globally on Bootstrap's `_variables.scss` file to avoid specificity issues.
> >ㅤ

> >***

> > ### [`.bg-{color}[.bg-gradient]`](https://github.com/g-silveri/bEssEx/wiki/Documentation#background)
> All standard features and their original variations kept.
> >ㅤ

> >***

> > ### [`.border[-{position}][-{breakpoint}][.border-{color/value}]` & `.rounded[-{breakpoint}]-{value}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#borders)
> All variations made responsive through media queries using Bootstrap's [utility API](https://getbootstrap.com/docs/5.0/utilities/api/).
> >ㅤ

> >***

> > ### [`.d[-{breakpoint}]-{value}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#display-property)
> All features kept (including `.d-print`).
>
> It's convenient to use `.d-flex` rather than `.row` for better flexibility if you're not trying to create full-widthed descendants.
> >ㅤ

> >***

> > ### [`.flex-*`/`.justify-content[-{breakpoint}]-{position}`/`.align-items[-{breakpoint}]-{position}`/`.align-self[-{breakpoint}]-{position}`/`.m[{position}][-{breakpoint}]-auto`/`.order[-{breakpoint}]-{position}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#flex)
> All standard features and their original variations kept.
>
> The way that Bootstrap's grid system is thought, sometimes it pays off to use `.row` and sometimes `d-flex`.
> >ㅤ

> >***

> > ### [`.float[-{breakpoint}]-{value}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#float)
> All classes kept for nonflexed usage.
> >ㅤSee https://css-tricks.com/is-css-float-deprecated/

> >***

> > ### [`.overflow-{value}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#overflow)
> All standard features and their original variations kept.
> >ㅤ

> >***

> > ### [`.w[-{breakpoint}]-{value}`/`.h[-{breakpoint}]-{value}`/`.{mw/mh}-100`/`.min-{vw/vh}-100`/`.{vw/vh}-100`](https://github.com/g-silveri/bEssEx/wiki/Documentation#sizing)
> All variations kept for nonflexed usage and **made responsive** through media queries using Bootstrap's utility API.
> >ㅤ

> >***

> > ### [`.m[{position}][-{breakpoint}]-{value}` & `.p[{position}][-{breakpoint}]-{value}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#spacing-utilities)
> These have been extended from the original 6-paired Sass map (m-0/p-0 to m-5/p-5 and its respective variations) to a 13-paired one (m-0/p-0 to m-12/p-12 and its respective variations) in all breakpoints to improve versatility of the spacing utilities.
> > Value increases by `1rem` for each subsequent pair of the **extended map**.ㅤ

> >***

> > ### [`.text-*`/`.{fs/fw/fst/lh}-*`/`.font-monospace`/`.text-reset`/`.text-decoration-*`](https://github.com/g-silveri/bEssEx/wiki/Documentation#text)
> - Set the `::first-letter` pseudo-element on all elements to apply `text-transform: capitalize;` by standard (every word will automatically begin with an uppercase letter — which is useful for content loaded from the backend).
>
> - Text coloring: [`.text-{color}`](https://getbootstrap.com/docs/5.0/utilities/colors/#variables)
>
> - Text alignment: `.text-{start/center/end}`;
>
> - Text wrapping and overflow: `.text-{wrap/text-nowrap}`;
>
> - Word break: `.text-break`;
>
> - Text transform: `.text-{lowercase/uppercase/capitalize}`
>
> - Removed `.text-decoration-line-through` because it's pretty much never used.
> >ㅤ

> >***

> > ### [`.align-{position}`](https://github.com/g-silveri/bEssEx/wiki/Documentation#vertical-alignment)
> All standard features and their original variations kept.
> >ㅤ

> >***

> > ### [`.visible`/`.invisible`](https://github.com/g-silveri/bEssEx/wiki/Documentation#visibility)
> All standard features and their original variations kept.
> >ㅤ

> >***

> > ### [`.viewport.viewport-*` & `fx-matrix-doc-ready.fx-matrix-doc-ready-*`](https://github.com/g-silveri/bEssEx/wiki/Documentation#animations)
> Added CSS classes that with in addition to JavaScript.
> >ㅤNeeds `overflow: hidden;` inserted on the outermost containing element (add name) after the `body` to work.

> >***