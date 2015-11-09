## Installing a WebFocus Extension

1. Find the 'extensions' folder for your local WebFocus installation.  This is typically
 
        C:\ibi\WebFOCUS82\config\web_resource\extensions.

2. The WebFocus Extension section of [IBI's GitHub page](https://github.com/ibi/wf-extensions-chart) maintains a list of publicly available & supported extensions. Click the extension you want to install, then right click on the 'com.ibi.XYZ.zip' file and choose 'Save link as...'

3. Unzip the downloaded zip file into WebFocus's 'extensions' folder.  This should create (for example)

        C:\ibi\WebFOCUS82\config\web_resource\extensions\com.ibi.xyz
  
4. Edit C:\ibi\WebFOCUS82\config\web_resource\extensions\html5chart_extensions.json. Create a new line for the new extension in the form:

        "com.ibi.abc": {"enabled": true},

    An example html5chart_extensions.json:
  
        // Copyright 1996-2015 Information Builders, Inc. All rights reserved.
        {
            "com.ibi.simple_bar": {enabled: true},
            "com.ibi.liquid_gauge": {enabled: false},
            "com.ibi.sankey": {enabled: true}
        }
    
5. In the WebFocus 'Administration Console', click 'Clear cache'.  This will force WebFocus to reload all extensions.