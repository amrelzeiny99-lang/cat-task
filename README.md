# CAT Reloaded Task - HTML & CSS

Answers to the eight questions, with the code that applies them in `index.html` and `style.css`.

---

## 1. Five semantic HTML tags and when each is used

`header` sits at the top of the page or at the top of a section, and holds the title, the logo and the main navigation.

`nav` wraps the links that move between pages or between the main sections of a page. It is not for every link on the page.

`main` holds the main content of the page and appears only once per page.

`article` is content that stands on its own. If you took it out of the page it would still make sense, like a news item or a blog post.

`section` groups related content under one heading, like "About us" or an FAQ block.

The point of all of them is that the tag tells the browser what the content is for, not how it looks.

## 2. display: none vs visibility: hidden

`display: none` removes the element completely. It takes no space, and everything after it moves up into its place.

`visibility: hidden` hides the element but keeps the space it occupied, so the layout around it does not move.

The practical difference: a child inside a `display: none` element can never be shown, while a child inside a `visibility: hidden` element can be brought back with `visibility: visible`.

```css
.hidden-display    { display: none; }
.hidden-visibility { visibility: hidden; }
```

## 3. CSS units: px, em, rem, %

`px` is fixed. It does not change with the font size or the screen, so it suits borders and small details.

`em` is relative to the parent font size, and it compounds when elements are nested.

`rem` is relative to the root font size, so it stays consistent wherever it is used. It is the safest choice for text and spacing.

`%` is relative to the parent size, so it suits widths and layouts that should stretch with their container.

```css
.card      { padding: 1.5rem; }   /* rem */
.site-nav a { padding: 0.35em 0.1em; } /* em */
.card      { border: 1px solid #dcdcdc; } /* px */
main       { width: 90%; }        /* % */
```

## 4. Pseudo-class (:hover) vs pseudo-element (::before)

`:hover` is a pseudo-class. It targets an element that already exists in the HTML but is in a certain state, and the rule applies only while the mouse is over it.

`::before` is a pseudo-element. It creates a part that does not exist in the HTML at all, and lets you style it as if it were a child of the element.

The syntax shows the difference: one colon for a pseudo-class, two for a pseudo-element. `::before` needs a `content` property or it does nothing.

```css
.site-nav a:hover { text-decoration: underline; }

.card::before {
  content: "";
  position: absolute;
  left: 0;
  width: 3px;
}
```

## 5. How specificity works, and which one wins

When two rules target the same element, the browser applies the one with the higher specificity. The order is:

1. Element selector
2. Class selector
3. Id selector
4. Inline style

So an inline style beats an id, an id beats a class, and a class beats a plain element selector. `!important` beats all of them.

The usual numbers are 1 for an element, 10 for a class, 100 for an id and 1000 for an inline style.

```css
.note    { color: #555; }
#special { color: #2f6f4f; } /* wins over .note */
```

## 6. Purpose of the meta viewport tag

It tells the browser to set the page width to the device width instead of assuming a desktop sized page.

Without it, a phone lays the page out at around 980px wide and then shrinks it, so everything looks tiny.

With it, media queries and percentage widths work against the real screen width, which is what responsive design depends on.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 7. Opening a link in a new tab, and why rel="noopener"

Add `target="_blank"` to the anchor and the link opens in a new tab.

`rel="noopener"` stops the new page from reaching back into your page through `window.opener`, so it cannot redirect your page or run script on it.

Modern browsers apply `noopener` automatically when `target="_blank"` is used, but writing it explicitly is still the safe habit.

```html
<a href="https://developer.mozilla.org" target="_blank" rel="noopener">MDN</a>
```

## 8. What a media query is, with an example

A media query is a condition in CSS, so the rules inside it only apply when the screen matches it.

```css
@media (max-width: 768px) {
  .grid {
    flex-direction: column;
  }
}
```

Below 768px the row of boxes in this page turns into a column.
