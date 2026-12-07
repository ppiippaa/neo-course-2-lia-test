<!--
author:   Knowledge Enablement
version:  0.0.1
language: cs
mode:     Textbook
tocDepth: 3
narrator: Czech Female
logo:     img/shoptet-logo-sign.png
font:     Neue Haas Grotesk
link:     https://res.cloudinary.com/shoptet/raw/upload/v1732634718/fonts/neue-haas-grotesk.css https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap

comment:  Test course: three feature pages (discount coupons, delivery notes,
          order processing) converted from plain markdown, each with one
          knowledge check.

@flipcard
<label class="ie-flip"><input type="checkbox"><span class="ie-flip-in"><span class="ie-flip-face ie-flip-front">@0</span><span class="ie-flip-face ie-flip-back">@1</span></span></label>
@end

@tabs
<div class="ie-tabs"><input type="radio" name="tabs-@0" id="tabs-@0-a" checked><label for="tabs-@0-a">@1</label><input type="radio" name="tabs-@0" id="tabs-@0-b"><label for="tabs-@0-b">@2</label><input type="radio" name="tabs-@0" id="tabs-@0-c"><label for="tabs-@0-c">@3</label><div class="ie-tab-panel">@4</div><div class="ie-tab-panel">@5</div><div class="ie-tab-panel">@6</div></div>
@end

@tip
<span class="ie-tip" tabindex="0">@0<span class="ie-tip-text" role="tooltip">@1</span></span>
@end

@style
/* Site build: no in-course language switcher */
#lia-btn-translations, #lia-submenu-translations { display: none !important; }
/* Shoptet brand: Blue 500 #3B88FF, Green 500 #00DB33, Orange 500 #FFBE0E, soft black #1D1E24.
   LiaScript colours are RGB triplets; :root:root:root beats every built-in theme class. */
:root:root:root {
  --color-highlight: 59, 136, 255;
  --color-highlight-dark: 59, 136, 255;
  --color-highlight-menu: 255, 255, 255;
  --color-success: 0, 219, 51;
}

/* Shoptet type: LiaScript reads these variables; headings default to a serif face */
:root:root:root {
  --global-font-family: "Neue Haas Grotesk", Inter, "Libre Franklin", Arial, sans-serif;
  --global-font-headline: "Neue Haas Grotesk", Inter, "Libre Franklin", Arial, sans-serif;
}
body h1, body h2, body h3, body h4, body h5, body h6, body .h1, body .h2, body .h3,
body summary, body .lia-quote__text, body .lia-card__subtitle, body .lia-accordion__headline {
  font-family: var(--global-font-family);
}
h1, h2, h3, .h1, .h2, .h3 { font-weight: 700; }

/* Replace the LiaScript logo in the top bar with the Shoptet symbol */
.lia-header__middle img {
  content: url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAA7YAAAO2CAMAAADrJPuqAAAAJFBMVEVMaXE7iP8A4lr8rwD8rwAA4lo7iP8A4loA4lr8rwA7iP8A4loM1iXFAAAACXRSTlMAgIDAgMBAYEAdsRNeAAAACXBIWXMAACxKAAAsSgF3enRNAAATc0lEQVR4nO3TgU0DQQDEwFyAT4D++6WJF9JqPDXYD91nBunV8r4zSK+W17SL9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5HxmkV5skSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkScJLkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiT5L+9n9rzuquM62XM9nr/Z83XXtucne07bTmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpb2nm8n9nzumvb62TNOdcfXCulcMZLhpMAAAAASUVORK5CYII=");
  height: 2.6rem; width: auto; object-fit: contain;
}
.lia-header__middle { align-items: center; }

/* Spacing: more room between blocks (1rem = 10px in LiaScript) */
.lia-slide__content { line-height: 1.7; }
.lia-slide__content h1, .lia-slide__content h2, .lia-slide__content h3 { margin-block: 3.6rem 1.6rem; }
.lia-slide__content p { margin-block: 0 1.8rem; }
.lia-slide__content ul, .lia-slide__content ol { margin-block: 0 2.2rem; }
.lia-slide__content li { margin-block: .8rem; }
.lia-slide__content blockquote { margin-block: 2.4rem; padding: 1.4rem 2rem; }
.lia-slide__content .lia-table-responsive { margin-block: 2.4rem 3.6rem; }
.lia-slide__content th, .lia-slide__content td { padding: 1.1rem 1.6rem; }
.lia-slide__content details { margin-block: 2.4rem; }
.lia-slide__content details > :not(summary) { margin-inline: 2rem; }
.lia-slide__content img { margin-block: 2.4rem 1rem; }
.lia-slide__content .lia-quiz { margin-block: 2.4rem 3rem; }

/* Darker table lines (LiaScript draws them with --color-border, an RGB triplet) */
.lia-slide__content .lia-table-responsive { --color-border: 185, 190, 200; }

