<!--
author:   Knowledge Enablement
version:  0.0.1
language: en
mode:     Textbook
tocDepth: 3
narrator: UK English Female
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

# Shoptet NEO Support Training

> **Test course.** Three feature pages, grouped into three blocks.
> Every page ends with a short knowledge check. These checks are not graded, so try them as often as you like.

**How to use this course**

| <span aria-hidden="true">🧭</span> Navigate | <span aria-hidden="true">📖</span> Learn | <span aria-hidden="true">✅</span> Check |
|---|---|---|
| Open the menu on the left and expand a block to see its pages. | Each page explains what the feature does and how it behaves. | Finish with the knowledge check at the bottom of the page. |

**Course map**

| Block | Page |
|---|---|
| <span aria-hidden="true">📣</span> Block 1 | [Discount Coupons](#discount-coupons) |
| <span aria-hidden="true">📣</span> Block 1 | [Scenario: The login that stopped working](#scenario-the-login-that-stopped-working) |
| <span aria-hidden="true">📦</span> Block 2 | [Delivery Notes](#delivery-notes) |
| <span aria-hidden="true">⚙️</span> Block 3 | [Order Processing](#order-processing) |


## Block 1

Welcome to **Block 1**. This block covers a marketing feature that lowers the price of an order with a code.

| Page | What you will learn |
|---|---|
| [Discount Coupons](#discount-coupons) | How coupons and coupon templates work, and where they can and cannot be used |
| [Scenario: The login that stopped working](#scenario-the-login-that-stopped-working) | A merchant ticket in five steps: login problems, a new currency and an invoice question |


### Discount Coupons

> <span aria-hidden="true">🎟️</span> **In one sentence:** a discount coupon is a code the customer enters in the cart to lower the price of an order, by a percentage or a fixed amount.

**Where to find it:** `Marketing → Discount coupons`. The section has four tabs: **Discount coupons**, **Templates**, **Settings** and **Export / Import**.

What a coupon can do
--------------------

| <span aria-hidden="true">💶</span> Discount | <span aria-hidden="true">📅</span> Validity | <span aria-hidden="true">🛒</span> Minimum cart | <span aria-hidden="true">🚚</span> Shipping | <span aria-hidden="true">🔁</span> Usage |
|---|---|---|---|---|
| A percentage or a fixed amount, subtracted from the **goods total** in the cart | Set with **Valid from** and **Valid until**. Leave *Valid until* empty for no end date | Optional **From amount** that the cart must reach | Can grant **free shipping** | **Single-use** or **reusable** |

A merchant can create **one coupon by hand** or **2 to 999 coupons at once**. Customers type the code on the **storefront cart page**.

The building blocks
-------------------

Every coupon belongs to a **template**. The template decides *who* can use the coupon and *on which products*. The coupon itself holds the code, the discount and the validity.

```ascii
 +-----------------------+        +--------------------------+        +------------------+
 | TEMPLATE              |        | COUPON                   |        | CUSTOMER CART    |
 |                       | -----> |                          | -----> |                  |
 | who can use it        |        | code, discount, validity |        | code entered,    |
 | which products        |        | minimum cart, shipping   |        | discount applied |
 +-----------------------+        +--------------------------+        +------------------+
```

Creating coupons
----------------

| Field | What it does |
|---|---|
| **Add 1 coupon** / **Add more coupons** | Choose one coupon or a batch |
| **Number of coupons** | Batch size, from **2 to 999** |
| **Code** | Chosen by hand, **max 16 characters**. A hyphen, an underscore and an exclamation mark were accepted, not only letters and digits |
| **Discount type** and **Discount** | Fixed amount (with currency) or percentage |
| **Template** | The template the coupon belongs to |
| **Valid from / Valid until** | The validity window |
| **From amount** | Minimum cart value |
| **Multiple usability** | Tick it for a reusable coupon |

> <span aria-hidden="true">💡</span> **Batches:** the codes of a batch are **generated automatically**, so you cannot choose them. You can run a batch again as often as you need.

Shipping options
----------------

The **Shipping price** setting decides which cart value the shipping price is based on:

| Option | Meaning |
|---|---|
| **According to cart value before any discounts** | Shipping is priced on the full cart value |
| **According to shown cart value** | Shipping is priced on the value shown after the discount |
| **Free** | The coupon grants free shipping |

Templates: who and what
-----------------------

**Who?** A template can be limited to one **Customer group**. A template with an *empty* customer group works for **every group**, and also for customers who are **not registered**.

**What?** A template picks products in one of two modes:

| <span aria-hidden="true">🧩</span> Products by parameters | <span aria-hidden="true">📋</span> Specific products |
|---|---|
| Uses **Categories**, **Manufacturers** and **Product flags** | You list the exact products |
| A product must match **all three settings at the same time** | Only the listed products qualify |
| | The category, manufacturer and flag settings are **ignored** |

<details>
<summary><b>Parameter rules in detail</b></summary>

- **Categories:** the product must be in *at least one* selected category (not necessarily its default one). *Apply for all categories* removes the restriction. With **no category selected, the coupon applies to no product.**
- **Manufacturers:** the product must have one of the selected manufacturers. *Apply for all manufacturers* also covers products without a manufacturer. If the coupon is limited to specific manufacturers, a product with no manufacturer does not qualify.
- **Product flags:** each flag is set to *Any state*, *Must be set* or *Must not be set*. The product must match every flag setting.

</details>

> <span aria-hidden="true">⚠️</span> **Product permission:** a coupon only applies to products or variants that **allow discount coupons**. The setting is in the *pricing tab* of the product detail and in the *Products → Discounts* overview. For a product with variants, it is set **per variant**.

![Products overview in the Shoptet admin. The Products menu on the left lists "Allowed Discounts".](img/demo-screenshot.png "Products overview in the admin. The Products menu has an Allowed Discounts entry.")

*<span aria-hidden="true">📸</span> Placeholder screenshot: the Products overview. The final version will highlight where the coupon permission is set.*

Limitations
-----------

- <span aria-hidden="true">🚫</span> **One coupon per order.** Several coupons in one order are not possible.
- <span aria-hidden="true">❌</span> Once a coupon is applied, the code field disappears from the cart. To use another code, the customer first removes the applied coupon with the **X** button.

<details>
<summary><b>Edge cases: why a cart can reject a coupon</b></summary>

The cart rejects a coupon when:

| Reason | Detail |
|---|---|
| Code problem | The code is not found, not yet valid, expired or used up |
| No eligible items | None of the cart items is eligible for the coupon |
| Below minimum | The eligible items are below **From amount** |
| Wrong customer group | The coupon is meant for another group |
| Wrong currency | A fixed-amount coupon is tied to a currency, and the cart uses a different one |

The **From amount** is compared with the **VAT-inclusive price of the eligible items**, not with the whole cart.

</details>

<hr>

Knowledge check
---------------

A merchant plans a newsletter campaign and needs **500 different single-use codes**. What is the right way to create them?

<!-- data-score="0" -->
- [( )] Add 1 coupon, repeated 500 times by hand
- [(X)] Choose **Add more coupons** and enter 500 as the number of coupons
- [( )] Choose **Add more coupons** and enter 1,000, then delete half of them
- [( )] Create one coupon and tick **Multiple usability**
***********************************************************

**Correct.** *Add more coupons* creates 2 to 999 coupons at once, with automatically generated codes. A single coupon with *Multiple usability* would be one shared code, not 500 different ones. A batch cannot go above 999.

***********************************************************


### Scenario: The login that stopped working

<div class="scenario-badge">Scenario · Ticket 1</div>

<!--
VERIFY in a real shop before release (English admin labels; the Czech paths were confirmed in the support
articles): Settings → Administration → Shop administrators (user list and login list); Two-factor
authentication in Account settings; Settings → General settings → Currencies. The chart data below is fictional.
-->

> <span aria-hidden="true">🎫</span> **Scenario.** You are a NEO agent and this ticket has just arrived. Work through it step by step. Each step reveals the next one. These checks are not graded.

{{0}}
******************************

<div class="merchant-msg">
  <div class="merchant-msg__meta">
    <span class="merchant-msg__avatar" aria-hidden="true">M</span>
    <span><span class="merchant-msg__name">Merchant</span> <span class="merchant-msg__tag">· <span aria-hidden="true">✉️</span> New support ticket</span></span>
  </div>
  <div class="merchant-msg__bubble">Our warehouse colleague can't log in since yesterday. Her password is correct. Also, we want to take orders in EUR for our Slovak customers.</div>
</div>

******************************

Step 1: Who can log in?
-----------------------

{{1}}
******************************

Her password is correct, but she still cannot log in. What do you check first?

<!-- data-score="1" -->
- [( )] Reset her password again
- [(X)] Check in the user list that her account is active and has a role
- [( )] Ask Shoptet to reset the whole shop
[[?]] Think about what a password reset would and would not change.
*****

**Correct.** A correct password with no access usually means the account is inactive or has no role.

*****

******************************

Step 2: When did it start?
--------------------------

{{2}}
******************************

Her login failures started on one day. Look at the chart (example data).

<!-- data-type="linechart" data-title="Failed logins per day (example data)" -->
| Date       | Failed logins |
|------------|--------------:|
| 2026-11-22 |             0 |
| 2026-11-23 |             1 |
| 2026-11-24 |             9 |
| 2026-11-25 |            12 |

On which day did the problem start?

<!-- data-score="1" -->
- [( )] 22 November
- [( )] 23 November
- [(X)] 24 November
[[?]] Look for the first day the number jumps.
*****

**Correct.** The failures jump on 24 November, which is the day the account was changed. *(Example data.)*

*****

******************************

Step 3: What else can block a login?
------------------------------------

{{3}}
******************************

Which of these can stop a staff member logging in with the correct password, or show you why she cannot? *(Select all that apply.)*

<!-- data-score="1" -->
- [[X]] The login list, which shows her failed attempts with date, IP address and status
- [[X]] A deactivated user account
- [[X]] Two-factor login on a new device that is not yet set up
- [[ ]] The shop currency
[[?]] Think about what decides who can log in, or records login attempts, not settings about money.
*****

**Correct.** A deactivated account and a missing two-factor set-up can each stop a login. The login list does not cause the problem, but it shows every attempt with its date, IP address and status, so it is the first place to look.

*****

******************************

Step 4: The EUR request
-----------------------

{{4}}
******************************

The merchant wants EUR for Slovak customers. Which setting do you use? Choose it from the list.

<!-- data-score="1" -->
[[ (Currencies, where the EUR bank account is also entered) | Products | Customers ]]

*****

**Correct.** Currencies are set up in one place, and each currency has its own bank account number.

*****

> <span aria-hidden="true">💡</span> **Tip:** merchants often forget the bank account number for a new currency. Check it before you close the ticket.

******************************

Step 5: The invoice question
----------------------------

{{5}}
******************************

The merchant says the base-tariff invoice is wrong, and also asks about an add-on invoice. What do you do?

<!-- data-score="1" -->
- [( )] Correct both invoices yourself
- [(X)] Correct the base-tariff invoice and escalate the add-on invoice to Shoptet
- [( )] Escalate both invoices to Shoptet
*****

**Correct.** NEO agents handle base-tariff invoicing only. Add-on invoices go to Shoptet.

*****

******************************

Reflection
----------

{{6}}
******************************

Explain to the merchant, in your own words, why a new device needs two-factor set-up before the colleague can log in. This answer is not graded.

[[___]]

******************************


## Block 2

Welcome to **Block 2**. This block covers the documents that go along with an order.

| Page | What you will learn |
|---|---|
| [Delivery Notes](#delivery-notes) | How to create, edit and understand delivery notes |


### Delivery Notes

> <span aria-hidden="true">📦</span> **In one sentence:** a delivery note confirms that goods were handed over to the customer. It is **not** an accounting document, but it can serve as **evidence of delivery**.

**Where to find it:** `Orders → Delivery Notes`. Click a note's code to open its detail.

Why use one?
------------

| <span aria-hidden="true">🚚</span> Tracking | <span aria-hidden="true">🤝</span> Evidence | <span aria-hidden="true">🛠️</span> Disputes |
|---|---|---|
| Follow what was shipped | Proof of physical handover | Helps to clear up complaints |

Two ways to create a delivery note
----------------------------------

| | <span aria-hidden="true">🧾</span> From an order | <span aria-hidden="true">➕</span> From the list |
|---|---|---|
| **How** | Order detail → **Document** menu → **Create delivery note** | `Orders → Delivery Notes` → **Add** |
| **Linked to an order?** | Yes, automatically | Only if you enter an **Order code** |
| **Data copied** | Contact, addresses, company ID, VAT ID, language and items | Nothing, unless you enter an order code |
| **Good for** | The normal case | A note without an order, or linking one afterwards |

```ascii
 +-----------+   Document menu   +----------------------+     +----------------+
 |   ORDER   | ----------------> |  Create delivery note | --> | DELIVERY NOTE  |
 +-----------+                   +----------------------+     +----------------+
       ^                                                              |
       +----------------------- Go to delivery note ------------------+
```

Once an order has a delivery note, the **Document** menu also shows **Go to delivery note**.

> <span aria-hidden="true">ℹ️</span> **No bulk creation.** The order overview cannot create delivery notes in bulk. Its *Create* entry offers only **Proforma invoice** and **Invoice**.

The Add form
------------

| Field | Required? | Notes |
|---|---|---|
| **Delivery note number** | <span aria-hidden="true">✅</span> Yes | Prefilled from the numbering series |
| **Issue date** | <span aria-hidden="true">✅</span> Yes | Uses a date picker |
| **Order code** | <span aria-hidden="true">➖</span> No | Empty: no customer data, no items. Existing order code: links it and copies contact, billing address and items |
| **Language** | <span aria-hidden="true">➖</span> Conditional | Shown only without an order, and only if the shop has more than one frontend language |
| **Internal order number** | <span aria-hidden="true">➖</span> Conditional | Shown only when the internal order number rollout is enabled |

> <span aria-hidden="true">🛑</span> **If nothing is set up:** without a **numbering series** for delivery notes, the form is replaced by an error message with a link to the numbering settings.

What is copied from the order
-----------------------------

| <span aria-hidden="true">✅</span> Copied | <span aria-hidden="true">❌</span> Not copied |
|---|---|
| Products | Items of any other type |
| Gifts | Canceled order items |
| Down payments | |

Each copied item keeps its **code, name, variant name, manufacturer, unit, amount, weight, remark and EAN**.

Editing a delivery note
-----------------------

On the detail page you can edit:

| Area | How |
|---|---|
| **Customer contact**, **Billing address**, **Shipping address** | Hover over the section and use the **Modify** button |
| **Issue date** (required) and **Order number** | Directly in the header fields |
| **Remark** | A note that is **printed on the delivery note** |
| **Items** tab | Lists **Code**, **Item description** and **Qt.**. Add items with **Add**, remove them with **Delete item** (after a confirmation) |
| **History** tab | Shows each change with date, user and remark |

> <span aria-hidden="true">🔒</span> **The delivery note number cannot be changed** after creation.

<details>
<summary><b>Adding an item by hand</b></summary>

The **Add** button below the items table opens the *Add Delivery Note Item* dialog with these fields: **Product Code, EAN, Title, Variant, Quantity, Unit, Item type, Remark, Weight**.

**Item type** can be *Product, Product set, Second-hand product, Service* or *Gift*. The dialog has no overall-discount option.

</details>

<details>
<summary><b>Syncing with the order</b></summary>

With **Sync documents with order** switched on in `Settings → Orders → Documents`, a change to the customer contact made in the **order** is copied to the linked delivery note. A change made in the **delivery note** is **not** copied back to the order.

</details>

<details>
<summary><b>Known quirk with the error message</b></summary>

In the English admin of the test shop, the "numbering not set" message reads *"The credit note numbering sequence is not set..."* even though it concerns delivery notes. It still links to the right settings.

</details>

<hr>

Knowledge check
---------------

An order contains these lines. Which of them are **copied** into a delivery note created from that order? *(Select all that apply.)*

<!-- data-score="0" -->
- [[X]] A product
- [[X]] A gift
- [[X]] A down payment
- [[ ]] A canceled product line
- [[ ]] An item of any other type
***********************************************************

**Correct.** Only **products, gifts and down payments** are copied. **Canceled** order items and items of other types are left out.

***********************************************************


## Block 3

Welcome to **Block 3**. This block covers how an order moves through your shop and what each step can trigger.

| Page | What you will learn |
|---|---|
| [Order Processing](#order-processing) | Order statuses, automatic documents, picking and pick lists |


### Order Processing

> <span aria-hidden="true">⚙️</span> **In one sentence:** order statuses are the steps an order moves through, and each status can **create documents, mark the order as paid and send an email** when an order enters it.

**Where to find it:** `Settings → Orders → Order Statuses`. You see all statuses and an **Add** button.

The four system statuses
------------------------

Four statuses always exist. They are marked **systemic**, and they **cannot be deleted**.

| Status | Meant for |
|---|---|
| <span aria-hidden="true">🕓</span> **Pending** | Orders that are not processed yet |
| <span aria-hidden="true">🔧</span> **In process** | Orders being worked on |
| <span aria-hidden="true">✅</span> **Processed** | Completely finished orders |
| <span aria-hidden="true">🛑</span> **Cancelled** | Cancelling orders |

```ascii
 +---------+     +------------+     +-----------+
 | Pending | --> | In process | --> | Processed |
 +---------+     +------------+     +-----------+
       |
       v
 +-----------+      Your own statuses
 | Cancelled |      can be added and
 +-----------+      given a color.
```

> <span aria-hidden="true">💡</span> The names of system statuses are stored **per project, in the shop's language**. They are not translated with the admin interface language.

What a status can do
--------------------

Each status you add (and each system status) has its own settings:

| Setting | Effect |
|---|---|
| <span aria-hidden="true">🎨</span> **Color** | Font color of the order number |
| <span aria-hidden="true">🖌️</span> **Background color** | Color of the **whole order row** |
| <span aria-hidden="true">🔗</span> **Change status of order items** | Each item's status follows the order's status |
| <span aria-hidden="true">💰</span> **Mark order as paid** | Sets *Payment* to **Paid** when the order enters the status. The History tab records "Order set as paid by state" |
| <span aria-hidden="true">📦</span> **Stock claim resolved** | Marks when the stock claim counts as resolved. Disabled for *Cancelled* and when stock claim tracking is off |
| <span aria-hidden="true">🙈</span> **Dont display in stocking** | Hides orders in this status when stocking in a product. Disabled for *Cancelled* and *Processed* |

> <span aria-hidden="true">⚠️</span> **Mark order as paid** follows the *status*, whether or not a payment was actually received.

Automatic documents
-------------------

Under **Generate documents**, a status can create these documents when an order enters it:

| <span aria-hidden="true">🧾</span> Proforma invoice | <span aria-hidden="true">🧾</span> Invoice | <span aria-hidden="true">📦</span> Delivery note | <span aria-hidden="true">✔️</span> Proof of payment | <span aria-hidden="true">↩️</span> Credit note |
|---|---|---|---|---|

Rules to remember:

1. Choose the **payment methods** (Retail, Wholesale, External payments) the document is created for. The list appears once at least one document is ticked.
2. If the order **already has** the document, entering the status again does **not** create a second one.
3. **Credit note** can be ticked on any status, but it is created only for an order that **already has an invoice**.
4. On **Cancelled**, only the credit note is offered.

The default status
------------------

One status is marked **Default**. New orders enter it, and **Set default** in the list changes it. A customer group can also have its own *Default order status*.

In the default status **no status email** is sent. The *new-order* system email is sent instead, and **documents are still created**.

Cancelling and stock
--------------------

| Action | What happens to stock |
|---|---|
| Set an order to **Cancelled** | Its items **return to stock** |
| Move a cancelled order **back** to another status | Items are **not** taken from stock again |

Completion and pick lists
-------------------------

- **Picking tab:** in the order detail, mark each item with **Pick**, or all at once with **Pick all**. A piece counter handles part quantities. When everything is picked, the tab shows *"Order is completed."*
- **After completion:** `Settings → Orders → Additional Settings` lets you choose the status an order moves to once completed (*After completion change order status to*, optional).
- **Pick list:** from the order overview, select orders and use `Function → Print → Expedition`.
- Product sets are handled item by item, and a barcode reader can drive the picking.

Limits to know
--------------

- <span aria-hidden="true">🔢</span> You can create up to **50 statuses** by default. At the limit, saving fails with *"Reached limit %s user statuses."*
- <span aria-hidden="true">🚫</span> **Cancelled** cannot be the default status.
- <span aria-hidden="true">🔒</span> On **Cancelled**, only the credit note is offered and *Change status of order items* is disabled.

<details>
<summary><b>Edge cases</b></summary>

- The order of statuses in the settings list affects only the status cards (tabs). The **order overview sorts by status id**, ascending (-4, -3, -2, ...).
- **Troubleshooting:** if stock claims stop matching, check whether an order item has a different status than the order. This usually comes from *Change status of order items*.

</details>

<hr>

Knowledge check
---------------

Complete the sentences by choosing the right option.

<!-- data-score="0" -->
An order already has an invoice. It enters a status with **Generate invoice** ticked. The system [[ (does not create a second invoice) | creates a second invoice | shows an error ]].

<!-- data-score="0" -->
An order is set to the **Cancelled** status. Its items [[ (return to stock) | stay out of stock | are deleted ]]. If the order is later moved back to another status, the items [[ (are not taken from stock again) | are taken from stock again ]].
***********************************************************

**Correct answers:**

- An existing document is **never created twice**.
- *Cancelled* **returns items to stock**, and moving the order back **does not** take them out again.

***********************************************************


## Style gallery

> **Style gallery.** Sample content for the interactive elements this course does not use yet. Style them here; remove this page before the course goes live.

### Interactive elements

Flip card
---------

Click or press Space on a card to turn it.

@flipcard(What is a source?,The place where a statement can be checked again.)

@flipcard(What is a stale article?,An article that no longer matches the product.)

Tabs
----

@tabs(@uid,Overview,Steps,Notes,An overview of the sample topic in one sentence.,Three short steps for the sample topic.,A note about one common mistake.)

A second group on the same page must work independently:

@tabs(@uid,Cause,Fix,Check,Why the sample problem happens.,How to fix the sample problem.,How to check that the fix worked.)

Tooltip
-------

A good article keeps every @tip(glossary term,A short explanation of a word the reader may not know.) to one clear meaning. Each @tip(source,The place where a statement can be checked again.) should be named in the text.

Exclusive accordion
-------------------

The three items share one name, so opening one closes the others.

<details name="gallery-faq">
<summary>How long should a title be?</summary>

Short enough to read at a glance and specific enough to tell articles apart.

</details>

<details name="gallery-faq">
<summary>Where does the answer go?</summary>

In the first paragraph, before any background.

</details>

<details name="gallery-faq">
<summary>When is an article stale?</summary>

When a reader can follow it and the product no longer behaves as written.

</details>

Charts from tables
------------------

<!-- data-type="barchart" data-title="Sample articles checked per month" data-xlabel="Month" data-ylabel="Articles" -->
| Month | Articles |
| ----- | -------- |
| Jan   | 12       |
| Feb   | 18       |
| Mar   | 9        |
| Apr   | 15       |

<!-- data-type="piechart" data-transpose="true" data-title="Sample reader reports by reason" -->
| Reason      | Reports |
| ----------- | ------- |
| Wrong       | 14      |
| Unclear     | 22      |
| Missing     | 8       |
| Out of date | 16      |


### Video with text description

> **Test page.** A sample video from Cloudinary's public demo account, with its text description underneath. Remove this page before the course goes live.

!?[Sample video of a dog](https://res.cloudinary.com/demo/video/upload/dog.mp4)

<details>
<summary>Text description of the video</summary>

This is a test description for a sample video. The video is 13 seconds long and has no text on screen.

A close-up of a small dog with a white, brown and tan coat. The dog sits on green carpet and looks straight up at the camera. After a moment it tilts its head to one side and holds that pose until the end of the clip.

</details>
