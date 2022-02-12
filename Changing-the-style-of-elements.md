The style of a skript is described in `src/css/skript.css`, but I recommend editing `config/custom.css` instead. To change the style of an element, you can use its class-selector, which (by default) is just `.skript__ + type`, for example `.skript__dialogue` or `.skript__parentheses`. You can also change the css-selector of every element-type in `config/elements.json` (See [Changing the behaviour of elements](https://github.com/nojasm/skriptus/wiki/Changing-the-behaviour-of-elements))

## Parentheses
Parentheses elements automatically are wrapped in (you guessed it): parentheses. If you want to change that, or change the style of these parentheses, you can use the `::before` and `::after` selectors, like this:
```css
.skript__parentheses {}  /* The text between the parentheses */


.skript__parentheses::before {  /* The right parenthesis */
	content: "(";
}

.skript__parentheses::after {  /* The left parenthesis */
	content: ")";
}
```