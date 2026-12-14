# Settings

This is where you will find global settings: colors (as CSS custom properties), Sass variables for fonts and typesetting, and breakpoint variables used within media queries.

## Breakpoints

Number variables corresponding to generic viewport measurements, and used within media query mixins. These values can be updated and new variables added as required for your project's needs.

The `$text-measure` variable is used to limit the maximum line length of text content for [improved readability](http://webtypography.net/2.1.2).

## Colors

The color palette of the project, and the variables that apply it to elements.

### CSS custom properties

Colors are CSS custom properties, not Sass variables. `core.css` declares every color as a CSS custom property on `:root` (source: `assets-src/styles/sass/00-settings/_color-variables.scss`), in two layers:

1. **Palette**: generic names for every color, `--w3c-white`, `--w3c-blue`, `--w3c-deep-blue`, `--w3c-twiki-gray`, ... Colors that need transparency also have a channel variable (`--w3c-slate-rgb`), used as `rgba(var(--w3c-slate-rgb), .12)`.
2. **Elements**: variables named after what they style, referencing the palette: `--w3c-body-color`, `--w3c-body-bg`, `--w3c-link-color`, `--w3c-focus-bg`, `--w3c-button-bg`, `--w3c-button-hover-bg`, `--w3c-error-color`, ... Rules in the stylesheets only use this layer:

```scss
.card {
    background-color: var(--w3c-body-bg);
    border: solid 1px var(--w3c-border-color);
    color: var(--w3c-body-color);
}
```

Any rule that sets a `background-color` must also set a `color`, so that the text stays readable whatever colors are used.

The palette is fixed: `--w3c-blue` is always blue, so never override a palette variable. To change colors, load a stylesheet after `core.css` and `advanced.css` that overrides the element variables on `:root`, pointing them to other palette colors or to new values:

```css
:root {
    --w3c-link-color: var(--w3c-deep-blue);
    --w3c-banner-bg: #f4f0e7;
}
```

`theme-incubation.css` (source in `assets-src/styles/sass/95-themes/`) is an example of such an override: it contains only element variable declarations.

SVG files loaded with `<img>` or `url()` cannot read these properties and keep their own fills.

### Color contrast

Make sure that the contrast ratio of text and interactive elements on your site meets the requirements of **<dfn id="wcag"><abbr title="Web Content Accessibility Guidelines">WCAG</abbr></dfn> 2.2** as paraphrased in the following sections. An ideal contrast range to meet all requirements is 7:1 - 15:1. Higher contrast ratios can be triggering for some people.

#### 1.4.3 Contrast (Minimum) (AA)

Text (including images of text) has a contrast ratio of at least **4.5:1 for 'regular' text** and at least **3:1 for large text** (at least `18pt` / `24px`, or bold and at least `14pt` / `18.5px`), unless the text is purely decorative.

#### 1.4.6 Contrast (Enhanced) (AAA)

Text (including images of text) has a contrast ratio of at least **7:1 for 'regular' text** and at least **4.5:1 for large text** (at least `18pt` / `24px`, or bold and at least `14pt` / `18.5px`), unless the text is purely decorative.

#### 1.4.11 Non-text Contrast (AA)

The visual presentation of <dfn id="ui"><abbr title="user interface">UI</abbr></dfn> components (their states - including focus indication - and boundaries) and graphical objects has a contrast ratio of at least 3:1 against adjacent color(s).

#### Tools for checking color contrast

Choose whichever you prefer from the following list:

- [Accessible Colors](https://accessible-colors.com/)
- [Color Contrast Analyser Download](https://www.tpgi.com/cca-download/)
- [Contrast Ratio](https://contrast-ratio.com/)
- [Link Contrast Checker](https://webaim.org/resources/linkcontrastchecker/)
- [Who Can Use](https://whocanuse.com/)
- [Text on background image a11y check](https://www.brandwood.com/a11y/)

### Color palette

It is advisable to use the CSS variables provided, rather than copying the hexadecimal (hex) color values. This will ensure that, in the event of a CSS update, your site will continue to use the most recent color palette.

Only use the element variables in the context they’re designed for. In all other cases, you should reference the palette directly. For example, `--w3c-blue` is used as the default link color; if you want to use it for an additional purpose you should use `--w3c-blue` rather than `--w3c-link-color`.

<colors src="settings/colours.json" />

## Debug

`$pesticide` is a useful variable which, when enabled, can help you [debug your CSS layouts](https://github.com/mrmrs/pesticide).

## Fonts

Custom fonts are defined here using the `@font-face` CSS at-rule.

## Paths

Variables for commonly used paths to asset directories.

## Typesetting

Variables for font families and weights.

### Avoiding flash of invisible text (FOIT)

The design system uses [Bram Stein's](https://github.com/bramstein) [Font Face Observer](https://fontfaceobserver.com/) web font loader to optimize font loading and prevent a flash of invisible text (FOIT).

The default font stack is limited to a choice of system fonts similar to the desired web font. Use [CSS Font Stack](https://www.cssfontstack.com/) and [Font Style Matcher](https://meowni.ca/font-style-matcher/) to help pick suitable system fonts. This will [minimize the flash of un-styled content (FOUC)](https://helenvholmes.com/writing/type-is-your-right/).

Font Face Observer detects when the `@font-face` files are loaded and adds the `.fonts-loaded` class to the `html` root element, at which point the web font will be used.