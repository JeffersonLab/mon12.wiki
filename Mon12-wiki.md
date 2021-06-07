# Building and run the project
Mon12 can be built and run from an IDE or from command line.

## Building and running the project in Netbeans
- From the ''File'' menu, select ''Open project...'' and select the clas12mon directory.
- Right-click on the project and select ''Properties'' from the drop-down menu. Go to the ''Run'' option and add the following string in the VM field -DCLAS12DIR=path-to-your-coatjava-installation.
- Click on the ''Build'' or ''Clean&Build'' button to compile the project.
- Click on the ''Run'' button to start the GUI.

## Building and running the project from command line
- excuse the following commands to build the project"
  ``mvn clean''
  ``mvn install''
  java -Xmx2048m -Xms1024m -cp target/clas12mon-3.1-jar-with-dependencies.jar org.clas.viewer.EventViewer
 