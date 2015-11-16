## Creating a WebFocus Chart Extension

WebFocus now supports the ability to add new, custom chart types to its list of built in charts.  This guide walks through the structure of an extension and the steps necessary to create your own.  The guide uses the [Simple Bar](https://github.com/ibi/wf-extensions-chart/tree/master/simple_bar%20example) as a template to get started quickly.

#### Basics

Chart extensions are written in JavaScript.  The 'visual' part of a visualization can be drawn with HTML, Canvas or SVG.  Extensions can include external CSS and JS libraries (like [d3](http://d3js.org/)), which can be used to quickly build almost any visualization you can imagine.  The WebFocus Extension API is limited to new, complete chart types only - it is not possible to add features to existing chart types, and it is not possible to modify or extend parts of WebFocus outside of the chart area allocated to your extension.

The extension API includes 'modules'; blocks of features within WebFocus's chart engine that can be reused in your extension.  Modules include stuff like chart titles / headings, chart legend, tooltips and data selection.

WebFocus extensions live in the `extensions` folder under the `web_resource` folder of your WebFocus install.  This is typically `C:\ibi\WebFOCUS82\config\web_resource\extensions`.  See [Installing a WebFocus Extension](https://github.com/ibi/wf-extensions-chart/wiki/Installing-a-WebFocus-Extension) for details on installing an existing extension.

#### Extension Structure

The [Simple Bar](https://github.com/ibi/wf-extensions-chart/tree/master/simple_bar%20example/com.ibi.simple_bar) example demonstrates all the required and optional files in an extension, and how those files are typically laid out.

- The extension's ID (`ext_id`) is a string typically in the 'com.your_company.extension_name' form.  You will see this `ext_id` often.  `ext_id` must be all lower case, and include only letters, numbers, underscore and dots.

- The entire extension lives in a folder named after `ext_id`.

- The core of the extension lives in a file `ext_id`.js.  This file includes code to render the extension as a new chart type within WebFocus.

- `properties.json` configures your extension to run within WebFocus.  This file includes all the meta-data needed to include your extension in the WebFocus user interface, as well as a list of all properties you wish to expose to end users, so they can customize your extension's behavior.

- Additional folders for external 'css' and 'lib' resources (all optional).  If your extension uses any additional CSS or JavaScript library files, you can keep those resources organized in dedicated folders like 'css' and 'lib' as you choose.  External resources are configured and loaded inside your extension's base `ext_id`.js file.

#### Build cycle

Creating an extension often involves cycles of writing, running then debugging code.  There's two ways to do this:

- Write your extension against WebFocus.  Begin writing your extension -> [install](https://github.com/ibi/wf-extensions-chart/wiki/Installing-a-WebFocus-Extension) it to WebFocus -> test & debug in WebFocus -> rewrite -> re-install -> etc.  This works, but can be rather slow & tedious.

- Write your extension against the Chart Engine inside WebFocus. WebFocus's internal Chart Engine (the actual component of WebFocus that we're extending) lives in `tdgchart-min.js`, which is typically found in `C:\ibi\WebFOCUS82\webapps\webfocus\tdg\jschart\distribution`.  With a simple HTML template page that temporarily stands in for WebFocus, you can develop & debug your extension locally; nothing to install or restart on each code change.  We'll use this method going forward.

Begin by downloading a copy of the 'Simple Bar' extension example ([zip](https://github.com/ibi/wf-extensions-chart/blob/master/simple_bar%20example/simple_bar.zip?raw=true), [code](https://github.com/ibi/wf-extensions-chart/tree/master/simple_bar%20example)).  Unzip it to `C:\ibi\WebFOCUS82\webapps\webfocus\tdg\jschart\distribution`, so that `local_development_template.html` and the `com.ibi.simple_bar` folder are in the same folder as `tdgchart-min.js`.  Then open `local_development_template.html` in your favorite browser.  You should see a simple HTML page with two bar charts.  Open `com.ibi.simple_bar/com.ibi.simple_bar.js` in your favorite text editor to see exactly how an extension is written.

#### Extension Rendering API

com.ibi.simple_bar.js includes examples of everything that the chart extension API provides.  It is divided into two main parts: chart rendering and extension configuration.

The extension API provides 3 'entry points' that you can use as needed to render your extension.  Each entry point is simply a JS function callback that you write:

- `initCallback(successCallback, config)`: (optional) Invoked by the engine exactly *once* during library load time.  This is a good spot to add any 'document.onload' type of initialization code.  Your callback is passed a `successCallback`, which you *must* invoke with `true` if your initialization code succeeded or `false` if something went wrong.  If you call `successCallback(false)`, no further interaction with your extension will occur and your extension will render as an empty page.

- `preRenderCallback(config)`: (optional) Invoked each time your extension is to be rendered, as the *very first* step in the overall rendering process.  This is a good spot to examine and tweak / override any internal chart properties that will affect the subsequent render.

- `renderCallback(config)`: (required) The workhorse - this is where you add all the code that will actually draw your chart. `config` will contain key properties `width`, `height` (define the size of your chart in px), and `container` (a reference to the DOM node that you render into).  `container` will be either an HTML `DIV` element or an SVG `G` element, depending on your chosen `containerType` extension configuration (see below).

Each of the three entry point callbacks are passed a `config` object, which contains a bunch of useful properties: 

    {
      // Properties that are always available:
      moonbeamInstance: the chart instance currently being rendered
      data: the data set being rendered
      properties: the block of your extension's properties, as they've been set by the user
      modules: the 'modules' object from your extension's config, along with additional API methods
  
      // Properties available only during render callback:
      width: width of the container your extension renders into, in px
      height: height of the container your extension renders into, in px
      containerIDPrefix: the ID of the DOM container your extension renders into.  Prepend this to *all* IDs your extension generates, to ensure multiple copies of your extension work on one page.
      container: DOM node for your extension to render into;
      rootContainer: DOM node containing the specific chart engine instance being rendered.
    }

#### Extension Configuration

Extension configuration is split into two parts: one part which interacts with the chart engine and chart canvas inside WebFocus, and one part which interacts with the rest of the WebFocus interface, namely the chart type picker and chart data buckets.

##### Chart Engine Configuration

The chart engine configuration lives inside the same `ext_id`.js file used for chart rendering.  Config is easy: create a `config` object with all the info unique to your extension, then tell the extension API about your extension.

The `config` object is straightforward. Required properties are 'id', 'name', 'description' and 'renderCallback':

	var config = {
		id: 'com.ibi.simple_bar',     // string that uniquely identifies this extension
		containerType: 'svg',  // either 'html' or 'svg' (default)
		initCallback: initCallback,  // Refers to your init callback fn (optional)
		preRenderCallback: preRenderCallback,  // Refers to your preRender callback fn (optional)
		renderCallback: renderCallback,  // Refers to your render fn (required)
		resources:  {  // Additional external resources (CSS & JS) required by this extension (optional)
			script: ['lib/d3.min.js'],
			css: ['css/extension.css']
		},
		modules: // More on this later
	}

The last step: register your extension with the WebFocus extenion API.  Simply call:

    tdgchart.extensionManager.register(config);

##### WebFocus Interface Configuration (properties.json)

The WebFocus configuration lives inside a dedicated and required file which must be named `properties.json`.  This file is required.  Please see the [detailed documentation](https://github.com/ibi/wf-extensions-chart/wiki/Extension-Configuration-with-properties.json) for this file's structure.

#### Build your own

The easiest way to build your own extension is to clone the [Simple Bar](https://github.com/ibi/wf-extensions-chart/tree/master/simple_bar%20example) example, then tweak it. Assume the new extension's ID is `com.foo.bar`:

- Rename root folder to `com.foo.bar`.  Rename `com.ibi.simple_bar.js` to `com.foo.bar.js`.

- In `local_development_template.html`, change `extension_id to `com.foo.bar`, and optionally change `props` and `chart.data` to better match your extension's needs.

- In `com.foo.bar.js`, delete the inner content of the three callback functions.

- In `com.foo.bar.js`, change the entries for each property in `config` to match your extension's needs.

- Add any external resources you need to `lib` & `css`, and load them by setting `config.resources` in `com.foo.bar.js`.

- Implement `renderCallback` in `com.foo.bar.js` to draw your extension.

#### Chart Data and Properties

A full description of the various data formats and the extension data interface is described [here](https://github.com/ibi/wf-extensions-chart/wiki/Extension-Data-Interface)

#### Chart Extension Modules

TBD