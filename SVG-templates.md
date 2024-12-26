- [Introduction](#introduction)
- [ATIS letter variables](#atis-letter-variables)
- [vATIS status variables](#trackaudio-status-variables)

## Introduction

All image properties on all actions support using SVG templates instead of a standard SVG image. The templates use [Handlebars](https://handlebarsjs.com/) for placeholders and enables using the same SVG image across multiple actions.

For example, the following SVG template (used as the default template for the ATIs letter action) renders an ATIS letter large with the action's title centered small across the top of the button, changes the text colour based on the connected state of the ATIS, and changes the background colour based on the new ATIS flag:

```xml
<svg xmlns="http://www.w3.org/2000/svg" version="1.2" width="144" height="144">
	<defs>
		<style>
			.displayText {
				fill: {{#if isConnected}}white{{else}}grey{{/if}};
			}
			.background {
				fill: {{#if isNewAtis}}#f60{{else}}black{{/if}};
			}
		</style>
	</defs>

	<rect class="background" width="144" height="144"/>
	<text class="displayText" x="72" y="36" font-family="Verdana" font-weight="bold" font-size="22"
		text-anchor="middle">{{title}}</text>
	<text class="displayText" x="72" y="92" font-family="Verdana" font-weight="bold" font-size="50"
		text-anchor="middle">{{#if letter}}{{letter}}{{else}}ATIS{{/if}}</text>
	<text class="displayText" x="72" y="130" font-family="Verdana" font-weight="bold" font-size="22"
		text-anchor="middle">{{altimeter}}</text>
</svg>
```