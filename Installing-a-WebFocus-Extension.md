## Installing a WebFocus Extension

1 Copy the entire extension folder to C:\ibi\WebFOCUS82\config\web_resource\extensions, so that the extension folder is a child folder.
  
2 Edit C:\ibi\WebFOCUS82\config\web_resource\extensions\tdgextensionlist.json. Add in the name of each extension you want to use. For example: 
  
    // Copyright 1996-2015 Information Builders, Inc. All rights reserved.
    {
        "com.ibi.simple_bar": "extensions/com.ibi.simple_bar",
        "com.ibi.liquid_gauge": "extensions/com.ibi.liquid_gauge",
        "com.ibi.sankey": "extensions/com.ibi.sankey"
    }
    
3 Recycle Tomcat
