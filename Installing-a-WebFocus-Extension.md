## Installing a WebFOCUS<sup>®</sup> Extension

1. Find the 'extensions' folder for your local WebFOCUS<sup>®</sup> installation.  This is typically
 
        C:\ibi\WebFOCUS92\config\web_resource\extensions

2. The WebFOCUS<sup>®</sup> Extension section of [ibi™'s GitHub page](https://github.com/ibi/wf-extensions-chart) maintains a list of publicly available & supported extensions. Click on the extension you want to install, click on the 'com.ibi.XYZ.zip' file, then click 'Download'.

3. Unzip the downloaded zip file into WebFOCUS<sup>®</sup>'s 'extensions' folder.  This should create (for example)

        C:\ibi\WebFOCUS92\config\web_resource\extensions\com.ibi.xyz
  
4. Edit C:\ibi\WebFOCUS92\config\web_resource\extensions\html5chart_extensions.json. Create a new line for the new extension in the form:

        "com.ibi.abc": {"enabled": true},

    An example html5chart_extensions.json:
  
        // Copyright (C) 1996-2023. Cloud Software Group, Inc. All rights reserved.
        {
            "com.ibi.simple_bar": {enabled: true},
            "com.ibi.liquid_gauge": {enabled: false},
            "com.ibi.sankey": {enabled: true}
        }
    
5. In the WebFOCUS<sup>®</sup> 'Administration Console', click 'Clear cache'.  This will force WebFOCUS<sup>®</sup> to reload all extensions.