/* Callouts: solid blue bar, no tint or transparency */
blockquote { border-left: 6px solid #3b88ff; background: transparent; padding: .6rem 1rem; border-radius: 0; }

/* Tables: solid brand blue header */
table { width: 100%; }
/* Accessible table headers: plain background, soft-black bold text (about 16:1), brand-blue rule below */
.lia-slide__content .lia-table__head th, .lia-slide__content .lia-table__head td {
  color: #1d1e24; font-weight: 700; border-bottom: 3px solid #3b88ff;
}
html.lia-variant-dark .lia-slide__content .lia-table__head th,
html.lia-variant-dark .lia-slide__content .lia-table__head td { color: #ffffff; }

/* Accessible links and collapsible titles: soft-black text with a blue underline (blue text on white is only 3.4:1) */
.lia-slide__content a:not(.lia-btn), details > summary {
  color: #1d1e24; font-weight: 700;
  text-decoration: underline; text-decoration-color: #3b88ff; text-decoration-thickness: 2px; text-underline-offset: 3px;
}
details > summary { text-decoration: none; cursor: pointer; }
html.lia-variant-dark .lia-slide__content a:not(.lia-btn), html.lia-variant-dark details > summary { color: #ffffff; }

/* Inline code: LiaScript colours it with the highlight colour (blue on white = 3.4:1); use text colour, keep a blue outline */
.lia-slide__content .lia-code--inline { color: #1d1e24; border-color: #3b88ff; }
html.lia-variant-dark .lia-slide__content .lia-code--inline { color: #ffffff; }

/* Green feedback only as a fill/ring, never as the sole boundary or text */
.lia-input.is-success, .lia-dropdown.is-success {
  border-color: rgb(var(--color-text)); box-shadow: 0 0 0 3px #00db33;
}
.lia-checkbox[type=checkbox].is-success:checked:after { color: #1d1e24; }
.text-success { color: rgb(var(--color-text)); font-weight: 700; }

/* Tables: no sort icons and no click-to-sort, so learners cannot reorder rows by accident */
.lia-table__head th, .lia-table__head td { pointer-events: none; cursor: default; }
.lia-table__head .lia-table__sort, .lia-table__head .lia-icon, .lia-table__head [class*="sort"] { display: none !important; }

/* Scenario pages: orange accent instead of blue. Any page containing .scenario-badge gets it. */
.scenario-badge {
  display: inline-block; margin-bottom: 1.6rem; padding: .3em 1.1em; border-radius: 99rem;
  background: #ffbe0e; color: #1d1e24; font-weight: 700; font-size: .87em;
  letter-spacing: .08em; text-transform: uppercase;
}
/* UI chrome (top-bar icons, language switcher, side-menu highlight) reads the same highlight colour: yellow on the whole
   document while a scenario page is shown. The slide-content rule below puts the form controls back to grey. */
html:has(.scenario-badge) { --color-highlight: 255, 190, 14; --color-highlight-dark: 255, 190, 14; }

/* Side navigation, learning pages: light tint plus a solid 6px bar on the left, in blue (scenario rule below overrides it) */
.lia-toc__link.active, .lia-toc__link.lia-active, .lia-toc__link[aria-current], .lia-toc a.active {
  background: #e6f0ff !important; color: #1d1e24 !important; font-weight: 700;
}
.lia-toc__link.active *, .lia-toc a.active *, a.lia-toc__link.lia-active span { color: #1d1e24 !important; }
html.lia-variant-dark .lia-toc__link.active, html.lia-variant-dark .lia-toc a.active { background: #2c4a7a !important; color: #ffffff !important; }
html.lia-variant-dark .lia-toc__link.active *, html.lia-variant-dark .lia-toc a.active * { color: #ffffff !important; }

/* Side navigation, scenario pages: light yellow tint plus a solid yellow 6px bar on the left (class names are a best guess) */
html:has(.scenario-badge) .lia-toc__link.active,
html:has(.scenario-badge) .lia-toc__link.lia-active,
html:has(.scenario-badge) .lia-toc__link[aria-current],
html:has(.scenario-badge) .lia-toc .active,
html:has(.scenario-badge) .lia-toc a.active {
  background: #fff0c2 !important; color: #1d1e24 !important; font-weight: 700;
  border-left-color: #ffbe0e !important; border-color: #ffbe0e !important;
}
html:has(.scenario-badge) a.lia-toc__link.lia-active {
  background: #fff0c2 !important; color: #1d1e24 !important; font-weight: 700;
  border-left-color: #ffbe0e !important; border-color: #ffbe0e !important;
  box-shadow: inset 0.6rem 0 0 #ffbe0e !important;
}
html:has(.scenario-badge) a.lia-toc__link.lia-active span { color: #1d1e24 !important; }
html:has(.scenario-badge) a.lia-toc__link.lia-active::before, html:has(.scenario-badge) a.lia-toc__link.lia-active::after,
html:has(.scenario-badge) .lia-toc__link.active::before, html:has(.scenario-badge) .lia-toc a.active::before,
html:has(.scenario-badge) .lia-toc__link.active::after, html:has(.scenario-badge) .lia-toc a.active::after {
  background-color: #ffbe0e !important; border-color: #ffbe0e !important;
}
html.lia-variant-dark:has(.scenario-badge) .lia-toc__link.active,
html.lia-variant-dark:has(.scenario-badge) .lia-toc a.active { background: #5a4a14 !important; color: #ffffff !important; }
html:has(.scenario-badge) .lia-toc__link.active *, html:has(.scenario-badge) .lia-toc a.active * { color: #1d1e24 !important; }

/* Top-bar icons: info, social, settings, book, close */
html:has(.scenario-badge) i.icon.icon-info,
html:has(.scenario-badge) i.icon.icon-social,
html:has(.scenario-badge) i.icon.icon-settings,
html:has(.scenario-badge) i.icon.icon-book,
html:has(.scenario-badge) i.icon.icon-close,
html:has(.scenario-badge) i.icon.icon-info::before,
html:has(.scenario-badge) i.icon.icon-social::before,
html:has(.scenario-badge) i.icon.icon-settings::before,
html:has(.scenario-badge) i.icon.icon-book::before,
html:has(.scenario-badge) i.icon.icon-close::before { color: #ffbe0e !important; }

/* Hamburger menu icons on narrow screens (class names are a best guess: icon-menu and variants) */
html:has(.scenario-badge) i.icon.icon-more,
html:has(.scenario-badge) i.icon.icon-more::before,
html:has(.scenario-badge) i.icon[class*="icon-menu"],
html:has(.scenario-badge) i.icon[class*="icon-menu"]::before,
html:has(.scenario-badge) i.icon[class*="icon-toc"],
html:has(.scenario-badge) i.icon[class*="icon-toc"]::before,
html:has(.scenario-badge) i.icon[class*="icon-hamburger"],
html:has(.scenario-badge) i.icon[class*="icon-hamburger"]::before { color: #ffbe0e !important; }

/* Form controls (radio buttons, checkboxes, dropdowns, inputs) follow LiaScript's highlight colour: neutral grey here */
.lia-slide__content:has(.scenario-badge) { --color-highlight: 90, 95, 105; --color-highlight-dark: 170, 175, 185; }
/* "Check" buttons: yellow fill, soft-black text */
.lia-slide__content:has(.scenario-badge) .lia-quiz__check,
.lia-slide__content:has(.scenario-badge) .lia-quiz__check.lia-btn {
  background: #ffbe0e; border-color: #ffbe0e; color: #1d1e24; font-weight: 700;
}
.lia-slide__content:has(.scenario-badge) .lia-quiz__check:hover:not(:disabled) { background: #ffcd45; border-color: #ffcd45; }
.lia-slide__content:has(.scenario-badge) .lia-quiz__check:disabled { opacity: .45; }

/* "Next page" button: yellow, only while a scenario page is on screen (the button sits outside the page content, so match from <html>) */
/* Back, page number and forward are all yellow: the buttons plus whatever wraps them */
html:has(.scenario-badge) #lia-btn-next,
html:has(.scenario-badge) #lia-btn-prev,
html:has(.scenario-badge) [id*="btn-next"],
html:has(.scenario-badge) [id*="btn-prev"],
html:has(.scenario-badge) :has(> [id*="btn-next"]):not(body):not(html):not(main),
html:has(.scenario-badge) :has(> [id*="btn-next"]):not(body):not(html):not(main) > * {
  background: #ffbe0e; border-color: #ffbe0e; color: #1d1e24; font-weight: 700;
}
html:has(.scenario-badge) #lia-btn-next:hover:not(:disabled),
html:has(.scenario-badge) #lia-btn-prev:hover:not(:disabled),
html:has(.scenario-badge) [id*="btn-next"]:hover:not(:disabled),
html:has(.scenario-badge) [id*="btn-prev"]:hover:not(:disabled) { background: #ffcd45; border-color: #ffcd45; }
html:has(.scenario-badge) [id*="btn-next"] *, html:has(.scenario-badge) [id*="btn-prev"] * { color: #1d1e24; }

/* Progress bar: yellow fill, only on scenario pages (class names are a best guess, so several forms are covered) */
html:has(.scenario-badge) div.lia-progress,
html:has(.scenario-badge) .lia-progress,
html:has(.scenario-badge) .lia-progress__bar,
html:has(.scenario-badge) .lia-progress-bar,
html:has(.scenario-badge) .lia-header__progress > *,
html:has(.scenario-badge) [class*="lia-progress"] > div,
html:has(.scenario-badge) [class*="lia-progress"] > span { background: #ffbe0e !important; background-color: #ffbe0e !important; }
html:has(.scenario-badge) progress { accent-color: #ffbe0e; }
html:has(.scenario-badge) progress::-webkit-progress-value { background: #ffbe0e; }
html:has(.scenario-badge) progress::-moz-progress-bar { background: #ffbe0e; }

/* Reflection (survey) text field */
.lia-slide__content:has(.scenario-badge) textarea, .lia-slide__content:has(.scenario-badge) .lia-textarea,
.lia-slide__content:has(.scenario-badge) .lia-survey input[type=text] { border-color: #5a5f69; accent-color: #5a5f69; }
.lia-slide__content:has(.scenario-badge) textarea:focus, .lia-slide__content:has(.scenario-badge) .lia-textarea:focus,
.lia-slide__content:has(.scenario-badge) .lia-survey input[type=text]:focus {
  outline-color: #5a5f69; box-shadow: 0 0 0 3px rgba(90, 95, 105, .35);
}

/* Direct overrides in case the controls do not read the variable above */
.lia-slide__content:has(.scenario-badge) input, .lia-slide__content:has(.scenario-badge) select { accent-color: #5a5f69; }
.lia-slide__content:has(.scenario-badge) .lia-radio:not(.is-success):not(.is-failure), .lia-slide__content:has(.scenario-badge) .lia-checkbox:not(.is-success):not(.is-failure),
.lia-slide__content:has(.scenario-badge) .lia-dropdown:not(.is-success):not(.is-failure), .lia-slide__content:has(.scenario-badge) .lia-input:not(.is-success):not(.is-failure) {
  border-color: #5a5f69; color: #1d1e24;
}
.lia-slide__content:has(.scenario-badge) .lia-radio:not(.is-success):not(.is-failure):checked, .lia-slide__content:has(.scenario-badge) .lia-checkbox:not(.is-success):not(.is-failure):checked {
  background-color: #5a5f69; border-color: #5a5f69;
}
.lia-slide__content:has(.scenario-badge) .lia-radio:not(.is-success):not(.is-failure):focus, .lia-slide__content:has(.scenario-badge) .lia-checkbox:not(.is-success):not(.is-failure):focus,
.lia-slide__content:has(.scenario-badge) .lia-dropdown:not(.is-success):not(.is-failure):focus, .lia-slide__content:has(.scenario-badge) .lia-input:not(.is-success):not(.is-failure):focus {
  outline-color: #5a5f69; box-shadow: 0 0 0 3px rgba(90, 95, 105, .35);
}
.lia-slide__content:has(.scenario-badge) blockquote { border-left-color: #ffbe0e; }
.lia-slide__content:has(.scenario-badge) .lia-table__head th,
.lia-slide__content:has(.scenario-badge) .lia-table__head td { border-bottom-color: #ffbe0e; }
.lia-slide__content:has(.scenario-badge) a:not(.lia-btn),
.lia-slide__content:has(.scenario-badge) details > summary { text-decoration-color: #ffbe0e; }
.lia-slide__content:has(.scenario-badge) .lia-code--inline { border-color: #ffbe0e; }
.lia-slide__content:has(.scenario-badge) h2,
.lia-slide__content:has(.scenario-badge) h3 { border-bottom: 3px solid #ffbe0e; padding-bottom: .6rem; }

/* ASCII diagrams (drawn as SVG with almost no margin): breathing room and a light border */
.lia-slide__content svg[viewBox][style*="background-color"] {
  box-sizing: content-box; padding: 2.4rem 3rem; max-width: calc(100% - 6rem); height: auto;
  border: 1px solid rgba(128, 128, 128, .35); border-radius: .8rem;
}

/* Section titles on learning pages: numbered badge, a rule above and more space, so the sections read as steps.
   The titles are h5 elements (underlined headings). Scenario pages already number their steps, so they are excluded. */
.lia-slide__content { counter-reset: lesson-section; }
.lia-slide__content:not(:has(.scenario-badge)) h5 {
  counter-increment: lesson-section;
  margin-top: 5rem; padding-top: 2rem; border-top: 2px solid rgba(128, 128, 128, .35);
  display: flex; align-items: center; gap: 1.2rem;
}
.lia-slide__content:not(:has(.scenario-badge)) h5::before {
  content: counter(lesson-section);
  flex: none; width: 2em; height: 2em; border-radius: 50%;
  display: inline-flex; align-items: center; justify-content: center;
  background: #3b88ff; color: #1d1e24; font-size: .46em; font-weight: 700;
}

/* All pages (graded scenario and ungraded feature checks): the "right answer" line under a question in dark green, like the red "not yet given" line (LiaScript uses .lia-quiz__feedback.text-success) */
.lia-slide__content .lia-quiz__feedback.text-success { color: #006b1b; font-weight: 700; }
html.lia-variant-dark .lia-slide__content .lia-quiz__feedback.text-success { color: #3ddc6a; }
/* ...and both messages get a tinted panel so they stand out from the text around them */
.lia-slide__content .lia-quiz__feedback.text-success,
.lia-slide__content .lia-quiz__feedback.text-error {
  display: block; padding: 1rem 1.6rem; margin-top: 1.2rem; border-radius: .6rem;
}
.lia-slide__content .lia-quiz__feedback.text-success { background: rgba(0, 219, 51, .16); }
.lia-slide__content .lia-quiz__feedback.text-error { background: rgba(220, 38, 38, .12); color: #b00020; font-weight: 700; }
html.lia-variant-dark .lia-slide__content .lia-quiz__feedback.text-error { color: #ff8a9b; }
/* When the answer is right: the "right answer" line and the explanation are two separate green boxes with the same rounded corners */
.lia-slide__content .lia-quiz:has(.lia-quiz__feedback.text-success) { margin-bottom: 1.2rem; }
.lia-slide__content *:has(.lia-quiz__feedback.text-success) > .lia-quiz__solution {
  background: rgba(0, 219, 51, .16); margin: 0 0 1.2rem; padding: 1rem 1.6rem; border-radius: .6rem;
}
.lia-slide__content *:has(.lia-quiz__feedback.text-success) > .lia-quiz__solution > :first-child { margin-top: 0; }
.lia-slide__content *:has(.lia-quiz__feedback.text-success) > .lia-quiz__solution > :last-child { margin-bottom: 0; }

/* Hide the numbered blue circles that LiaScript puts next to {{n}} step reveals */
.lia-effect__circle { display: none !important; }

/* Merchant message: looks like an incoming chat message, not a callout */
.merchant-msg {
  max-width: 62rem; margin-block: 2.4rem; padding: 1.6rem 2rem;
  background: rgba(128, 128, 128, .1); border: 2px solid rgba(128, 128, 128, .45); border-radius: 1.6rem;
}
.merchant-msg__meta {
  display: flex; align-items: center; gap: 1rem; margin-bottom: 1.2rem; padding-bottom: 1.2rem;
  border-bottom: 1px solid rgba(128, 128, 128, .35); font-size: .93em;
}
.merchant-msg__avatar {
  width: 2.4em; height: 2.4em; border-radius: 50%; flex: none;
  display: flex; align-items: center; justify-content: center;
  background: #ffbe0e; color: #1d1e24; font-weight: 700; font-size: 1.07em;
}
.merchant-msg__name { font-weight: 700; }
.merchant-msg__tag { opacity: .7; }
.merchant-msg__bubble {
  font-size: 1.07em; line-height: 1.6;
}

/* Figure captions: LiaScript sets the fixed keyword "small", which ignores the text-size setting */
.lia-slide__content figure figcaption { font-size: .87em; }

/* "Linky" divider: three squares in the logo colours (orange, green, blue) */
hr {
  border: 0; height: 14px; margin: 2rem 0 1rem;
  background: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='74' height='14' viewBox='0 0 74 14'><rect width='14' height='14' fill='%23FFBE0E'/><rect x='20' width='14' height='14' fill='%2300DB33'/><rect x='40' width='14' height='14' fill='%233B88FF'/></svg>") no-repeat left center;
}

/* Interactive elements (style gallery). Sizes are in em so they follow the text size setting. */
.ie-flip { display: block; position: relative; max-width: 22em; margin: 1em 0; cursor: pointer; perspective: 800px; }
.ie-flip input { position: absolute; opacity: 0; width: 100%; height: 100%; margin: 0; cursor: pointer; z-index: 2; }
.ie-flip-in { display: grid; min-height: 8em; transition: transform 0.5s; transform-style: preserve-3d; }
.ie-flip-face { grid-area: 1 / 1; display: flex; align-items: center; justify-content: center; padding: 1em; text-align: center; border: 2px solid #3b88ff; border-radius: 8px; backface-visibility: hidden; -webkit-backface-visibility: hidden; }
.ie-flip-front { background: #e8f0ff; color: #12233f; font-weight: 700; }
.ie-flip-back { background: #eef0f3; color: #1d1e24; border-color: #4b5160; transform: rotateY(180deg); }
.ie-flip input:checked + .ie-flip-in { transform: rotateY(180deg); }
.ie-flip input:focus-visible + .ie-flip-in { outline: 3px solid #1a56c4; outline-offset: 3px; }
@media (prefers-reduced-motion: reduce) {
  .ie-flip-in { transition: none; }
}

.ie-tabs { display: flex; flex-wrap: wrap; margin: 1em 0; }
.ie-tabs input { position: absolute; opacity: 0; width: 1px; height: 1px; }
.ie-tabs label { padding: 0.5em 1em; border: 1px solid #9aa5bd; border-bottom: none; border-radius: 6px 6px 0 0; background: #eef1f7; color: #12233f; font-weight: 700; cursor: pointer; }
.ie-tabs input:focus-visible + label { outline: 3px solid #1a56c4; outline-offset: -3px; }
.ie-tab-panel { display: none; width: 100%; order: 10; padding: 1em; border: 1px solid #9aa5bd; }
.ie-tabs input:nth-of-type(1):checked + label, .ie-tabs input:nth-of-type(2):checked + label, .ie-tabs input:nth-of-type(3):checked + label { background: #4b5160; border-color: #4b5160; color: #ffffff; }
.ie-tabs input:nth-of-type(1):checked ~ .ie-tab-panel:nth-of-type(1) { display: block; }
.ie-tabs input:nth-of-type(2):checked ~ .ie-tab-panel:nth-of-type(2) { display: block; }
.ie-tabs input:nth-of-type(3):checked ~ .ie-tab-panel:nth-of-type(3) { display: block; }

.ie-tip { position: relative; border-bottom: 2px dotted #3b88ff; cursor: help; }
.ie-tip-text { display: none; position: absolute; left: 0; top: 100%; z-index: 5; width: 16em; max-width: 80vw; padding: 0.5em 0.75em; border-radius: 6px; background: #4b5160; color: #ffffff; font-size: 1em; line-height: 1.4; font-weight: 400; }
.ie-tip:hover .ie-tip-text, .ie-tip:focus .ie-tip-text, .ie-tip:focus-within .ie-tip-text { display: block; }
.ie-tip:focus-visible { outline: 3px solid #1a56c4; outline-offset: 2px; }
@end

@onload
(function () {
  var icon = "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAA7YAAAO2CAMAAADrJPuqAAAAJFBMVEVMaXE7iP8A4lr8rwD8rwAA4lo7iP8A4loA4lr8rwA7iP8A4loM1iXFAAAACXRSTlMAgIDAgMBAYEAdsRNeAAAACXBIWXMAACxKAAAsSgF3enRNAAATc0lEQVR4nO3TgU0DQQDEwFyAT4D++6WJF9JqPDXYD91nBunV8r4zSK+W17SL9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5+gCb9Gp5HxmkV5skSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkSZIkScJLkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiRJkiT5L+9n9rzuquM62XM9nr/Z83XXtucne07bTmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpbWttualta225qW1rbbmpb2nm8n9nzumvb62TNOdcfXCulcMZLhpMAAAAASUVORK5CYII=";
  document.querySelectorAll("link[rel~=icon], link[rel=apple-touch-icon]").forEach(function (l) { l.remove(); });
  ["icon", "apple-touch-icon"].forEach(function (rel) {
    var l = document.createElement("link");
    l.rel = rel; l.type = "image/png"; l.href = icon;
    document.head.appendChild(l);
  });
})();

/* Chart colours: LiaScript draws table charts with a fixed purple-blue palette and has no colour option.
   Add the Shoptet palette to every chart option: the exact brand colours (dark grey first, then orange, blue, green). Bright colours have low contrast on
   white, so bars show their values as labels and pie slices are separated by white borders. If LiaScript changes, the charts fall back to their default colours. */
(function () {
  var COLORS = ["#4b5160", "#ffbe0e", "#3b88ff", "#00db33"];
  var SLICE_BORDER = { borderColor: "#ffffff", borderWidth: 2 };
  customElements.whenDefined("lia-chart").then(function (Chart) {
    var original = Chart.prototype.translateTexts;
    if (typeof original !== "function") return;
    Chart.prototype.translateTexts = function () {
      var option = original.apply(this, arguments);
      if (option && typeof option === "object") {
        if (!option.color) option.color = COLORS;
        (option.series || []).forEach(function (s) {
          if (!s) return;
          if (s.type === "pie" && !s.itemStyle) s.itemStyle = SLICE_BORDER;
          if (s.type === "bar") s.label = { show: true, position: "top", color: "#1d1e24", fontWeight: "bold" };
          if (s.type === "line") {
            if (!s.lineStyle) s.lineStyle = { width: 4 };
            if (s.symbolSize === undefined) s.symbolSize = 10;
            if (!s.label) s.label = { show: true, position: "top", color: "#1d1e24", fontWeight: "bold" };
          }
        });
      }
      return option;
    };
    document.querySelectorAll("lia-chart").forEach(function (el) { if (el.updateChart) el.updateChart(); });
  });
})();
@end
-->

# Školení podpory Shoptet NEO

> **Testovací kurz.** Tři stránky o funkcích, rozdělené do tří bloků.
> Každá stránka končí krátkým ověřením znalostí. Ověření se nehodnotí, můžete je tedy zkoušet, kolikrát chcete.

**Jak kurz používat**

| <span aria-hidden="true">🧭</span> Orientace | <span aria-hidden="true">📖</span> Učení | <span aria-hidden="true">✅</span> Ověření |
|---|---|---|
| Otevřete menu vlevo a rozbalte blok, ve kterém uvidíte jeho stránky. | Každá stránka vysvětluje, co funkce dělá a jak se chová. | Na konci stránky najdete ověření znalostí. |

**Mapa kurzu**

| Blok | Stránka |
|---|---|
| <span aria-hidden="true">📣</span> Blok 1 | [Slevové kupóny](#slevové-kupóny) |
| <span aria-hidden="true">📣</span> Blok 1 | [Scénář: Přihlášení, které přestalo fungovat](#scénář-přihlášení-které-přestalo-fungovat) |
| <span aria-hidden="true">📦</span> Blok 2 | [Dodací listy](#dodací-listy) |
| <span aria-hidden="true">⚙️</span> Blok 3 | [Zpracování objednávek](#zpracování-objednávek) |


## Blok 1

Vítejte v **bloku 1**. Tento blok se věnuje marketingové funkci, která pomocí kódu snižuje cenu objednávky.

| Stránka | Co se naučíte |
|---|---|
| [Slevové kupóny](#slevové-kupóny) | Jak fungují kupóny a šablony kupónů a kde je lze i nelze použít |
| [Scénář: Přihlášení, které přestalo fungovat](#scénář-přihlášení-které-přestalo-fungovat) | Ticket obchodníka v pěti krocích: problémy s přihlášením, nová měna a dotaz na fakturu |


### Slevové kupóny

> <span aria-hidden="true">🎟️</span> **Jednou větou:** slevový kupón je kód, který zákazník zadá v košíku a sníží tím cenu objednávky o procento nebo pevnou částku.

**Kde ho najdete:** `Marketing → Discount coupons`. Sekce má čtyři záložky: **Discount coupons**, **Templates**, **Settings** a **Export / Import**.

Co kupón umí
------------

| <span aria-hidden="true">💶</span> Sleva | <span aria-hidden="true">📅</span> Platnost | <span aria-hidden="true">🛒</span> Minimální košík | <span aria-hidden="true">🚚</span> Doprava | <span aria-hidden="true">🔁</span> Použití |
|---|---|---|---|---|
| Procento nebo pevná částka, která se odečte z **ceny zboží** v košíku | Nastavuje se pomocí **Valid from** a **Valid until**. Když pole *Valid until* zůstane prázdné, kupón nemá konec platnosti | Volitelná hodnota **From amount**, kterou musí košík dosáhnout | Může poskytnout **dopravu zdarma** | **Jednorázový** nebo **opakovaně použitelný** |

Provozovatel e-shopu může vytvořit **jeden kupón ručně** nebo **2 až 999 kupónů najednou**. Zákazníci zadávají kód na **stránce košíku v e-shopu**.

Základní stavební prvky
-----------------------

Každý kupón patří k nějaké **šabloně**. Šablona určuje, *kdo* může kupón použít a *na které produkty*. Samotný kupón obsahuje kód, slevu a platnost.

```ascii
 +-----------------------+        +--------------------------+        +------------------+
 | ŠABLONA               |        | KUPÓN                    |        | KOŠÍK ZÁKAZNÍKA  |
 |                       | -----> |                          | -----> |                  |
 | kdo ho může použít    |        | kód, sleva, platnost     |        | zadaný kód,      |
 | na které produkty     |        | minimální košík, doprava |        | uplatněná sleva  |
 +-----------------------+        +--------------------------+        +------------------+
```

Vytvoření kupónů
----------------

| Pole | K čemu slouží |
|---|---|
| **Add 1 coupon** / **Add more coupons** | Volba jednoho kupónu nebo dávky |
| **Number of coupons** | Velikost dávky, od **2 do 999** |
| **Code** | Zadává se ručně, **maximálně 16 znaků**. Kromě písmen a číslic byly přijaty také pomlčka, podtržítko a vykřičník |
| **Discount type** a **Discount** | Pevná částka (s měnou) nebo procento |
| **Template** | Šablona, ke které kupón patří |
| **Valid from / Valid until** | Období platnosti |
| **From amount** | Minimální hodnota košíku |
| **Multiple usability** | Zaškrtnutím vznikne opakovaně použitelný kupón |

> <span aria-hidden="true">💡</span> **Dávky:** kódy v dávce se **generují automaticky**, takže je nelze zvolit. Dávku můžete spustit znovu, kolikrát potřebujete.

Možnosti dopravy
----------------

Nastavení **Shipping price** určuje, z jaké hodnoty košíku se vypočítá cena dopravy:

| Možnost | Význam |
|---|---|
| **According to cart value before any discounts** | Doprava se účtuje podle plné hodnoty košíku |
| **According to shown cart value** | Doprava se účtuje podle hodnoty zobrazené po slevě |
| **Free** | Kupón poskytuje dopravu zdarma |

Šablony: kdo a co
-----------------

**Kdo?** Šablonu lze omezit na jednu **Customer group** (zákaznickou skupinu). Šablona s *prázdnou* zákaznickou skupinou platí pro **všechny skupiny** a také pro zákazníky, kteří **nejsou registrovaní**.

**Co?** Šablona vybírá produkty jedním ze dvou režimů:

| <span aria-hidden="true">🧩</span> Produkty podle parametrů | <span aria-hidden="true">📋</span> Konkrétní produkty |
|---|---|
| Používá **Categories**, **Manufacturers** a **Product flags** | Vyjmenujete přesné produkty |
| Produkt musí splňovat **všechna tři nastavení současně** | Kupón platí jen pro vyjmenované produkty |
| | Nastavení kategorie, výrobce a příznaků se **ignorují** |

<details>
<summary><b>Pravidla parametrů podrobně</b></summary>

- **Categories:** produkt musí být *alespoň v jedné* vybrané kategorii (nemusí jít o jeho výchozí kategorii). Volba *Apply for all categories* omezení zruší. Když **není vybraná žádná kategorie, kupón neplatí pro žádný produkt.**
- **Manufacturers:** produkt musí mít jednoho z vybraných výrobců. Volba *Apply for all manufacturers* zahrnuje i produkty bez výrobce. Pokud je kupón omezen na konkrétní výrobce, produkt bez výrobce kupón nesplňuje.
- **Product flags:** každý příznak je nastaven na *Any state*, *Must be set* nebo *Must not be set*. Produkt musí odpovídat každému nastavení příznaku.

</details>

> <span aria-hidden="true">⚠️</span> **Oprávnění produktu:** kupón se uplatní jen na produkty nebo varianty, které **slevové kupóny povolují**. Nastavení je v *záložce s cenami* v detailu produktu a v přehledu *Products → Discounts*. U produktu s variantami se nastavuje **pro každou variantu zvlášť**.

![Přehled produktů v administraci Shoptetu. Menu Products vlevo obsahuje položku "Allowed Discounts".](img/demo-screenshot.png "Přehled produktů v administraci. Menu Products obsahuje položku Allowed Discounts.")

*<span aria-hidden="true">📸</span> Zástupný snímek obrazovky: přehled produktů. Finální verze zvýrazní, kde se nastavuje oprávnění pro kupóny.*

Omezení
-------

- <span aria-hidden="true">🚫</span> **Jeden kupón na objednávku.** Několik kupónů v jedné objednávce není možné.
- <span aria-hidden="true">❌</span> Po uplatnění kupónu pole pro kód z košíku zmizí. Chce-li zákazník použít jiný kód, musí nejdřív uplatněný kupón odebrat tlačítkem **X**.

<details>
<summary><b>Okrajové případy: proč košík může kupón odmítnout</b></summary>

Košík kupón odmítne, když:

| Důvod | Podrobnosti |
|---|---|
| Problém s kódem | Kód se nenašel, ještě neplatí, vypršel nebo je vyčerpaný |
| Žádné vhodné položky | Žádná položka v košíku se pro kupón nehodí |
| Pod minimem | Vhodné položky jsou pod hodnotou **From amount** |
| Špatná zákaznická skupina | Kupón je určen pro jinou skupinu |
| Špatná měna | Kupón s pevnou částkou je vázaný na měnu a košík používá jinou |

Hodnota **From amount** se porovnává s **cenou vhodných položek včetně DPH**, ne s celým košíkem.

</details>

<hr>

Ověření znalostí
----------------

Provozovatel e-shopu plánuje newsletterovou kampaň a potřebuje **500 různých jednorázových kódů**. Jak je správně vytvořit?

<!-- data-score="0" -->
- [( )] Zvolit **Add 1 coupon** a 500krát to ručně zopakovat
- [(X)] Zvolit **Add more coupons** a jako počet kupónů zadat 500
- [( )] Zvolit **Add more coupons**, zadat 1,000 a polovinu pak smazat
- [( )] Vytvořit jeden kupón a zaškrtnout **Multiple usability**
***********************************************************

**Správně.** *Add more coupons* vytvoří 2 až 999 kupónů najednou s automaticky generovanými kódy. Jeden kupón s volbou *Multiple usability* by byl jeden sdílený kód, ne 500 různých. Dávka nemůže přesáhnout 999.

***********************************************************


### Scénář: Přihlášení, které přestalo fungovat

<div class="scenario-badge">Scénář · Ticket 1</div>

<!--
VERIFY před vydáním ve skutečném e-shopu: cesta v menu k seznamu uživatelů; přesné názvy nastavení
blokace IP adres a dvoufázového ověření; cesta v menu k Měnám. Data v grafu níže jsou smyšlená.
-->

> <span aria-hidden="true">🎫</span> **Scénář.** Jste agent NEO a právě vám dorazil tento ticket. Projděte ho krok za krokem. Každý krok odhalí ten další. Tyto kontroly se nehodnotí.

{{0}}
******************************

<div class="merchant-msg">
  <div class="merchant-msg__meta">
    <span class="merchant-msg__avatar" aria-hidden="true">Z</span>
    <span><span class="merchant-msg__name">Zákazník</span> <span class="merchant-msg__tag">· <span aria-hidden="true">✉️</span> Nový ticket na podporu</span></span>
  </div>
  <div class="merchant-msg__bubble">Naše kolegyně ze skladu se od včerejška nemůže přihlásit. Heslo má správně. Také bychom chtěli přijímat objednávky v EUR pro naše slovenské zákazníky.</div>
</div>

******************************

Krok 1: Kdo se může přihlásit?
------------------------------

{{1}}
******************************

Heslo má správné, ale přesto se nemůže přihlásit. Co zkontrolujete jako první?

<!-- data-score="1" -->
- [( )] Znovu jí resetuji heslo
- [(X)] V seznamu uživatelů (Nastavení → Administrace → Správci obchodu) zkontroluji, že je její účet aktivní a má přiřazené oprávnění <!-- Path and "oprávnění" confirmed: podpora.shoptet.cz/spravci-obchodu/. CHECK: the article does not describe an active/inactive switch, only rights, delete and the login list. -->
- [( )] Požádám Shoptet o reset celého e-shopu
[[?]] Zamyslete se, co by reset hesla změnil a co ne.
*****

**Správně.** Správné heslo bez přístupu obvykle znamená, že je účet neaktivní nebo nemá přiřazenou roli.

*****

******************************

Krok 2: Kdy to začalo?
----------------------

{{2}}
******************************

Selhání přihlášení začala v jeden konkrétní den. Podívejte se na graf (ukázková data).

<!-- data-type="linechart" data-title="Neúspěšná přihlášení za den (ukázková data)" -->
| Datum      | Neúspěšná přihlášení |
|------------|---------------------:|
| 2026-11-22 |             0 |
| 2026-11-23 |             1 |
| 2026-11-24 |             9 |
| 2026-11-25 |            12 |

Který den problém začal?

<!-- data-score="1" -->
- [( )] 22. listopadu
- [( )] 23. listopadu
- [(X)] 24. listopadu
[[?]] Hledejte první den, kdy číslo skokově vzroste.
*****

**Správně.** Selhání skokově vzrostla 24. listopadu, tedy v den, kdy byl účet změněn. *(Ukázková data.)*

*****

******************************

Krok 3: Co dalšího může přihlášení zablokovat?
----------------------------------------------

{{3}}
******************************

Co může zaměstnanci zabránit v přihlášení se správným heslem, nebo vám ukáže, proč se nemůže přihlásit? *(Vyberte všechny správné možnosti.)*

<!-- data-score="1" -->
- [[X]] Seznam přihlašování, který ukazuje její neúspěšné pokusy s datem, IP adresou a stavem <!-- Confirmed: Nastavení → Administrace → Správci obchodu, záložka Seznam přihlašování (podpora.shoptet.cz/spravci-obchodu/). -->
- [[X]] Deaktivovaný uživatelský účet
- [[X]] Dvoufázové ověření na novém zařízení, které ještě není nastavené <!-- Name confirmed: podpora.shoptet.cz/muj-ucet/ (Nastavení účtu → Dvoufázové ověření). -->
- [[ ]] Měna e-shopu
[[?]] Přemýšlejte o tom, co rozhoduje o tom, kdo se může přihlásit, nebo co zaznamenává pokusy o přihlášení, ne o nastaveních týkajících se peněz.
*****

**Správně.** Deaktivovaný účet i chybějící nastavení dvoufázového ověření mohou každé samo zabránit přihlášení. Seznam přihlašování problém nezpůsobuje, ale ukazuje každý pokus s datem, IP adresou a stavem, takže je to první místo, kam se podívat.

*****

******************************

Krok 4: Požadavek na EUR
------------------------

{{4}}
******************************

Obchodník chce EUR pro slovenské zákazníky. Které nastavení použijete? Vyberte ho ze seznamu.

<!-- data-score="1" -->
[[ (Měny, kde se zadává i bankovní účet pro EUR) | Produkty | Zákazníci ]] <!-- Confirmed: Nastavení → Základní nastavení → Měny, bank account per currency (podpora.shoptet.cz/meny/). Adding extra currencies needs the add-on "Cizí měny". -->

*****

**Správně.** Měny se nastavují na jednom místě a každá měna má vlastní číslo bankovního účtu.

*****

> <span aria-hidden="true">💡</span> **Tip:** obchodníci často zapomínají na číslo bankovního účtu pro novou měnu. Zkontrolujte ho, než ticket uzavřete.

******************************

Krok 5: Dotaz na fakturu
------------------------

{{5}}
******************************

Obchodník tvrdí, že faktura za základní tarif je špatně, a ptá se také na fakturu za doplněk. Co uděláte?

<!-- data-score="1" -->
- [( )] Opravím obě faktury sám
- [(X)] Opravím fakturu za základní tarif a fakturu za doplněk předám Shoptetu
- [( )] Obě faktury předám Shoptetu
*****

**Správně.** Agenti NEO řeší fakturaci pouze za základní tarif. Faktury za doplňky patří Shoptetu.

*****

******************************

Reflexe
-------

{{6}}
******************************

Vysvětlete obchodníkovi vlastními slovy, proč musí mít nové zařízení nastavené dvoufázové ověření, než se kolegyně může přihlásit. Tato odpověď se nehodnotí.

[[___]]

******************************


## Blok 2

Vítejte v **bloku 2**. Tento blok se věnuje dokladům, které doprovázejí objednávku.

| Stránka | Co se naučíte |
|---|---|
| [Dodací listy](#dodací-listy) | Jak dodací listy vytvářet, upravovat a rozumět jim |


### Dodací listy

> <span aria-hidden="true">📦</span> **Jednou větou:** dodací list potvrzuje, že bylo zboží předáno zákazníkovi. **Není** to účetní doklad, ale může sloužit jako **doklad o doručení**.

**Kde ho najdete:** `Orders → Delivery Notes`. Kliknutím na kód dodacího listu otevřete jeho detail.

Proč ho používat?
-----------------

| <span aria-hidden="true">🚚</span> Sledování | <span aria-hidden="true">🤝</span> Důkaz | <span aria-hidden="true">🛠️</span> Spory |
|---|---|---|
| Přehled o tom, co bylo odesláno | Důkaz fyzického předání | Pomáhá vyjasnit reklamace |

Dva způsoby vytvoření dodacího listu
------------------------------------

| | <span aria-hidden="true">🧾</span> Z objednávky | <span aria-hidden="true">➕</span> Ze seznamu |
|---|---|---|
| **Jak** | Detail objednávky → menu **Document** → **Create delivery note** | `Orders → Delivery Notes` → **Add** |
| **Propojení s objednávkou?** | Ano, automaticky | Jen když zadáte **Order code** |
| **Zkopírované údaje** | Kontakt, adresy, IČO, DIČ, jazyk a položky | Nic, pokud nezadáte kód objednávky |
| **Vhodné pro** | Běžný případ | Dodací list bez objednávky nebo její pozdější propojení |

```ascii
 +-------------+   menu Document   +------------------------+     +--------------+
 | OBJEDNÁVKA  | ----------------> | Create delivery note   | --> | DODACÍ LIST  |
 +-------------+                   +------------------------+     +--------------+
       ^                                                                 |
       +------------------- Go to delivery note -------------------------+
```

Jakmile má objednávka dodací list, menu **Document** nabízí také **Go to delivery note**.

> <span aria-hidden="true">ℹ️</span> **Hromadné vytváření není možné.** V přehledu objednávek nelze dodací listy vytvářet hromadně. Jeho položka *Create* nabízí jen **Proforma invoice** a **Invoice**.

Formulář Add
------------

| Pole | Povinné? | Poznámky |
|---|---|---|
| **Delivery note number** | <span aria-hidden="true">✅</span> Ano | Předvyplní se z číselné řady |
| **Issue date** | <span aria-hidden="true">✅</span> Ano | Používá výběr data |
| **Order code** | <span aria-hidden="true">➖</span> Ne | Prázdné: žádné údaje o zákazníkovi, žádné položky. Existující kód objednávky: dodací list se s ní propojí a zkopíruje se kontakt, fakturační adresa a položky |
| **Language** | <span aria-hidden="true">➖</span> Podmíněně | Zobrazuje se jen bez objednávky a jen pokud má e-shop víc jazyků na frontendu |
| **Internal order number** | <span aria-hidden="true">➖</span> Podmíněně | Zobrazuje se jen při zapnutém zavedení interního čísla objednávky |

> <span aria-hidden="true">🛑</span> **Když není nic nastaveno:** bez **číselné řady** pro dodací listy se formulář nahradí chybovou zprávou s odkazem na nastavení číslování.

Co se kopíruje z objednávky
---------------------------

| <span aria-hidden="true">✅</span> Kopíruje se | <span aria-hidden="true">❌</span> Nekopíruje se |
|---|---|
| Produkty | Položky jakéhokoli jiného typu |
| Dárky | Zrušené položky objednávky |
| Zálohy | |

Každá zkopírovaná položka si ponechá svůj **kód, název, název varianty, výrobce, jednotku, množství, hmotnost, poznámku a EAN**.

Úprava dodacího listu
---------------------

Na stránce detailu můžete upravit:

| Oblast | Jak |
|---|---|
| **Customer contact**, **Billing address**, **Shipping address** | Najeďte myší na sekci a použijte tlačítko **Modify** |
| **Issue date** (povinné) a **Order number** | Přímo v polích v záhlaví |
| **Remark** | Poznámka, která se **vytiskne na dodací list** |
| Záložka **Items** | Zobrazuje **Code**, **Item description** a **Qt.**. Položky přidáte tlačítkem **Add**, odeberete je tlačítkem **Delete item** (po potvrzení) |
| Záložka **History** | Zobrazuje každou změnu s datem, uživatelem a poznámkou |

> <span aria-hidden="true">🔒</span> **Číslo dodacího listu nelze po vytvoření změnit.**

<details>
<summary><b>Ruční přidání položky</b></summary>

Tlačítko **Add** pod tabulkou položek otevře dialog *Add Delivery Note Item* s těmito poli: **Product Code, EAN, Title, Variant, Quantity, Unit, Item type, Remark, Weight**.

**Item type** může být *Product, Product set, Second-hand product, Service* nebo *Gift*. Dialog nenabízí možnost celkové slevy.

</details>

<details>
<summary><b>Synchronizace s objednávkou</b></summary>

Když je v `Settings → Orders → Documents` zapnuto **Sync documents with order**, změna kontaktu zákazníka provedená v **objednávce** se zkopíruje do propojeného dodacího listu. Změna provedená v **dodacím listu** se zpět do objednávky **nekopíruje**.

</details>

<details>
<summary><b>Známá zvláštnost chybové zprávy</b></summary>

V anglické administraci testovacího e-shopu zní zpráva "numbering not set" takto: *"The credit note numbering sequence is not set..."*, i když se týká dodacích listů. Odkazuje přesto na správné nastavení.

</details>

<hr>

Ověření znalostí
----------------

Objednávka obsahuje tyto řádky. Které z nich se **zkopírují** do dodacího listu vytvořeného z této objednávky? *(Vyberte všechny správné odpovědi.)*

<!-- data-score="0" -->
- [[X]] Produkt
- [[X]] Dárek
- [[X]] Záloha
- [[ ]] Zrušený řádek produktu
- [[ ]] Položka jakéhokoli jiného typu
***********************************************************

**Správně.** Kopírují se jen **produkty, dárky a zálohy**. **Zrušené** položky objednávky a položky jiných typů se vynechají.

***********************************************************


## Blok 3

Vítejte v **bloku 3**. Tento blok se věnuje tomu, jak objednávka prochází vaším e-shopem a co může každý krok spustit.

| Stránka | Co se naučíte |
|---|---|
| [Zpracování objednávek](#zpracování-objednávek) | Stavy objednávek, automatické doklady, vychystávání a vychystávací seznamy |


### Zpracování objednávek

> <span aria-hidden="true">⚙️</span> **Jednou větou:** stavy objednávek jsou kroky, kterými objednávka prochází. Každý stav může při vstupu objednávky **vytvořit doklady, označit objednávku jako zaplacenou a odeslat e-mail**.

**Kde to najdete:** `Settings → Orders → Order Statuses`. Uvidíte všechny stavy a tlačítko **Add**.

Čtyři systémové stavy
---------------------

Čtyři stavy existují vždy. Jsou označené jako **systemic** (systémové) a **nelze je smazat**.

| Stav | Určeno pro |
|---|---|
| <span aria-hidden="true">🕓</span> **Pending** | Objednávky, které se ještě nezpracovávají |
| <span aria-hidden="true">🔧</span> **In process** | Objednávky, na kterých se pracuje |
| <span aria-hidden="true">✅</span> **Processed** | Zcela vyřízené objednávky |
| <span aria-hidden="true">🛑</span> **Cancelled** | Storno objednávek |

```ascii
 +---------+     +------------+     +-----------+
 | Pending | --> | In process | --> | Processed |
 +---------+     +------------+     +-----------+
       |
       v
 +-----------+      Vlastní stavy
 | Cancelled |      lze přidat a
 +-----------+      dát jim barvu.
```

> <span aria-hidden="true">💡</span> Názvy systémových stavů se ukládají **pro každý projekt, v jazyce e-shopu**. Nepřekládají se podle jazyka administrace.

Co stav umí
-----------

Každý stav, který přidáte (a každý systémový stav), má vlastní nastavení:

| Nastavení | Účinek |
|---|---|
| <span aria-hidden="true">🎨</span> **Color** | Barva písma čísla objednávky |
| <span aria-hidden="true">🖌️</span> **Background color** | Barva **celého řádku objednávky** |
| <span aria-hidden="true">🔗</span> **Change status of order items** | Stav každé položky se řídí stavem objednávky |
| <span aria-hidden="true">💰</span> **Mark order as paid** | Při vstupu objednávky do stavu nastaví *Payment* na **Paid**. Záložka History zaznamená "Order set as paid by state" |
| <span aria-hidden="true">📦</span> **Stock claim resolved** | Určuje, kdy se rezervace skladu považuje za vyřešenou. Nelze zapnout u stavu *Cancelled* a při vypnutém sledování rezervací skladu |
| <span aria-hidden="true">🙈</span> **Dont display in stocking** | Skryje objednávky v tomto stavu při naskladňování produktu. Nelze zapnout u stavů *Cancelled* a *Processed* |

> <span aria-hidden="true">⚠️</span> **Mark order as paid** se řídí *stavem*, bez ohledu na to, zda platba skutečně dorazila.

Automatické doklady
-------------------

V sekci **Generate documents** může stav při vstupu objednávky vytvořit tyto doklady:

| <span aria-hidden="true">🧾</span> Proforma faktura | <span aria-hidden="true">🧾</span> Faktura | <span aria-hidden="true">📦</span> Dodací list | <span aria-hidden="true">✔️</span> Doklad o zaplacení | <span aria-hidden="true">↩️</span> Dobropis |
|---|---|---|---|---|

Pravidla, která si zapamatujte:

1. Vyberte **platební metody** (Retail, Wholesale, External payments), pro které se doklad vytvoří. Seznam se zobrazí, jakmile je zaškrtnutý alespoň jeden doklad.
2. Pokud objednávka doklad **už má**, opětovný vstup do stavu druhý doklad **nevytvoří**.
3. **Dobropis** lze zaškrtnout u libovolného stavu, ale vytvoří se jen pro objednávku, která **už má fakturu**.
4. U stavu **Cancelled** se nabízí jen dobropis.

Výchozí stav
------------

Jeden stav je označený jako **Default**. Nové objednávky do něj vstupují a **Set default** v seznamu ho změní. Zákaznická skupina může mít také vlastní *Default order status*.

Ve výchozím stavu se **neodesílá žádný e-mail o stavu**. Odešle se místo něj systémový e-mail o *nové objednávce* a **doklady se přesto vytvářejí**.

Storno a sklad
--------------

| Akce | Co se stane se skladem |
|---|---|
| Nastavení objednávky do stavu **Cancelled** | Její položky se **vrátí na sklad** |
| Přesun stornované objednávky **zpět** do jiného stavu | Položky se ze skladu znovu **nevyskladní** |

Dokončení a vychystávací seznamy
--------------------------------

- **Záložka Picking:** v detailu objednávky označte každou položku tlačítkem **Pick** nebo všechny najednou tlačítkem **Pick all**. Počítadlo kusů umožňuje vychystat část množství. Když je vše vychystáno, záložka zobrazí *"Order is completed."*
- **Po dokončení:** v `Settings → Orders → Additional Settings` můžete zvolit stav, do kterého se objednávka po dokončení přesune (*After completion change order status to*, volitelné).
- **Vychystávací seznam:** v přehledu objednávek vyberte objednávky a použijte `Function → Print → Expedition`.
- Sady produktů se zpracovávají položku po položce a vychystávání může řídit čtečka čárových kódů.

Limity, které je dobré znát
---------------------------

- <span aria-hidden="true">🔢</span> Ve výchozím nastavení můžete vytvořit až **50 stavů**. Při dosažení limitu se uložení nezdaří s hláškou *"Reached limit %s user statuses."*
- <span aria-hidden="true">🚫</span> **Cancelled** nemůže být výchozím stavem.
- <span aria-hidden="true">🔒</span> U stavu **Cancelled** se nabízí jen dobropis a volba *Change status of order items* je vypnutá.

<details>
<summary><b>Okrajové případy</b></summary>

- Pořadí stavů v seznamu nastavení ovlivňuje jen karty stavů (záložky). **Přehled objednávek řadí podle ID stavu** vzestupně (-4, -3, -2, ...).
- **Řešení potíží:** pokud se rezervace skladu přestanou shodovat, zkontrolujte, zda nemá některá položka objednávky jiný stav než objednávka. Obvykle to způsobuje volba *Change status of order items*.

</details>

<hr>

Ověření znalostí
----------------

Doplňte věty výběrem správné možnosti.

<!-- data-score="0" -->
Objednávka už má fakturu. Vstoupí do stavu se zaškrtnutou volbou **Generate invoice**. Systém [[ (nevytvoří druhou fakturu) | vytvoří druhou fakturu | zobrazí chybu ]].

<!-- data-score="0" -->
Objednávka se nastaví do stavu **Cancelled**. Její položky [[ (se vrátí na sklad) | zůstanou mimo sklad | se smažou ]]. Pokud se objednávka později přesune zpět do jiného stavu, položky [[ (se ze skladu znovu nevyskladní) | se ze skladu znovu vyskladní ]].
***********************************************************

**Správné odpovědi:**

- Existující doklad se **nikdy nevytvoří dvakrát**.
- Stav *Cancelled* **vrací položky na sklad** a přesun objednávky zpět je **znovu nevyskladní**.

***********************************************************


## Galerie stylů

> **Galerie stylů.** Ukázkový obsah interaktivních prvků, které kurz zatím nepoužívá. Stylují se tady; před spuštěním kurzu tuto stránku odstraňte.

### Interaktivní prvky

Otočná karta
------------

Kliknutím nebo mezerníkem kartu otočíte.

@flipcard(Co je zdroj?,Místo, kde lze tvrzení znovu ověřit.)

@flipcard(Co je zastaralý článek?,Článek, který už neodpovídá produktu.)

Záložky
-------

@tabs(@uid,Přehled,Kroky,Poznámky,Přehled ukázkového tématu jednou větou.,Tři krátké kroky k ukázkovému tématu.,Poznámka k jedné časté chybě.)

Druhá skupina na stejné stránce musí fungovat nezávisle:

@tabs(@uid,Příčina,Oprava,Kontrola,Proč ukázkový problém vzniká.,Jak ukázkový problém opravit.,Jak ověřit, že oprava zabrala.)

Nápověda po najetí myší
-----------------------

Dobrý článek drží každý @tip(pojem ze slovníku,Krátké vysvětlení slova, které čtenář nemusí znát.) u jednoho jasného významu. Každý @tip(zdroj,Místo, kde lze tvrzení znovu ověřit.) by měl být v textu pojmenován.

Výlučná harmonika
-----------------

Tři položky sdílejí jedno jméno, takže otevření jedné ostatní zavře.

<details name="gallery-faq">
<summary>Jak dlouhý má být nadpis?</summary>

Dost krátký na rychlé přečtení a dost konkrétní, aby se články daly rozlišit.

</details>

<details name="gallery-faq">
<summary>Kam patří odpověď?</summary>

Do prvního odstavce, před jakékoli pozadí.

</details>

<details name="gallery-faq">
<summary>Kdy je článek zastaralý?</summary>

Když ho čtenář může následovat a produkt se už nechová tak, jak je napsáno.

</details>

Grafy z tabulek
---------------

<!-- data-type="barchart" data-title="Ukázkový počet zkontrolovaných článků za měsíc" data-xlabel="Měsíc" data-ylabel="Články" -->
| Měsíc | Články |
| ----- | ------ |
| Led   | 12     |
| Úno   | 18     |
| Bře   | 9      |
| Dub   | 15     |

<!-- data-type="piechart" data-transpose="true" data-title="Ukázková hlášení čtenářů podle důvodu" -->
| Důvod     | Hlášení |
| --------- | ------- |
| Chyba     | 14      |
| Nejasnost | 22      |
| Chybí     | 8       |
| Zastaralé | 16      |


### Video s textovým popisem

> **Testovací stránka.** Ukázkové video z veřejného demo účtu Cloudinary s textovým popisem pod ním. Před spuštěním kurzu tuto stránku odstraňte.

!?[Ukázkové video se psem](https://res.cloudinary.com/demo/video/upload/dog.mp4)

<details>
<summary>Textový popis videa</summary>

Toto je testovací popis ukázkového videa. Video je dlouhé 13 sekund a na obrazovce se v něm nezobrazuje žádný text.

Detailní záběr na malého psa s bílou, hnědou a světle hnědou srstí. Pes sedí na zeleném koberci a dívá se přímo vzhůru do kamery. Po chvíli nakloní hlavu na jednu stranu a v tom postoji vydrží do konce záběru.

</details>
