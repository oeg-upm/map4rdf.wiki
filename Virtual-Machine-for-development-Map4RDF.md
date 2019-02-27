This guide explain how to use the virtual machine to have a Development environment of Map4RDF.

# Table of Contents
1. [Install Virtual Machine](#installVirtualMachine)
2. [Run Virtual Machine](#runVirtualMachine)
3. [Run Eclipse](#runEclipse)  
4. [Run Maven compilation](#runMavenCompilation)
5. [Run GWT Dev Server](#runGWTDevServer)  

## Install Virtual Machine. <a name="installVirtualMachine"></a>  
The firts step is download the file from: https://delicias.dia.fi.upm.es/nextcloud/index.php/s/mbm68W6wFKTF9dC   
Now you can follow the next guides (depends on Virtual Host you use) to import the file:  
VMWare: https://pubs.vmware.com/fusion-5/index.jsp?topic=%2Fcom.vmware.fusion.help.doc%2FGUID-275EF202-CF74-43BF-A9E9-351488E16030.html  
VirtualBox: https://docs.oracle.com/cd/E26217_01/E26796/html/qs-import-vm.html  

## Run Virtual Machine. <a name="runVirtualMachine"></a>
After virtual machine installation, you can run it. Please visit the guide of your virtual host (How to run virtual machine).  
When windows startup you can see user login.   
Use the next login data to enter on SO: User: map4rdf, password: map4rdf.  
Now you are on Development Environment.  

## Run Eclipse. <a name="runEclipse"></a>  
On desktop you has a shortcut to run it.  
Execute it and select the default workspace (Map4RDF workspace).

## Run Maven Compilation. <a name="runMavenCompilation"></a>   
On top bar of Eclipse push "▼" to the right of run button.
Now select "Compile Map4rdf and install it on Local M2 repository" and Maven compilation is running.  
![Compile_Map4RDF](images/virtual_machine/run_eclipse_options.png "Compile Map4RDF Maven Project")  

## Run GWT Dev Server. <a name="runGWTDevServer"></a>  
On top bar of Eclipse push "▼" to the right of run button.
Now select "Run Map4rdf in development mode" and Dev server is running.
![Run_Dev_Server_Map4RDF](images/virtual_machine/run_eclipse_options.png "Run Map4RDF Dev Server")  
Open Chrome and go to the next URL: http://127.0.0.1:8888/indexDevelopment.jsp  
All is Done!!! Now you can develop Map4RDF!!!  