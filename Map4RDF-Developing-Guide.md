# Developing guide.
This guide explain how to develop Map4RDF on eclipse.

## Install Eclipse.
The firts step is install eclipse.  
Download from: http://www.eclipse.org/downloads/  
Follow the next installation manual and install it: https://wiki.eclipse.org/Eclipse/Installation  

## Install GWT Plugin
Install GWT Plugin on Eclipse.  
See Install Plugin section of the next page: http://www.gwtproject.org/usingeclipse.html

## Import the project.  
Go to "File" -> "Import" in the open window select "Maven" and click on "Existing Maven Project", on next step choose the root directory (where the pom.xml of map4rdf  is located) and click finish.  
The project is imported.  

## Run GWT developer server.
In this section will explain how to run the web application for developing it.  
Navigate on project explorer "src" -> "main" -> "webapp" do right click on indexDevelopment.jsp and click on "Run as" -> "Run Configurations".   
In the open window do right click on "Web Application" -> "New".  
On "Main" tab put the name that you want for identify this run configuration.  
On "GWT" click on "Super Development Mode".  
Click on "Arguments" tab. In "Program arguments" box put the next text (Replace <map4rdf_project_folder> with the absolute folder where the project is):  
> -superDevMode -war \<map4rdf_project_folder\>/target/webappDev -remoteUI "${gwt_remote_ui_server_port}:${unique_id}" -startupUrl indexDevelopment.jsp -logLevel INFO -codeServerPort 9997 -port 8888 es.upm.fi.dia.oeg.map4rdf.map4rdf  

On the same tab, in "VW Arguments" put:  
> -Xmx1G -Xms512m

Them click on "Run" and you have your run configurations finished for developing Map4RDF.