- [Introduction](#introduction)
- [ATIS letter variables](#atis-letter-variables)
- [vATIS status variables](#vatis-status-variables)
- [Additional Handlebars helpers](#additional-handlebars-helpers)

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
			.altimeterText {
				{{#if (eq pressure.unit "MercuryInch")}}
					{{#if (lte pressure.value 2991 )}}
						fill: {{#if isConnected}}red{{else}}grey{{/if}};
					{{else}}
						fill: {{#if isConnected}}white{{else}}grey{{/if}};
					{{/if}}
				{{else}}
					fill: {{#if isConnected}}white{{else}}grey{{/if}};
				{{/if}}
			}
			.background {
				fill: {{#if isNewAtis}}#e96518{{else}}black{{/if}};
			}
		</style>
	</defs>

	<rect class="background" width="144" height="144"/>
	<text class="displayText" x="72" y="36" font-family="Verdana" font-weight="bold" font-size="22"
		text-anchor="middle">{{title}}</text>
	<text class="displayText" x="72" y="92" font-family="Verdana" font-weight="bold" font-size="50"
		text-anchor="middle">{{#if letter}}{{letter}}{{else}}ATIS{{/if}}</text>
	<text class="altimeterText" x="72" y="130" font-family="Verdana" font-weight="bold" font-size="22"
		text-anchor="middle">{{pressure.formattedValue}}</text>
</svg>
```

## ATIS letter variables

The following variables are supported with the ATIS letter action:

| Variable    | Description                                |
| ----------- | ------------------------------------------ |
| altimeter   | The current altimeter                      |
| isConnected | True if the station is connected to VATSIM |
| isNewAtis   | True if the ATIS letter is new             |
| letter      | The current ATIS letter                    |
| pressure    | A pressure object with the altimeter details |
| station     | The station name                           |
| title       | The title specified by the user            |
| wind        | The current wind                           |

The pressure object contains the following properties:

| Property | Description |
| - | - |
| formattedValue | A formatted display of the pressure, either A2999 or Q910 for example depending on the unit |
| value | The value of the pressure, without a decimal point, e.g. 2999 |
| unit | The unit for the pressure, either `MercuryInch` or `hPa` |
 
See the [default ATIS letter template](https://github.com/neilenns/streamdeck-vatis/blob/main/com.neil-enns.vatis.sdPlugin/images/actions/atisLetter/template.svg?short_path=81ad0c6) for an example of these variables in use.

## vATIS status variables

The following variables are supported with the vATIS status action:

| Variable    | Description                                |
| ----------- | ------------------------------------------ |
| isConnected | True if the actions are connected to vATIS |
| title       | The title specified by the user            |

See the [default vATIS status template](https://github.com/neilenns/streamdeck-vatis/blob/main/com.neil-enns.vatis.sdPlugin/images/actions/vatisstatus/template.svg?short_path=b70a7b1) for an example of these variables in use.

## Additional Handlebars helpers

Logical comparison operators are available in addition to the standard helpers. The
following operators are supported:

| Operator | Description           |
| -------- | --------------------- |
| eq       | Equals                |
| ne       | Not equals            |
| gt       | Greater than          |
| gte      | Greater than or equal |
| lt       | Less than             |
| lte      | Less than or equal    |

Example:

```xml
{{#if (lte pressureValue 2992)}} {{else}} {{/if}}
```

A complete example is available in the [ATIS letter default svg template](https://github.com/neilenns/streamdeck-vatis/blob/main/com.neil-enns.vatis.sdPlugin/images/actions/atisLetter/template.svg?short_path=964ff7e).
