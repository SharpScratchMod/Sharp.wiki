# Building Sharp
Sharp uses gradle to build the source  
 
First, cd to the directory of sharp,  but not to the src folder   
You can do this by running this on Linux's bash terminal:    

`cd /path/to/sharp`    

Or by typing cmd in Windows Explorer for Windows users    

Then for Linux users do this:    
`gradlew build`    
For Windows users do this:    
`gradlew.bat build`    

If you get an error saying 
`Redirection detected from https to http. Protocol switch unsafe, not allowed.`  

Then manually download [This file](https://sourceforge.net/projects/osmf.adobe/files/OSMF%201.0%20%28final%20source%2C%20ASDocs%2C%20PDF%20guides%2C%20and%20release%20notes%29/OSMF_1.0.zip/download) and then put it in \<your home directory\>/.gradle/gradleFx/sdks/\<some number\>/in. (Thanks Jonathan50)