## Creating a WebFocus Chart Extension

WebFocus now supports the ability to add new, custom chart types to its list of built in charts.  This guide walks through the structure of an extension and the steps necessary to create your own.  The guide uses the [Simple Bar](https://github.com/ibi/wf-extensions-chart/tree/master/simple_bar%20example) as a template to get started quickly.

#### Basics

Chart extensions are written in JavaScript.  The 'visual' part of a visualization can be drawn with HTML, Canvas or SVG.  Extensions can include external CSS and JS libraries (like [d3](http://d3js.org/)), which can be used to quickly build almost any visualization you can imagine.  The WebFocus Extension API is limited to new, complete chart types only - it is not possible to add features to existing chart types, and it is not possible to modify or extend parts of WebFocus outside of the chart area allocated to your extension.

The extension API includes 'modules'; blocks of features within WebFocus's chart engine that can be reused in your extension.  Modules include stuff like chart titles / headings, chart legend, tooltips and data selection.

WebFocus extensions live in the 'extensions' folder under the 'web_resource' folder of your WebFocus install.  This is typically C:\ibi\WebFOCUS82\config\web_resource\extensions.  See [Installing a WebFocus Extension](https://github.com/ibi/wf-extensions-chart/wiki/Installing-a-WebFocus-Extension) for details on installing an existing extension.

#### Structure

The [Simple Bar](https://github.com/ibi/wf-extensions-chart/tree/master/simple_bar%20example/com.ibi.simple_bar) example demonstrates all the required and optional files in an extension, and how those files are typically laid out.

- The extension's ID ('ext_id') is a string typically in the 'com.your_company.extension_name' form.  You will see this 'ext_id' often.  'ext_id' must be all lower case, and include only letters, numbers, underscore and dots.

- The entire extension lives in a folder named after 'ext_id'.

- The core of the extension lives in a file 'ext_id'.js.  This file includes code to render the extension, and code to configure and register the extension with WebFocus.

- properties.json includes a list of all properties you wish to expose to end users, so they can customize your extension's behavior.  This file is required, but can be left as an empty object '{}' if your extension has no properties.

- Additional folders for external 'css' and 'lib' resources (all optional).  If your extension uses any additional CSS or JavaScript library files, you can keep those resources organized in dedicated folders like 'css' and 'lib' as you choose.  External resources are configured and loaded inside your extension's base 'ext_id'.js file.

#### Building your own

Creating an extension often involves cycles of writing, running then debugging code.  You can do this in two ways:

- Write your extension against WebFocus.  Begin writing your extension -> [install](https://github.com/ibi/wf-extensions-chart/wiki/Installing-a-WebFocus-Extension) it to WebFocus -> test & debug in WebFocus -> rewrite -> re-install, etc.  This works, but can be very slow & tedious.

- Write your extension against the Chart Eengine inside WebFocus. WebFocus's internal Chart Engine (the actual component of WebFocus that we're extending) lives in 'tdgchart-min.js', which is typically found in C:\ibi\WebFOCUS82\webapps\webfocus\tdg\jschart\distribution.  With a simple HTML template page that temporarily stands in for WebFocus, you can develop & debug your extension locally, with nothing to install or restart on each code change.  We'll use this method going forward.

Begin by downloading a copy of the 'Simple Bar' extension example ([zip](https://github.com/ibi/wf-extensions-chart/blob/master/simple_bar%20example/simple_bar.zip?raw=true), [code](https://github.com/ibi/wf-extensions-chart/tree/master/simple_bar%20example)).  Unzip it to C:\ibi\WebFOCUS82\webapps\webfocus\tdg\jschart\distribution, so that 'local_development_template.html' and the 'com.ibi.simple_bar' folder are in the same folder as 'tdgchart-min.js'.  Then open local_development_template.html in your favorite browser.  You should see a simple HTML page with two bar charts.

