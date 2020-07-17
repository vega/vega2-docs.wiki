**Vega-Embed documentation for the latest version is at https://github.com/vega/vega-embed**

**This wiki documents Vega version 2. For current Vega documentation, see [vega.github.io/vega](https://vega.github.io/vega/).**

> [Wiki](Home) ▸ [[Documentation]] ▸ **Embed Vega Web Components**

The [vega-embed](http://github.com/vega/vega-embed) module provides advanced support for embedding interactive Vega views into web pages. The primary features include:

- Load Vega specs from source text, parsed JSON, or URLs.
- Add action links such as "View Source" and "Open in Vega Editor".
- Parameterize visualizations with auto-generated dynamic query widgets.

This last feature provides a powerful and convenient way to interact with a visualization by adding interactive widgets such as sliders, text fields, dropdown menus, and radio boxes. For Vega specifications without interactive [signals](Signals) defined, vega-embed provides _rewriting rules_ for injecting interactivity into an existing spec.

For examples of vega-embed in action, take a look at the "Parameterized" specs in the [Vega Editor](http://vega.github.io/vega-editor), including the [interactive job voyager](http://vega.github.io/vega-editor/?spec=jobs-params) and [configurable force layout](http://vega.github.io/vega-editor/?spec=force-params).

## Using Embedded Web Components

### 1. Include vega-embed in your project

To use the Vega embedding functionality, you'll need to load the corresponding JavaScript library. For development and debugging, import `vega-embed.js` in your HTML file. For production use, import `vega-embed.min.js`. Note that you should import vega-embed _after_ you import Vega proper.

```html
<script src="http://vega.github.io/vega-editor/vendor/d3.min.js" charset="utf-8"></script>
<script src="http://vega.github.io/vega-editor/vendor/vega.js" charset="utf-8"></script>
<script src="http://vega.github.io/vega-editor/vendor/vega-embed.js" charset="utf-8"></script>
```

As a result, the function `vg.embed` will be added to the top-level Vega (`vg`) object.

### 2. Write an embedding specification

Similar to standard Vega specifications, Vega embedding descriptions use a JSON format. Here is a basic example that adds an interactive slider to a map view, allowing users to rotate a globe.

```json
{
  "parameters": [
    { 
      "signal": "rotate", "type": "range",
      "value": 0, "min": -360, "max": 360,
      "rewrite": ["data[0].transform[0].rotate"]
    }
  ],
  "spec": {
    "width": 800,
    "height": 500,
    "padding": 0,
    "data": [
      {
        "name": "world",
        "url": "data/world-110m.json",
        "format": {"type": "topojson", "feature": "countries"},
        "transform": [{
          "type": "geopath",
          "projection": "winkel3",
          "scale": 170,
          "translate": [400, 250]
        }]
      }
    ],
    "marks": [
      {
        "type": "path",
        "from": {"data": "world"},
        "properties": {
          "enter": {
            "stroke": {"value": "#fff"}
          },
          "update": {
            "path": {"field": "layout_path"},
            "fill": {"value": "#ccc"}
          },
          "hover": {
            "fill": {"value": "pink"}
          }
        }
      }
    ]
  }
}
```

The `spec` property contains a standard Vega specification, in this case defining a world map visualization. The `parameters` property contains an array of parameter definitions. Here, we define a single parameter for the `rotate` signal, with a type of `range` (specifying a slider control), and provide `min`, `max`, and initial `value` settings for the range.

At this point you may have noticed an important detail: the visualization specification has no signals defined, and the `geopath` transform doesn't even have a rotation parameter defined! (Note that `geopath` does support a `rotate` option, which defaults to 0 and was omitted from the original spec.) To address these issues, our parameter definition includes a `rewrite` rule.

Each re-write rule is a JSON access path string that points to a place in the Vega specification we would like to parameterize. Here we include a single rewrite rule of `data[0].transform[0].rotate`, which says to add a `rotate` parameter to the first `transform` of the first `data` source.

Based on the provided parameter definitions, the vega-embed module will first check to see if the signals modified by the parameters exist in the spec. If not, it will add them in a modified spec. It will then process the rewrite rules, either overwriting existing properties or adding new ones to reference the appropriate signal.

The end result is a new, extended Vega specification that is then parsed and used to instantiate a Vega `View` instance. In addition, the vega-embed module will generate a set of appropriate HTML input elements (sliders, radio buttons, etc), complete with two-way data binding to the signal values of the view.

### 3. Add an embedded view to your web page.

Once you have your embedding specification defined, you can add an embedded view to a web page using the `vg.embed` function. The embed function accepts the following arguments:

| Index   | Name         | Description    |
| :------ | :----------- | :------------- |
| 0       | `el`         | A DOM element or CSS selector indicating the element on the page in which to add the embedded view. |
| 1       | `embed_spec` | A JavaScript object containing the embedding specification. |
| 2       | `callback`   | An optional callback function that upon successful parsing will be invoked with the instantiated Vega `View` instance and a copy of the parsed JSON Vega spec. |

```html
<script>
vg.embed('#vis', embed_spec, function(error, result) {
  // Callback receiving the View instance and parsed Vega spec
  // result.view is the View, which resides under the '#vis' element
  // result.spec is the parsed spec
});
</script>
```

By default, the parameter input widgets are included in the web page under the same parent DOM element. However, you can specify an alternative container for the widgets by using the `parameter_el` property of the embedding specification. All generated widgets are standard HTML form elements which you can style using CSS. To see an example (including the various class names used for the embedded widgets), check out the [vega-embed test CSS file](https://github.com/vega/vega-embed/blob/master/test/style.css).

## Vega Embed Specification Reference

Here is the complete vega-embed specification definition, broken down by category.

### Loading a Vega Specification

| Property | Type             | Description    |
| :------- | :--------------- | :------------- |
| `source` | String | The Vega specification as a JSON text string. The _source_ property takes precedence over both the _spec_ and _url_ properties. |
| `spec`   | Object | The Vega specification as a parsed JSON object. The _spec_ property takes precedence over the _url_ property, but not the _source_. |
| `url`    | String | A URL from which to load the Vega specification. Note that this URL will be subject to standard browser security restrictions. Typically this URL will point to a file on the same host and port number as the web page itself. The _url_ property has lower precedence than either the _source_ or _spec_ properties. |

### Adding Interactive Parameters

| Property       | Type             | Description    |
| :------------- | :--------------- | :------------- |
| `parameters`   | Array&lt;Parameter&gt; | An array of parameter definitions. See below for the _Parameter_ object specification. |
| `parameter_el` | String           | A CSS selector string indicating the DOM element to which to add the generated HTML input elements. By default, input elements are placed within a new `div` element under the container specified by the first argument of the `vg.embed` function; this parent `div` is added to the document _after_ the Vega View instance. |

### Configuration Propeties
See how to set these parameters [here](https://stackoverflow.com/a/59536439/287948).

| Property      | Type          | Description    |
| :------------ | :------------ | :------------- |
| `renderer`    | String        | The renderer to use for the view. One of `"canvas"` (default) or `"svg"`. |
| `actions`     | Boolean &#124; Object       | Determines if action links ("Export as PNG/SVG", "View Source", "Open in Vega Editor") are included with the embedded view. If the value is `true` (default), all action links will be shown and none if the value is `false`.  This property can take a key-value mapping object that maps keys (`export`, `source`, `editor`) to boolean values for determining if each action link should be shown.  Unspecified keys will be `true` by default.  For example, if `actions` is `{export: false, source: true}`, the embedded visualization will have two links – "View Source" and "Open in Vega Editor".        |
| `config`      | Object        | An optional object to override the [default configuration options](https://github.com/vega/vega/blob/master/src/core/config.js) or [specify a theme](https://github.com/vega/vega/wiki/Theme-Configuration). |

### Parameter Specification Reference

Each parameter definition describes the signal to manipulate, interactive widget settings, and an optional set of rewrite rules for injecting signal references into a Vega specification.

| Property  | Type          | Description    |
| :-------- | :------------ | :------------- |
| `type`    | String        | The input type of this parameter, which determines the form of input widget generated. The supported options are `"checkbox"` (a single checkbox widget), `"range"` (a numeric slider), `"radio"` (a group of radio buttons), `"select"` (drop-down menu) and `"text"` (text entry box). (__required__)  |
| `signal`  | String        | The name of the [signal](Signals) associated with this parameter. If this signal is not defined within the Vega specification, it will be automatically added. (__required__) |
| `name`    | String        | The display name to use for this parameter within the generated HTML. If unspecified, the signal name will be used. |
| `rewrite` | Array&lt;String&gt; | An array of rewrite rules indicating properties in the input Vega spec that should be added or re-written to reference the signal name of this parameter. Each rewrite rule string should be a legal JavaScript access path (e.g., `foo[0].bar['baz']`). Except for the very last property in the path, all elements must already exist in the Vega spec JSON. |
| `value`   | String &#124; Number &#124; Boolean | The initial value at which to set the signal. |
| `min`     | Number        | The minimum value of a numeric range (__required__ for _range_ type). |
| `max`     | Number        | The maximum value of a numeric range (__required__ for _range_ type). |
| `step`    | Number        | The amount to increase the value for each slider increment (_range_ type only). |
| `options` | Array&lt;String &#124; Number &#124; Boolean&gt; | An array of unique values that the parameter can take on (__required__ for _radio_ and _select_ types). |

Finally, parameter definitions for the `"text"` type may include additional properties so long as they are legal attributes of an HTML `input` tag. For example, `"placeholder"` (to set default prompt text) and `"autocomplete"` (to toggle browser-driven text autocomplete) are valid properties to include.

## Vega Embed Runtime Configuration

The `vg.embed` function can be configured to change the behavior of the action links. The following configuration properties can be set on the `vg.embed.config` object.

| Property        | Type     | Description    |
| :-------------- | :------- | :------------- |
| `editor_url`    | String   | The URL at which to open embedded Vega specs in a Vega editor. Defaults to `"http://vega.github.io/vega-editor/"`. Internally, vega-embed uses [HTML5 postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) to pass the specification information to the editor. |
| `source_header` | String   | HTML to inject into the `<head>` tag of the page generated by the "View Source" action link. For example, this can be used to add code for [syntax highlighting](https://highlightjs.org/). |
| `source_footer` | String   | HTML to inject into the end of the page generated by the "View Source" action link. The text will be added immediately before the closing `</body>` tag. |

## Troubleshooting Help

Re-writing rules provide a straightforward means of adding interactivity to specifications that were not initially designed to include it. However, there is one common pitfall you should always keep in mind: __interactive updates require that any dynamic visual properties are defined within an `update` block__. If instead all the property encodings reside in an `enter` block, they will not update in response to signal changes. So, if you add parameter widgets and the view is unresponsive, always check to make sure the necessary properties are included in `update` blocks!