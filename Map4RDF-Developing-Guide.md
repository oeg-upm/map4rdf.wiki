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
Navigate on project explorer "src" -> "main" -> "webapp" do rigth-click on indexDevelopment.jsp and click on "Run as" -> "Web Application (GWT Super Dev mode)"