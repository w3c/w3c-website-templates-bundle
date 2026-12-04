# Settings

This is where you will find global Sass variables such as colors, fonts and typesetting, and breakpoint variables used within media queries.

## Breakpoints

Number variables corresponding to generic viewport measurements, and used within media query mixins. These values can be updated and new variables added as required for your project's needs.

The `$text-measure` variable is used to limit the maximum line length of text content for [improved readability](http://webtypography.net/2.1.2).

## Colors

A limited range of prototyping colors, a custom color palette specific to your project, and common social media brand colors.

### Color tokens

Components do not use the palette above directly. They use semantic tokens, which are CSS custom properties named `--w3c-color-*` and declared on `:root` in `core.css` (`advanced.css` relies on `core.css` being loaded). The token map, with its default values, is in `assets-src/styles/sass/00-settings/_color-tokens.scss`.

In Sass, read a token with `color-token(name)`, which outputs `var(--w3c-color-name)`:

```scss
.card {
    background-color: color-token(surface);
    border: solid 1px color-token(border);
}
```

Name tokens after their role, not their color, so that an override can change the value (`primary`, not `blue`). If the same palette color plays different roles, give each role its own token (`surface` and `text-inverse` are both white by default but must not necessarily change together).

To change the colors, load a stylesheet after `core.css` and `advanced.css` that overrides the tokens:

```css
:root {
    --w3c-color-primary: #9d3718;
    --w3c-color-link: #9d3718;
}
```

Some tokens exist only so they can be overriden in a theme.

`theme-incubation.css` (source in `assets-src/styles/sass/95-themes/`) is an example of such an override: it contains only token declarations.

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

It is advisable to use the Sass variables provided, rather than copying the hexadecimal (hex) color values. This will ensure that, in the event of a CSS update, your site will continue to use the most recent color palette.

Only use the variables in the context they’re designed for. In all other cases, you should reference the color palette directly. For example, `$blue` is used as the default link color; if you want to use it for an additional purpose you should use `$blue` rather than `$link-color`.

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
